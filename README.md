# SWCPN newsletter images

Permanent public hosting for photos used in the SWCPN monthly newsletter (sent through Kit).
Served by Vercel. Nothing here is linked from plantchurch.org.

## Layout

```
YYYY-MM/            one folder per issue, e.g. 2026-12/
  church-slug.jpg   email-ready photos: 1128px wide, JPEG, under ~250 KB
_check/ping.png     tiny test image used to confirm the deployment is live
```

## Rules

- Never rename, move or delete an image after its issue has been sent; old emails still load it.
- File names: lowercase, hyphens, no spaces (e.g. `la-trinidad-worship.jpg`).
- Get the planter's permission before publishing a photo. No identifiable minors without parent permission.

Image URL pattern: `https://<vercel-domain>/YYYY-MM/<file>.jpg`
