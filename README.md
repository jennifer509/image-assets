# image-assets

Public-hosted brand and image assets for ZeroArc — independent of any subdomain or app deployment.

## Current assets

| File | Purpose | Direct URL (jsDelivr CDN) |
|---|---|---|
| `signature.png` | Email signature image | https://cdn.jsdelivr.net/gh/jennifer509/image-assets@main/signature.png |

## Why here

Email signatures and other long-lived references need hosting that doesn't depend on specific apps or subdomains staying up. A public GitHub repo served via jsDelivr CDN is free, reliable, and domain-independent.

## Adding new assets

```bash
git clone https://github.com/jennifer509/image-assets.git
cd image-assets
# drop file in
git add filename.png
git commit -m "add: filename"
git push
```

Then reference via: `https://cdn.jsdelivr.net/gh/jennifer509/image-assets@main/filename.png`
