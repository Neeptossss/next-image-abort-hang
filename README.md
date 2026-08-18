# `/_next/image` permanently hangs after a client aborts a cold transform

On a self-hosted `next start`, one client hanging up while an image transform is
still running leaves that exact transform URL **permanently unresponsive for
every other client**, until the process is restarted. Nothing is logged.

This reproduces on `next@16.3.1` (latest at the time of writing).

## Run it

```bash
npm install
./repro.sh
```

The script needs nothing but Node, npm and curl. It generates its own source
image, builds the app, and starts and stops `next start` on port 3000 itself.

## What it does

Each phase sweeps 84 cold cache keys (14 widths x 6 qualities), aborting each
transform mid-flight and then asking for the very same URL as a fresh client.
Sweeping is necessary because the trigger is a race: the disconnect has to land
while the server is still streaming the source file. A single attempt rarely
lands, a sweep reliably does.

Widths are not reused across attempts, because a transform that has already
succeeded is served from the disk cache and never re-enters the code path under
test.

| phase | what it shows |
| --- | --- |
| 1 | stock Next, local `/public` image: a fraction of the swept URLs are now permanently unresponsive |
| 2 | same sweep against an external image (`remotePatterns`): unaffected, that path never touches the client socket |
| 3 | restart the server and retry the dead URLs: all serve again, so this is process state, not disk state |
| 4 | drop `socket: _req.socket` from `fetchInternalImage`, sweep again: nothing hangs |

## Result on the machine this was written on

```
stock next, local images:    6 / 84 permanently hung
stock next, external images: 0 / 84
patched, local images:       0 / 84
```

The hit rate depends on machine speed and load; the *ratio between the three
lines* is the point, not the exact count. On a slower or busier box more of them
hang.

The server log for the whole run:

```
▲ Next.js 16.3.1
- Local:         http://localhost:3000
✓ Ready in 60ms
```

That is all of it. No error, no warning, no timeout.

## Why it happens

1. `NextNodeServer.handleNextImageRequest` wraps each transform in
   `imageResponseCache.get(cacheKey, generator)`.
2. `ResponseCache.get` coalesces concurrent requests per cache key through
   `Batcher.batch`. The pending-map entry is only deleted in a `finally` that
   runs when the generator settles.
3. For local images the generator reaches `fetchInternalImage`, which builds
   request/response mocks wired to the **first requester's real client socket**
   (`socket: _req.socket`), then awaits `mocked.res.hasStreamed`.
4. `hasStreamed` settles only on the mock's `finish` / `end` / `error` events.
5. Serving the file goes through `serveStatic` -> the vendored `send` package,
   whose `on-finished` watches `res.socket` — the real client's socket. When
   that client disconnects mid-stream the socket emits `close`, `on-finished`
   declares the response finished, and `send` destroys the file read stream
   without ever ending the mock.
6. So `hasStreamed` never settles, the generator never settles, the `finally`
   never runs, and the unsettled promise stays in the pending map forever. Every
   later request for that cache key awaits it.

The cache key is `hash(href, width, quality, mimeType)`, which is why one width
of an image can be dead while its neighbours are fine — and why a `curl` without
an `Accept: image/webp` header can look healthy while every real browser hangs:
that is a different `mimeType`, so a different key.

Vercel-hosted deployments use a different optimizer and are not affected.

## Credit

Same root cause as [vercel/next.js#96538](https://github.com/vercel/next.js/issues/96538),
independently hit in production and reproduced here on 16.3.1 with the negative
control in phase 4.
