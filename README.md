# ShopWatch — landing page

Single file. No build step, no framework, no dependencies.

## The concept

The page is an **incident log**. A vertical time rail runs down the left with real
tick marks and a playhead that tracks your scroll position. Every section opens as
a log entry with a timestamp and a severity level.

As you scroll into the failures section, the page's accent colour shifts from mint
(`OK`) through sand (`WARN`) to coral (`ERROR`), then resolves back. **Severity is
the navigation** — the colour system encodes meaning rather than decorating.

Type is the second half of the personality: **Instrument Serif** for the human
statements against **JetBrains Mono** for everything the machine says.

## Deploy to GitHub Pages

1. Create a repo named `shopwatch`
2. Upload every file in this folder to the repo root
3. **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`**
4. Live in about a minute at `https://YOURNAME.github.io/shopwatch/`

## Change these before publishing

| Find in `index.html` | Replace with |
|---|---|
| `hakkache.github.io/shopwatch` | your Pages URL — appears 4× (canonical, 2× OG, Twitter) |
| `hakkache.gumroad.com/l/ShopWatch` | your Gumroad URL — 5× |
| `$49` | your price — 5× |
| `Mohamed Hakkache` | your name — footer and author meta |

Same URL also lives in `robots.txt` and `sitemap.xml`.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site — HTML, CSS and JS inline |
| `og-cover.png` | 1280×720 social card |
| `favicon.svg` · `favicon-192.png` · `apple-touch-icon.png` | Icons |
| `robots.txt` · `sitemap.xml` · `.nojekyll` | Search + Pages config |

## Adding your screenshots

The `#s-build` section is where proof belongs. Once your dashboards exist, add
them there — the SRE dashboard, the security map, a trace ID returning five
services, `make verify` all green. Drop images inside the `.panel` block so they
inherit the terminal framing.

## How it holds up

- **Works with JavaScript disabled.** The `js` class is only applied if the browser
  has `IntersectionObserver` and `requestAnimationFrame`; otherwise nothing is
  hidden in the first place. Verified by rendering with all scripts stripped.
- The whole enhancement layer is wrapped in `try/catch` — a throw restores
  everything rather than leaving a blank page.
- `prefers-reduced-motion` disables the counter, the reveals and the pulse.
- Keyboard focus visible, one `<h1>`, semantic sections, responsive to 360px.
- Time rail hides below 1000px; the page reads normally without it.

## SEO

Open Graph, Twitter card, canonical, `robots.txt`, `sitemap.xml`, plus two JSON-LD
blocks: `Product` with offer and 30-day return policy, and `FAQPage` — which makes
the FAQ eligible for expandable rich results in Google.

## Palette

| Token | Hex | Means |
|---|---|---|
| `--void` | `#0d0e12` | page |
| `--ok` | `#4ec9a7` | healthy |
| `--warn` | `#e0a458` | degraded |
| `--err` | `#e2574c` | failed |
| `--sev` | live | retuned on scroll by JS |
