# KC Labs logo

Stable, public hosting for the **KC Labs** logo — primarily for email signatures, where you need the image at a fixed URL that won't move. Served via GitHub Pages.

## Which URL to use

Once the custom domain is live (see [Custom domain](#custom-domain)):

```
https://logo.kclabs.org/kc-labs-logo.png
```

Works today, on the GitHub Pages default domain:

```
https://kclabs-org.github.io/logo/kc-labs-logo.png
```

|              |                              |
| ------------ | ---------------------------- |
| Format       | PNG, transparent background  |
| Native size  | 274 × 224 px (2× for retina) |
| Display size | 137 × 112 px                 |

## Use in an email signature

Reference it as a **linked** image — never *upload* or *embed* it. Linked images are fetched by the recipient's mail client, so they render inline and never show up as an attachment:

```html
<img src="https://logo.kclabs.org/kc-labs-logo.png" alt="KC Labs"
     width="137" height="112"
     style="display:block;border:0;outline:none;text-decoration:none;width:137px;height:112px;" />
```

In Gmail: *Settings → See all settings → General → Signature → Insert image → **By URL*** and paste the URL above. Do **not** use *Upload* — that embeds the image and is what makes it show as an attachment for some recipients.

> **Dark mode:** the wordmark is navy (`#0C1A8D`) on a transparent background, so it can be hard to read against dark backgrounds in dark-mode mail clients. If you need that, add a white-plate variant alongside this file.

## Custom domain

`logo.kclabs.org` is served from this repo via GitHub Pages. It needs one DNS record on the **kclabs.org** Cloudflare zone:

| Type  | Name   | Target                 | Proxy                      | TTL  |
| ----- | ------ | ---------------------- | -------------------------- | ---- |
| CNAME | `logo` | `kclabs-org.github.io` | **DNS only** (grey cloud) | Auto |

DNS-only (not proxied) lets GitHub provision the Let's Encrypt certificate. Once the record resolves, add a `CNAME` file containing `logo.kclabs.org` to this repo and turn on **Enforce HTTPS** in Settings → Pages.

## Files

| File                             | Purpose                                                          |
| -------------------------------- | --------------------------------------------------------------- |
| `kc-labs-logo.png`               | Canonical logo — use this                                       |
| `kc-lab-logo_lime-green-blue.png` | Original filename; kept so existing signatures keep working     |

## Updating the logo

Replace `kc-labs-logo.png` (keep the same dimensions) and push to `main`. GitHub Pages redeploys automatically; allow a few minutes plus cache expiry (`Cache-Control: max-age=600`).
