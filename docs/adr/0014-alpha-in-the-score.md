# ADR-0014: Alpha in the score

**Status:** Proposed
**Date:** 2026-12-01
**Deciders:** Vlad (sole maintainer)
**Scope:** What ADR-0013 item 4 found: the SSIMULACRA2 score drops alpha, so every target search on an image with alpha scores what nobody sees and misses what everybody does. Decides how an image with alpha is scored, wherever `sqzer` takes a score, and what the second score costs in time and in the memory budget of ADR-0008. An opaque image scores as before, bit for bit.

---

## 1. Context

`sqzer-metrics` turns an `Image` into the linear RGB that `fast-ssim2` takes, and alpha does not survive it:

```rust
/// `Image` to the metric's linear RGB buffer. Alpha is dropped, gray is
/// replicated.
fn linear(img: &Image) -> LinearRgbImage
```

`Reference`, which the target search scores every trial against, and `Ssimulacra2::score` both go through it. So the search on an image with alpha sees the colour channels alone. That fails two ways, and ADR-0013 item 4 measured both on 123 images with alpha (`docs/measurements/palette-search-with-alpha.md`), palette PNG, scored again as libjxl's `ssimulacra2` tool scores an image with alpha (below):

```text
# target 70, dither 100: picks reported as reaching, then the median visible score minus the target
logo, soft shadow      7/7 reported    6 miss    -31.5
icon, flat             8/8 reported    8 miss    -13.5

# reported as missing, though reachable: colours and size spent over the fewest that reach
icon, shaded           0/8 reported    8 reachable    x3.41 colours    x1.56 size
```

The score is blind to alpha. An anti-aliased edge and a soft shadow live in alpha alone, so a palette can lose them and score as if nothing happened: at 3 colours the Git logo has no shadow and a stepped edge, reported as reaching 70. The score also sees colour nobody sees. A clear pixel's colour is part of the RGB it scores, and an encoder that rewrites it, which `quantizr` does and `ravif`'s `AlphaColorMode::UnassociatedClean` does on purpose, sinks the score of a perfect-looking image below zero.

The second failure is on the default path. A photograph with alpha goes to AVIF (ADR-0001 D5), and `RavifEncoder` cleans the colour under clear pixels at every quality. Measured on 2026-12-01 in the same scratch crate as ADR-0013 item 4, the quality search to AVIF as `Sqzer::encode` runs it, set against the same seeded search scored visibly:

```text
# 49 images of ADR-0013 item 4: 18 faded photographs, the 7 logos, the 24 icons, at effort 6
# what the search as shipped reports, the median quality it settles on, then the same search
# scored visibly; last the shipped file over the visible one, median and worst
                     target   reported   quality   |   visibly   quality   |   size     worst
photo, colour kept     70       0/6        100     |     6/6        40     |   x39.5    x59.3
photo, colour zeroed   70       0/12       100     |    12/12       40     |   x35.6    x59.3
logo, soft shadow      70       6/7         27     |     7/7        27     |   x0.93    x5.69
icon, line             70       0/8         66     |     8/8        11     |   x2.30    x2.65
icon, flat             70       0/8         79.5   |     8/8        27     |   x1.78    x9.12
icon, shaded           70       0/8        100     |     8/8        33     |   x22.2    x27.1
photo, colour kept     80       0/6        100     |     6/6        61     |   x27.9    x38.5
photo, colour zeroed   80       0/12       100     |    12/12       61     |   x24.7    x40.1
logo, soft shadow      80       6/7         61     |     7/7        61     |   x1.00    x1.25
icon, line             80       0/8         84     |     8/8        21     |   x1.69    x1.85
icon, flat             80       0/8         87     |     8/8        53     |   x1.40    x7.39
icon, shaded           80       0/8         98.5   |     8/8        61     |   x10.9    x19.6
```

The search as shipped reports reaching on the logos alone, and 4 of those 6 picks score more than 1 under 70 visibly, a median of 3 under. Everywhere else it reports a miss on a pick that reaches visibly, every one of them. `ravif` rewrites the colour under clear pixels at every quality, zeroed or not, so the score as shipped cannot reach whatever the quality, and the search climbs: to quality 100 on every faded photograph, files 25 to 40 times the size they need. The visibly scored search reaches all 49, a mean of 5.7 encodes against 4.7. The line and flat icons are graphics and go to lossless WebP unless `-f avif` asks; the faded photographs are the default path, ADR-0001 D5.

