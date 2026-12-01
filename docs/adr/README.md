# Architecture decision records

One file per decision, numbered, never edited after acceptance. A superseded record gets a `Superseded by` line at the top and stays.

```
0001-system-design.md                    crate layout, codec tiers, pipeline, defaults policy, CLI
0002-libdeflate-in-the-portable-tier.md  the one C dependency in the portable tier, and why it is compiled out on wasm32
0003-cli-interface.md                    the full grammar of the `sqzer` binary: flags, paths, output placement, feedback, exit codes
0004-native-tier.md                      which crates back the `native-*` features, why not `jpegxl-rs`, jpegli as a fifth backend, what CI covers
0005-heic-through-os-decoders.md        HEIC in release binaries: ImageIO on macOS, WIC on Windows, `libheif` loaded at runtime elsewhere, never linked; what `--list-codecs` has to say
0006-release-matrix.md                   `cargo-dist` on the six desktop targets, one feature list, `native` as what the target can carry, the installers and the Homebrew tap
0007-colour-management.md                `moxcms` over `qcms` and `lcms2`; colour before resize; what the default and `--keep-icc` do to samples, profile bytes and the metric
0008-memory-budget.md                    `-j` bounded by estimated memory, not decoded pixels: per-mode costs, three quarters of available memory through `sysinfo` and the cgroup, capped by the old pixel rule, the oversized-file warning
0009-resize-interface.md                 resize in CSS `object-fit` terms: `--width`, `--height`, `--fit`, `--position`, never enlarge by default, a width list for `srcset`; replaces the resize section of 0003
0010-stage-types-and-fit-outside.md     `Prepared` and `Ready` in place of 0009's stage methods, `--fit outside` for the shortest side, a translucent `--background` needs alpha
0011-browser-build.md                    the npm package and the page on `sqzer.dev`: portable means runs everywhere (a C compiler may be needed to build), `oxipng` on wasm32 through `freestanding`, AVIF decoding through a published `rav1d` fork, the JavaScript API, `simd128`, a `dist` publish job with npm trusted publishing, GitHub Pages
0012-png-palette-reduction.md            `-x png:colors=` through `quantizr`, measured against `imagequant`; `png:dither`; the step inside the PNG encoder; `Encoder::exact` and `Output::lossless` for an option that gives up pixels on a lossless encoder
0013-palette-size-search.md              `-x png:colors=auto`: the target search along the palette size, bisected by ratio, with `png:dither` fixed; `Encoder::palette_search`, the search's `Axis`, `colors` in the records
0014-alpha-in-the-score.md               an image with alpha scored as libjxl's `ssimulacra2` tool scores it: blended over 0.1 and 0.9, the lower score; the second reference in the memory budget
```

Template for new records: copy the headings from `0001` (Context, Decision, Options considered, Trade-offs, Consequences, Action items).
