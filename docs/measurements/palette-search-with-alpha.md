# The palette search on images with alpha

What ADR-0013 item 4 asked for: the search of `png:colors=auto` on images with alpha, on logos and on icons, the three images of ADR-0012 among them. ADR-0013 section 1 measured the opaque corpus; this is the same measurement on images it did not cover. ADR-0014 decides what follows from it.

## Method and images

Measured on 2026-12-01 for ADR-0013 item 4, by the method of ADR-0013 section 1: the same grid of 63 sizes at both dithers, through `OxipngEncoder` at effort 2, and the search as shipped, replayed over the grid's trials in a scratch crate outside the repository. On the 246 searches checked against `Sqzer::encode` itself the replay picks the same size in the same number of encodes. 123 images, every one with alpha:

```text
photo, faded, colour kept     41   CID22-512/validation under a radial fade, clear at the inscribed
                                   circle and beyond; clear pixels keep the photograph's colour
photo, faded, colour zeroed   41   the same, clear pixels written as 0,0,0,0, as most exporters do
screenshot, 60 %              10   gb82-sc at 60 % opacity, 640 x 480 to 2940 x 1912
logo, soft shadow              7   six Simple Icons logos in their brand colour, 400 px on a 512 px
                                   canvas with a soft drop shadow, and the sqzer.dev icon at 512 px
icon, line                     8   Lucide, 256 px, one colour
icon, flat                     8   Twemoji, 256 px
icon, shaded                   8   Fluent Emoji 3D, 256 px, decoded from the package's lossy WebP
```

The first, fourth and third groups are ADR-0012's three images with alpha, made again the same way, many times over.

## What the score sees

`Reference` drops alpha before it scores (`crates/sqzer-metrics/src/ssimulacra2.rs`). The search on these images therefore scores the colour channels alone, the colour under clear pixels included, which nobody sees and which `quantizr` does not keep. Every trial was scored that way, as shipped, and the way libjxl's `ssimulacra2` tool scores an image with alpha: blended over 0.1 and over 0.9 in sRGB-encoded values, the worse of the two. That second score is `visible` below.

## The curves

The median score at 256 colours, dither 100. At dither 0 the faded photographs score 29.3 visible and the rest within 1 of these:

```text
                              as shipped   visible   over 0.5
photo, faded, colour kept        -66.7       49.6      68.7
photo, faded, colour zeroed       59.7       49.6      68.7
screenshot, 60 %                  93.7       93.5      94.9
logo, soft shadow                 97.4       95.0      96.8
icon, line                       100.0      100.0     100.0
icon, flat                       100.0      100.0     100.0
icon, shaded                     -54.1       82.0      82.3
```

The largest drop from fewer colours to more along each of the 123 curves:

```text
as shipped, dither 0:     median 1.25   p90 19.65   max 153.71   over 1 point on 65 of 123
as shipped, dither 100:   median 1.37   p90  9.12   max 114.94   over 1 point on 67 of 123
visible, dither 0:        median 1.24   p90  9.59   max  88.68   over 1 point on 69 of 123
visible, dither 100:      median 2.26   p90 11.34   max  45.35   over 1 point on 80 of 123
```

Most of the visible drops sit at 64 colours or fewer, and the largest are faded photographs going from 2 colours to 3, far under any useful target.

## The search as shipped

What the shipped search reports, at dither 100, against what its pick scores visibly. `miss` counts picks reported as reaching that score more than 1 under the target visibly; `unreached` counts images the search reports as missing that reach visibly somewhere on the grid, with the colours and size the search spent on them over the fewest colours and smallest file that reach visibly:

```text
                              target   reported   miss   visible - target   unreached   colours   size
photo, faded, colour kept       70       0/41       -           -              3/41       1.12    1.03
photo, faded, colour zeroed     70       6/41      6/6        -3.7               -
screenshot, 60 %                70      10/10      0/10       +8.8               -
logo, soft shadow               70       7/7       6/7       -31.5               -
icon, line                      70       8/8       0/8       +13.5               -
icon, flat                      70       8/8       8/8       -13.5               -
icon, shaded                    70       0/8        -           -              8/8        3.41    1.56
photo, faded, colour zeroed     80       1/41      1/1       -19.0               -
screenshot, 60 %                80      10/10      0/10       +5.5               -
logo, soft shadow               80       7/7       7/7       -31.2               -
icon, line                      80       8/8       0/8        +3.5               -
icon, flat                      80       8/8       3/8        -0.4               -
icon, shaded                    80       0/8        -           -              7/8        1.68    1.20
```

