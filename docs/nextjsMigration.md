# Next.js Migration

Copy the template below for each project moved to Next.js.

## Checklist

* Record Lighthouse scores before migrating.
* Use static generation for pages that don't need live data.
* Replace `<img>` with `next/image`.
* Load fonts with `next/font`.
* Move shared pieces (navbar, footer) into a layout.
* Keep components server side unless they need interactivity.
* Record Lighthouse scores after deploying and compare.

## Lessons

### GitHub Pages (static export)

* Set `output: 'export'` and `basePath: '/repoName'` in next.config so the build lands in `out/` with the right URL prefix.
* Remove `cacheComponents` (create-next-app enables it): it fails the build in export mode, so `ensureStatic` can't be used. The export already fails the build on anything that renders per request.
* `next/image` can't optimize in a static export: set `images.unoptimized: true` and convert images to WebP by hand.
* `next/image` does not add `basePath` to `src`: prefix it yourself.
* Keep the exact image aspect ratio when resizing (width and height attributes): a rounded ratio shifts everything below it.
* Deploy with a GitHub Actions workflow on push to main, and set Settings, Pages, Source to GitHub Actions before merging, or the live site breaks.

### Measuring

* Lighthouse's simulated LCP counts every script requested before LCP, so the React runtime (about 185 KB gzip) can raise LCP and TBT even when the heading paints in the first frame.
* Test locally with a server that compresses (for example `npx serve`), or uncompressed JS makes the scores look far worse than production.

## Template

### Project: NAME

* Repo:
* Live URL:
* Date migrated:

| | Perf | A11y | BP | SEO | LCP | TBT | CLS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Before | | | | | | | |
| After | | | | | | | |

Notes:

---

### Project: charityWater

* Repo: [Xenzoro/charityWater](https://github.com/Xenzoro/charityWater)
* Live URL: https://xenzoro.github.io/charityWater/ (before, GitHub Pages)
* Date migrated:

| | Perf | A11y | BP | SEO | LCP | TBT | CLS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Before | 96 | 86 | 100 | 91 | 2.1s | 0ms | 0.076 |
| After | | | | | | | |

Notes:

* Before: median of 3 Mobile runs, Lighthouse 13.4.1, 2026-10-23. Run 2 is the median.
* Before failing audits: render blocking requests (est. 1,140ms), unused CSS (41 KiB), unsized images, cache lifetimes, font display, no meta description, heading order, link with no name, `user-scalable=no`, no `<main>` landmark.

---

### Project: loreal-Project

* Repo: [Xenzoro/loreal-Project](https://github.com/Xenzoro/loreal-Project)
* Live URL: https://xenzoro.github.io/loreal-Project/ (before, GitHub Pages), https://loreal-project.vercel.app/ (after, Vercel)
* Date migrated: 2026-10-25

| | Perf | A11y | BP | SEO | LCP | TBT | CLS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Before | 92 | 100 | 100 | 100 | 1.8s | 0ms | 0.166 |
| After | | | | | | | |

Notes:

* Before: median of 3 Mobile runs, Lighthouse 13.4.1, 2026-10-23. Run 1 is the median.
* Before failing audits: render blocking requests (est. 890 to 950ms, Google Fonts and Material Icons CSS), layout shifts (CLS 0.166, product grid and Selected Products panel move when JS renders the cards), unsized images (logo), cache lifetimes (10 min on GitHub Pages), font display (Material Icons), image delivery (logo PNG, est. 5 KiB).
* Migration: branch `nextjs` merged 2026-10-25, Next.js 16 static export deployed on Vercel (basePath only for Pages builds, via `process.env.VERCEL`), chat still calls the existing Cloudflare Worker. Local Lighthouse estimate (gzip, same machine for both): Perf 78 to 92, CLS 0.374 to 0, FCP 2.3s to 0.8s, TBT 0 to about 200ms.

---

### Project: XenSite

* Repo: [Xenzoro/XenSite](https://github.com/Xenzoro/XenSite)
* Live URL: https://xensite-black.vercel.app/ (after, Vercel). Before: https://xenzoro.github.io/XenSite/ (GitHub Pages)
* Date migrated: 2026-10-25

| | Perf | A11y | BP | SEO | LCP | TBT | CLS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Before | 70 | 91 | 100 | 91 | 20.6s | 20ms | 0 |
| Local build (not live) | 91 | 100 | 100 | 100 | 3.2s | 10ms | 0 |
| After | 95 | 100 | 100 | 100 | 2.6s | 30ms | 0 |

Notes:

* Before: median of 3 Mobile runs, Lighthouse 13.4.1, 2026-10-25. Run with the Lighthouse CLI driving desktop Chrome headless (same Mobile settings as DevTools), not the DevTools tab. Run 3 is the median.
* Before failing audits: image delivery (est. 3,390 KiB, `selfie2.JPG` is 2.1 MB and `selfiecropped.jpg` is 1 MB, LCP is the profile photo), cache lifetimes (10 min on GitHub Pages), total page weight (3.9 MB), render blocking requests (est. 480ms), unused CSS (32 KiB, Bootstrap), unsized images, font display, forced reflow, color contrast, heading order, no `<main>` landmark, no meta description.
* Local build (not live yet): median of 3 Mobile runs, Lighthouse 13.4.1, 2026-10-25, same CLI and Windows Chrome headless setup as the baseline, against the `nextjs` branch build served from `out/` under `/XenSite` by a local gzip server (GitHub Pages also gzips). Run 2 is the median; all three scored the same. The After row waits for the live site.
* Local build remaining audits: unused JavaScript (est. 53 KiB, React and Next runtime), cache lifetimes (only matters on the 10 minute Pages cache), legacy JavaScript (est. 14 KiB), image delivery (est. 36 KiB, project covers served wider than the 375px cards). Observed first paint in this headless setup is about 2.4s for both the baseline and the local build, so the before and after numbers are comparable.
* After: median of 3 Mobile runs, Lighthouse 13.4.1, 2026-10-25, same CLI and Windows Chrome headless setup as the baseline, against the live site. The site moved from GitHub Pages to Vercel, so hosting changed along with the code (Vercel served the document in 133ms). Run 2 is the median; all three scored 95/100/100/100.
* After remaining audits: unused JavaScript (est. 28 KiB, React and Next runtime), image delivery (est. 36 KiB, project covers served wider than the cards on a phone), legacy JavaScript (est. 14 KiB). Total page weight 368 KiB, down from 3.9 MB.
