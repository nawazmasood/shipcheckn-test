# ShipCheck controlled demo website

A single-page fictional business landing page with reproducible broken and fixed states for demonstrating ShipCheck.

## Run locally

From this folder:

```bash
python -m http.server 8000
```

Open:

- Broken state: http://localhost:8000/?mode=broken
- Fixed state: http://localhost:8000/?mode=fixed

The **Apply fixes** button switches to the fixed state; **Reset** returns to the broken state. The path stays the same and the `mode` query parameter makes each state reproducible for browser scans.

## Deliberate demo findings in broken mode

- Missing page title and description metadata
- Empty Open Graph metadata and canonical URL
- Broken hero image and missing alt text
- Broken navigation destination
- Mobile horizontal overflow
- Placeholder / TODO copy
- Empty accessible name on the CTA button

Fixed mode corrects these demo issues. The page uses a remote Unsplash image in fixed mode, so an internet connection is needed for that image. This is a demo target, not a real production website or a substitute for security testing.