`visible - target` is the median over the picks reported as reaching; the worst are 62 under for a logo and 21 under for a flat icon. Dither 0 shows the same pattern, and at 90 the line icons join the misses, all eight by 6 to 11 points. Two failures, both of the score and not of the search. Where clear pixels carry colour, `quantizr` replaces it and the score as shipped falls below zero, so nothing reaches, the search spends its last encode on 256 colours, and the shaded icons come out 1.2 to 1.6 times the size they need at 70 and 80. Where they do not, an edge's anti-aliasing and a soft shadow live in alpha alone, the score as shipped never sees them go, and the search settles on 3 to 5 colours for logos that need 7 to 17, and on 3 to 7 for flat icons that need 4 to 10. The sqzer.dev icon, a hard-edged tile with nothing soft in it, is the one logo it gets right. Seen over 0.1 grey, the pick for the Git logo, 3 colours, has lost its shadow and its smooth edge, and the Twemoji rocket at 6 colours has jagged edges. The screenshots at a uniform 60 % are scored fairly, and the search keeps a few more colours than it needs: blended, the contrast is lower.

## The search scored visibly

The same search scored visibly, set against the grid scored visibly, in the terms of ADR-0013 section 1, dither 100:

```text
                                 reachable   encodes   size mean   size max   colours mean
photo, faded, colour kept   70      3/41       5.67      1.014       1.027       1.067
screenshot, 60 %            70     10/10       5.00      1.018       1.098       1.020
logo, soft shadow           70      7/7        4.00      0.992       1.000       0.984
icon, line                  70      8/8        4.00      1.000       1.000       1.000
icon, flat                  70      8/8        4.75      1.001       1.010       1.000
icon, shaded                70      8/8        5.00      1.001       1.024       0.999
screenshot, 60 %            80     10/10       4.70      1.012       1.066       1.064
logo, soft shadow           80      7/7        4.86      1.042       1.243       1.029
icon, line                  80      8/8        4.00      1.000       1.000       1.000
icon, flat                  80      8/8        3.62      1.018       1.128       1.076
icon, shaded                80      7/8        4.86      1.020       1.044       1.049
```

It reaches every image the grid says it can, in at most six encodes, within a few percent of the fewest colours, as on the opaque corpus. The faded photographs read the same with their clear pixels kept or zeroed, which a visible score cannot tell apart, and reach 70 on 3 of 41 and 80 nowhere: under a soft fade a photograph scores about 50 at 256 colours, the blend over 0.1 costing most. A colours mean under 1 is a size between two grid points.

## Sources

- [ADR-0013](../adr/0013-palette-size-search.md), section 1: the method, and the opaque corpus
- The corpora are `codec-corpus`'s, as `tools/calibrate` downloads them: `CID22/CID22-512/validation`, `gb82-sc`
- The logos and icons, from npm on 2026-12-01: [`simple-icons`](https://www.npmjs.com/package/simple-icons) 16.39.0 (CC0-1.0), [`lucide-static`](https://www.npmjs.com/package/lucide-static) 1.85.0 (ISC), [`@twemoji/svg`](https://www.npmjs.com/package/@twemoji/svg) 15.0.0 (MIT, graphics CC-BY 4.0), [`@lobehub/fluent-emoji-3d`](https://www.npmjs.com/package/@lobehub/fluent-emoji-3d) 1.1.0 (MIT); the SVGs rasterised by `sqzer`'s `resvg` backend, the fades and shadows made with ImageMagick 6.9
- [libjxl `tools/ssimulacra2_main.cc`](https://github.com/libjxl/libjxl/blob/main/tools/ssimulacra2_main.cc): an image with alpha is blended over 0.1 and 0.9 and scored the worse of the two; the blend is in `tools/ssimulacra2.cc`, before the transform to linear light
