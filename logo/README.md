# Realm Logo System

> Single source of truth for all Realm branding.
> Source: `@realm/ui/public/logo/`

## Typography

**Font: [Switzer Bold](https://www.fontshare.com/fonts/switzer)** from Fontshare for the full Realm wordmarks and the "ealm" portion of the integrated mark. The R mark uses the fixed-diagonal vector in `realm-r-mark.svg`.

- Neo-grotesque sans-serif (closest free alternative to Aeonik Pro / Revolut)
- Bold weight (800) for maximum impact
- Default letter-spacing
- All text vectorized to paths (no font dependency)

---

## Build Integration

Logos are NOT committed to app repos. Copied during build via postinstall:

```json
{
  "postinstall": "cp -r node_modules/@realm/ui/public/logo public/ ..."
}
```

Add to `.gitignore`:
```
public/logo/
public/favicon.*
public/apple-touch-icon.png
```

---

## Logo Files

| File | Description |
|------|-------------|
| `realm-logo-{light/dark}.svg` | "Realm" wordmark (navbar) |
| `realm-wordmark-{light/dark}.svg` | "Realm" wordmark |
| `realm-r-mark.svg` | Canonical fixed-diagonal R vector |
| `realm-mark-{light/dark}.svg` | R mark only |
| `realm-integrated-wordmark-{light/dark}.svg` | R mark joined to Switzer "ealm" |
| `realm-app-{light/dark}.svg` | R in rounded square |
| `realm-token.svg` | R in circle (RLM token) |
| `favicon.svg` | Browser favicon |
| `favicon-{192/512}.png` | PWA icons |
| `apple-touch-icon.png` | iOS home screen |
| `favicon.ico` | Legacy browsers |

Run `python3 tools/generate-logo-assets.py` from the repository root to regenerate the mark-based assets. The full Switzer wordmarks and OA wordmarks retain their existing vector geometry.

## Naming

- `-light` = white (for dark backgrounds)
- `-dark` = black (for light backgrounds)

## Colors

| Color | Hex |
|-------|-----|
| Dark | `#0a0a0a` |
| Light | `#ffffff` |

---

## Usage

```tsx
import { OaLogo } from '@realm/ui';

<OaLogo variant="light" />  // White logo for dark bg
<OaLogo variant="dark" />   // Black logo for light bg
```