The reference implementation has an answer. libjxl's `tools/ssimulacra2_main.cc`:

```c++
// in case of alpha transparency: blend against dark and bright backgrounds
// and return the worst of both scores
ComputeSSIMULACRA2(io1->Main(), io2->Main(), 0.1f)
ComputeSSIMULACRA2(io1->Main(), io2->Main(), 0.9f)
printf("%.8f\n", std::min(msssim0.Score(), msssim1.Score()));
```

`AlphaBlend` in `tools/ssimulacra2.cc` blends each image that has alpha over the background in its own sample encoding, before the transform to linear light. That is the `visible` score of `docs/measurements/palette-search-with-alpha.md`. Scored that way the palette search reaches every image the grid says it can, within a few percent of the fewest colours, as on the opaque corpus.

The cost, from the same scratch crate. One score of a 512 x 512 image takes about 22 ms on this machine, its reference about the same; a palette trial takes about 200 ms to encode and an AVIF trial longer. Memory, the peak over a 24 megapixel RGBA image held as samples:

```text
one reference                    104 bytes/pixel
one reference, during a score    136
two references                   152
two references, during a score   184
```

A second reference costs 48 bytes per pixel. ADR-0008 reserves 152 for a search over a measured 135, so a search with two would run past its reservation.

## 2. Decision

### D1. An image with alpha is scored as libjxl's tool scores it

When the reference or the candidate has an alpha channel that is not opaque everywhere, both are blended over 0.1 and over 0.9, and the score is the lower of the two. Otherwise nothing changes.

```text
blend      c' = a * c + (1 - a) * bg, per colour channel, before linearisation
           in the image's own encoding: sRGB-encoded for u8 and u16, linear for f32
backgrounds 0.1 and 0.9, gray to every channel
score      min(score over 0.1, score over 0.9)
opaque     an image without alpha, or with alpha at its maximum everywhere, is not blended:
           the score is the one today's code gives, bit for bit
one side   an image without alpha blends as opaque, so an encoder that drops a channel
           that was opaque everywhere scores as it did
```

This is not a new metric. It is how the metric's own reference implementation feeds an image with alpha to the same computation, so ADR-0001's rule against writing a metric stands, and a score from `sqzer` stays comparable to one from `ssimulacra2` on the command line.

### D2. The blend lives in `sqzer-metrics`, behind the API it has

`linear` gains the background. `Reference` keeps one precomputed `fast-ssim2` reference for an opaque image and two for one with alpha, decided once in `Reference::new`; `score` blends the candidate the same way and takes the lower. `Ssimulacra2::score`, the `Metric` implementation, does the same without the precomputation. No signature changes, and no caller learns about alpha.

The doc comments of the module, `Reference` and `Ssimulacra2` say what D1 says, in place of "alpha is ignored".

### D3. Every score follows

Everything that reads a score reads the new one, with nothing to opt into or out of:

```text
the target search       the quality search and the palette search, the pick and the cap
the records             `score` and `trials` in `--json`, `-v`, the missed-target warning,
                        the npm package's `score`, `trials` and `onTrial`
not scored, unchanged   an explicit quality, a lossless target, `--fast`, which takes a seed
```

The seed tables stay. `tools/calibrate` drops alpha before it sweeps, so they describe opaque images, and a seed is only where a search starts.

### D4. The memory budget reserves for alpha by input format

The CLI reserves before it decodes (ADR-0008), from a probe that knows the format and not whether the file has alpha. A search on an input whose format can carry alpha reserves for two references; one on a JPEG input reserves as today. The constant is measured after D2 the way ADR-0008 measured its own, on the same 24 megapixel image as RGBA, with the same headroom, and pinned in a test next to `estimate_orders_the_work_and_follows_the_resize`.

### D5. Not decided here

- A separate search for AVIF's `alpha_quality`, which follows the colour quality under `auto`. The score now sees the alpha plane, so the search answers for both together.
- Reading alpha from the header, for formats that say it there, to reserve less for opaque PNG and WebP. Its own change if a folder of large opaque PNGs runs slower than it should.

## 3. Options considered

