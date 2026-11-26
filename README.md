# An error's 500 page is streamed though streaming is off

With `@astrojs/node`'s `experimentalDisableStreaming: true` (the app is created with `streaming: false`), every page is sent whole, with `Content-Length`, but the `500.astro` page Astro renders for an error thrown while rendering is sent with `Transfer-Encoding: chunked`.

## Steps

```sh
npm install
npm run build
HOST=127.0.0.1 PORT=4390 npm start
```

In another terminal:

```sh
curl -sI http://127.0.0.1:4390/        # 200, content-length: 96
curl -sI http://127.0.0.1:4390/500     # 500, content-length: 128 (500.astro asked for directly)
curl -sI http://127.0.0.1:4390/boom    # 500, Transfer-Encoding: chunked  <- 500.astro for the error boom.astro throws
curl -sI http://127.0.0.1:4390/missing # 404, content-length: 106 (404.astro)
```

`src/pages/boom.astro` throws in its frontmatter; `src/pages/500.astro` and `src/pages/404.astro` are static.

## Expected

`/boom` is sent whole, with `Content-Length`, as every other response is when streaming is off.
