# Changelog

## 1.1.0

- Port Read Pico footnote-marker and same-file footnote updates:
  - same-file `chapter.xhtml#note` references;
  - large-chapter same-file note extraction after the bounded id table;
  - finger-friendly hit padding for text and icon markers;
  - page-coordinate note marker rectangles;
  - owned note text with zero-width cleanup and popup layout.
- Add optional, default-off accelerated image backend hooks:
  - `REPUB_ENABLE_FAST_JPEG_DECODE` + `repub_platform_t.fast_jpeg_decode`;
  - `REPUB_ENABLE_STREAM_PNG` + `repub_platform_t.stream_png_draw` and
    `repub_canvas_draw_png()`;
  - both fall back to the stable stb_image + bilinear path.
- License cleanup: Apache-2.0-derived Read Pico files now use
  `SPDX-License-Identifier: MIT AND Apache-2.0` with copyright notices.
- Version 1.1.0.

## 1.0.0

- Initial portable EPUB 2/3 container, HTML/CSS parser, layout engine,
  footnotes, image decode/zoom, canvas renderer, C API and CLI.