**Keep dropping alpha, and zero the colour under clear pixels of both images before scoring.** Fixes the colour nobody sees, which is the cheaper half. Rejected: the score stays blind to alpha itself, and alpha is where an edge and a shadow are.

**One background, mid grey.** ADR-0012 scored over mid grey, and one score costs half of two. Measured with the palette search of `docs/measurements/palette-search-with-alpha.md` scored over 0.5 in place of the pair, at target 70 and dither 100, against the pair:

```text
logo, soft shadow      7/7 reported    6 miss    median -7.5     worst -17.9
icon, flat             8/8 reported    7 miss    median -12.0    worst -21.0
icon, shaded           8/8 reported    2 miss    median +1.2     worst -1.8
```

Rejected: it fixes the colour under clear pixels and still misses most logos and flat icons. An edge drawn against grey hides on grey and shows on black and on white.

**Pure black and white.** The obvious pair, and the first one ADR-0013 item 4 tried. Rejected: no other tool scores that way, so a score from `sqzer` would compare with nothing.

**A checkerboard, as an image viewer shows transparency.** Rejected for the same reason, with the pattern's size as one more constant to choose.

**Scoring alpha as a gray plane of its own and combining it with the colour score.** Rejected: that is a new metric, with a weight nobody has calibrated, and ADR-0001 rules writing one out.

## 4. Trade-offs

- An image with alpha costs a second score and a second reference per search: about 22 ms more a trial at 512 x 512, small against the encode, and 48 bytes more a pixel.
- Every score of an image with alpha changes, and so does every search on one. Logos and flat icons get larger files that keep their edges and shadows; photographs and icons with colour under clear pixels get smaller ones, by a wide margin on the default AVIF path. Records from before and after do not compare.
- The worse of the two backgrounds is strict for an image only ever shown on one, an icon made for a dark page. That is the reference's choice. An explicit quality is the way out.
- A folder of opaque PNGs reserves for alpha it does not have, so `-j` runs fewer of them at once on a small machine.

## 5. Consequences

- `CHANGELOG.md` gets the change under Bug Fixes, scoped to `metrics`: a search on an image with alpha now scores what is visible.
- ADR-0008's search constant splits by input format, per D4. Its action item 3 already calls for a re-measure when the search's working set changes.
- The rows of `docs/measurements/palette-search-with-alpha.md` headed `as shipped` describe the search before this record.
- `crates/sqzer-wasm` and the page on `sqzer.dev` need nothing: the package scores through the same `Reference`, and the page shows what it reports.

## 6. Action items

1. [ ] D1 and D2 in `crates/sqzer-metrics/src/ssimulacra2.rs`. Tests: an opaque image scores bit for bit as before, as `Rgb` and as `Rgba` with alpha at its maximum; the colour under a clear pixel does not move the score; a stepped alpha edge, a dropped shadow and a halo each lower it; one side without alpha; `u16` and `f32` input. An offline check against libjxl's `ssimulacra2` on a few images with alpha, the numbers in the pull request.
2. [ ] Search tests through the real encoders: the palette search keeps the shadow of a synthetic logo and picks more colours than with alpha dropped; the AVIF search on a faded image whose clear pixels carry colour reaches the target under quality 100.
3. [ ] D4 in `crates/sqzer-cli/src/budget.rs`, measured as ADR-0008 measured, with its test.
4. [ ] `CHANGELOG.md`, the rustdoc of D2.
5. [ ] ADR-0013 item 4's measurement again with this in place, its result in this item: the shipped search should read as the `visible` rows of `docs/measurements/palette-search-with-alpha.md`.

---

## Sources

- [libjxl `tools/ssimulacra2_main.cc`](https://github.com/libjxl/libjxl/blob/main/tools/ssimulacra2_main.cc): the two backgrounds and the minimum
- [libjxl `tools/ssimulacra2.cc`](https://github.com/libjxl/libjxl/blob/main/tools/ssimulacra2.cc): `AlphaBlend`, before the transform to linear light
- [`docs/measurements/palette-search-with-alpha.md`](../measurements/palette-search-with-alpha.md), ADR-0013 item 4: the images and the palette measurement
- [`ravif` `AlphaColorMode`](https://docs.rs/ravif/latest/ravif/enum.AlphaColorMode.html): `UnassociatedClean` rewrites the colour of clear pixels
