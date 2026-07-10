# Mac2MacOnline — Static Website

A 15-page static HTML site for Mac2MacOnline, an R2-certified ITAD firm and enterprise IT hardware buyer. Designed in the same clean, Apple-inspired aesthetic as the Ocitech site. Ready to deploy to Netlify from GitHub.

---

## Pages

**Main:**
- `index.html` — Homepage (matches the mockup)
- `about.html` — About Mac2MacOnline
- `contact.html` — Contact / Quote Request
- `thanks.html` — Post-submission thank-you (noindex)

**Service Hubs:**
- `ai-hardware.html` — AI Infrastructure overview
- `equipment-we-buy.html` — Buying program hub
- `asset-recovery.html` — R2 ITAD program hub

**Category / SEO Landing Pages:**
- `sell-gpu-servers.html`
- `sell-server-memory.html`
- `sell-ssd-storage.html`
- `sell-apple-hardware.html`
- `sell-windows-devices.html`
- `sell-networking.html`
- `sell-decommission-lots.html`
- `sell-data-center.html`

**Supporting files:**
- `sitemap.xml`, `robots.txt`, `netlify.toml`

---

## Before you deploy — customize these 4 things

Every page uses the same contact info; search and replace across all HTML files:

1. **Phone number** — currently placeholder `(800) 555-6222` / `tel:18005556222`. Find/replace `(800) 555-6222` and `18005556222`.
2. **Email** — currently `sales@mac2maconline.com`. Find/replace with the real address.
3. **Google Analytics ID** — currently placeholder `G-XXXXXXXXXX`. Replace with the real GA4 measurement ID from your friend's Google Analytics property.
4. **Domain** — the canonical URLs, sitemap URLs, and Open Graph URLs all use `https://www.mac2maconline.com`. If the final domain is different, find/replace.

Quick way to do all four in one shell command:
```bash
sed -i '' \
  -e 's|(800) 555-6222|(206) 555-1234|g' \
  -e 's|18005556222|12065551234|g' \
  -e 's|sales@mac2maconline\.com|actual@address.com|g' \
  -e 's|G-XXXXXXXXXX|G-YOURREALID|g' \
  -e 's|https://www\.mac2maconline\.com|https://actualdomain.com|g' \
  *.html sitemap.xml robots.txt
```

(On Linux, drop the `''` after `-i`.)

---

## Deploy to Netlify

1. Push this folder to a new GitHub repo.
2. In Netlify: **Add new site → Import an existing project → GitHub**, pick the repo.
3. Build settings: **leave both `Build command` and `Publish directory` blank** (or use `.` for publish directory). Netlify picks up `netlify.toml`.
4. Deploy. Netlify auto-detects the `data-netlify="true"` forms — no extra config needed.
5. Set the custom domain (`mac2maconline.com` and `www.mac2maconline.com`) in **Domain management**. Enable HTTPS.

### Form submissions

Form data lands in Netlify's **Forms** dashboard. Set up email notifications there (**Forms → Settings → Form notifications → Add notification**) so quote requests get emailed to sales when they come in.

The three form names used across the site are: `quote`, `contact`, `recovery`, and the per-category `quote-gpu`, `quote-ram`, `quote-storage`, `quote-apple`, `quote-windows`, `quote-networking`, `quote-decom`, `quote-datacenter`. All post to `/thanks.html` on success.

---

## SEO — what's already in place

Every page has:
- Unique `<title>` (55–72 chars, keywords first)
- Unique `<meta description>` (~180 chars)
- `<link rel="canonical">` to the absolute URL
- Full Open Graph + Twitter Card tags
- `LocalBusiness` JSON-LD schema (on every page, in the shared `<head>`)
- `FAQPage` JSON-LD schema (on the homepage + every category page)
- Semantic HTML with proper `<h1>` / `<h2>` hierarchy
- Breadcrumb navigation on inner pages
- Internal linking via the "Related" pill row at the bottom of every category page
- Footer sitemap (5 sections × 4 links) on every page
- `sitemap.xml` submitted to search engines
- `robots.txt` that allows everything except `/thanks.html`

### After deploying

1. Submit `sitemap.xml` in Google Search Console and Bing Webmaster Tools.
2. Add the site to Google Business Profile (LocalBusiness schema is set up to complement it).
3. Verify the R2 certification wording is accurate for your friend's actual R2 certification status. If not R2-certified yet, replace the `nav-r2` badge and the R2-related copy with something honest (e.g. "e-Stewards" or plain "Certified ITAD").

---

## Design system

If your friend or a designer wants to tweak the look, the visual language is:

- **Font:** system stack, `-apple-system` (SF Pro on macOS/iOS, San Francisco-alike on other platforms)
- **Primary blue:** `#1F4EE8` (`--accent`)
- **R2 green:** `#0A8A4A` (`--green`)
- **Text:** `#1D1D1F` primary, `#6E6E73` secondary, `#86868B` tertiary
- **Backgrounds:** `#FFFFFF` primary, `#F5F5F7` alt, `#1D1D1F` dark
- **Category badge colors** (six): black (AI), blue (R), green (S), orange (A), purple (W), gray (D)
- **Radii:** 20px large, 14px medium, 10px small
- **Type scale on the hero:** `clamp(38px, 5.4vw, 68px)`

All CSS lives inline in each page (as `<style>` in `<head>`) — no external stylesheet, no build step. If you want to edit the styles across the whole site, edit `_shared.py`'s `CSS` block and re-run the build scripts (see below).

---

## Rebuilding after edits

The pages were generated from Python scripts, so if you want to change something that appears on every page (nav, footer, CSS), you can edit `_shared.py` and re-run:

```bash
python3 build_index.py       # homepage
python3 build_hubs.py         # 3 hub pages
python3 build_static.py       # about, contact, thanks
python3 build_categories.py   # 8 category / SEO pages
```

The build scripts (`build_*.py` and `_shared.py`) are development artifacts — they don't need to ship. You can `.gitignore` them or delete them before deploying. Netlify only needs the `.html`, `.xml`, `.txt`, and `.toml` files.

---

## Suggested `.gitignore`

```
# build artifacts (safe to keep in repo if you want future edits, but Netlify ignores them)
_shared.py
build_*.py
__pycache__/
shot-*.png
mobile-*.png
```

---

## What's not included (yet)

- **Open Graph image** (`/og-default.png`) — the code references it but the actual PNG isn't in the repo. Create a 1200×630 PNG that shows the Mac2Mac Online wordmark on a clean background and drop it in as `og-default.png`. Until then, social shares will show a broken image preview.
- **Real photography** — the hero and split sections use SVG illustrations. If your friend has real photos of his facility, servers, or team, they'll upgrade the pages significantly. The mockup image would work well as the hero.
- **Blog / news section** — not included in the 15 pages. Easy to add if he wants one for SEO.
