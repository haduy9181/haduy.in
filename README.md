# haduy.in — portfolio baseline v1.0

Original static website, preserved without visual changes. No build step or dependencies required. Run from this directory:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/. Serve from the root because asset and navigation URLs are root-relative. Google Fonts requires network access. The existing CNAME and canonical URLs target haduy.in; no deployment was performed.

Pages: home, about, design-system, onboarding, block-system, repositioning, ai-report. Original 404 fallback, sitemap, robots and assets retained.
