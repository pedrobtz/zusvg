# zusvg (development version)

First release.

* `svg_load()`, `svg_read()`, `svg_size()` and `svg_validate()` load SVG from
  a string, raw vector, connection or file (gzip-compressed included) under
  limits on size, element count, nesting and embedded images.
  A URL or file that `svg_read()` cannot open is a `zusvg_io_error` naming
  the cause (`HTTP status was '404 Not Found'`), with no stray warning.
* `svg_render()` draws a document, or one element by `id`, to a
  `nativeRaster`, an RGBA array or raw RGBA bytes, with `currentColor` and
  CSS `var()` colours supplied from R; `svg_extents()` measures.
* `svg_png()` and `svg_jpeg()` encode a render, returning bytes or writing a
  file or connection; `svg_elements()` lists a document's elements by `id`.
* Text and clip paths, which are not drawn, warn once per call
  (`zusvg_text_skipped`, `zusvg_clip_skipped`) unless `quiet = TRUE`.
* Hostile input is bounded: a render stops after a million element visits
  (`zusvg_limit_error`, `limit = "render_steps"`), dashing after a million
  segments in one render, and embedded images larger than 4096 pixels a side
  are not decoded.
* Bundles plutosvg 0.0.8 and plutovg 1.3.3 with seventeen local patches,
  recorded in `src/vendor/PROVENANCE` and offered upstream: two planned
  (`<use>` depth, loader allocation checks), one for `<use>` of a
  `<symbol>`, nine for undefined behaviour, unbounded work and a hang that
  the fuzzer and the sanitizers found, and five for what R CMD check
  reports.
* A 64 by 64 icon loads and renders in about 0.1 ms; see `tools/run-benchmarks`.
* `zusvg_info()` reports the bundled versions, their upstream tags and
  commits, the patches and the limits.
