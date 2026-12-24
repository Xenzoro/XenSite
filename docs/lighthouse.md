# Lighthouse

## How to run

1. Open the deployed site (not localhost) in an incognito window.
2. F12, open the Lighthouse tab.
3. Select Mobile, all categories, then Analyze page load.
4. Run 3 times and record the median score.

Alternative: [PageSpeed Insights](https://pagespeed.web.dev) runs the same test on Google's servers and shows real visitor data when available.

## Targets

| Category | Target |
| --- | --- |
| Performance | 90+ |
| Accessibility | 95+ |
| Best Practices | 95+ |
| SEO | 95+ |

## Key metrics

| Metric | Good | Measures |
| --- | --- | --- |
| LCP (Largest Contentful Paint) | under 2.5s | When the main content finishes loading |
| TBT (Total Blocking Time) | under 200ms | How long JavaScript freezes the page |
| CLS (Cumulative Layout Shift) | under 0.1 | How much the layout jumps while loading |
| FCP (First Contentful Paint) | under 1.8s | When anything first appears |

## Results log

| Date | Site / Page | Perf | A11y | BP | SEO | LCP | TBT | CLS | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-23 | charityWater (before) | 96 | 86 | 100 | 91 | 2.1s | 0ms | 0.076 | GitHub Pages, median of 3, before Next.js |
| 2026-10-23 | loreal-Project (before) | 92 | 100 | 100 | 100 | 1.8s | 0ms | 0.166 | GitHub Pages, median of 3, before Next.js |
| 2026-10-25 | XenSite (before) | 70 | 91 | 100 | 91 | 20.6s | 20ms | 0 | GitHub Pages, median of 3, before Next.js |
| 2026-10-25 | XenSite (local build, not live) | 91 | 100 | 100 | 100 | 3.2s | 10ms | 0 | Next.js `nextjs` branch served locally, median of 3, not yet deployed |
| 2026-10-25 | XenSite (after) | 95 | 100 | 100 | 100 | 2.6s | 30ms | 0 | Vercel (moved from GitHub Pages), median of 3, after Next.js |
