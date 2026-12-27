# Image placement handoff — 28 December 2026

Base: cab113950c7375838da750a2e186b9a751f7f75d.

Each ready image can keep its own placement: full width, article (up to 720 px), one/two-column grid, or main image. These change only sizes/loading hints and the manifest; the encoded assets do not change. Hero uses eager loading with high fetch priority; other placements stay lazy. The HTML supplies hints, not layout CSS.

Checks:
- Baseline: 19 unit tests; candidate: 23 passed. Production build and generated fixtures passed.
- Chromium 158.0.8127.0: all 13 browser journeys passed (the pre-existing 12 plus placement).
- The placement journey downloaded two real ZIPs before/after changing three different images. Manifest and HTML agreed; file paths, dimensions, asset bytes and every encoded image were byte-identical between the ZIPs.
- In two fresh DPR=1 browser viewports, the actual exported HTML loaded its grid image from the 640 px file at viewport width 1000, and the 900 px file at 1800. No network was used for this fixture.
- Russian/English and dark/light axe checks passed in Chromium; 390 px layout has no page overflow. The new Russian control was visually checked.
- Offline workflow, corrupt/oversize input, EXIF orientations, alpha, exporter cancellation/retry and extreme portrait checks passed.

Reproduce with the project's normal Chromium browser setup:
```sh
npm ci
npm test
npm run fixtures
npm run build
npm run test:e2e -- --project=chromium
```

The new browser-selection assertions use fresh viewport contexts and a synthetic local response from the actual ZIP. This is not a promise that every browser, network condition or cache chooses the same resource. Firefox/WebKit and physical phones were not rerun during this candidate pass. No publication yet.
