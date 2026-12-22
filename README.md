# Codavids — Company Website

Static, multipage company website for **Codavids**, a Colombia-based marketing and content operations company serving LATAM. It exists to support the company's public presence and the TikTok Developer application / Content Posting API audit, and it doubles as the production site.

- **No backend, no build step, no external runtime dependencies.** Pure HTML, CSS and a small vanilla JS file.
- **Relative links only** (`index.html`, `tiktok.html`, `privacy.html`, `terms.html`, `#anchors`), so the site works at any host, subdomain or subpath. No canonical URLs, no external fonts or images, no analytics or trackers.
- **Accessible baseline:** semantic landmarks, skip link, visible focus states, descriptive titles, mobile menu with `aria-expanded`, reduced-motion support.
- **Design:** system font stacks (serif display + sans body + mono labels), CSS variables for a consistent color system, inline SVG icons and logo, responsive from ~360px up to wide desktop.

> **Status:** not deployed yet. Choose hosting and a domain, then deploy (see below).

---

## File map

| Path | Purpose |
| --- | --- |
| `index.html` | Home: hero, 4 services, 6 industries, "How we work" 5-step operations section, contact CTA, footer. |
| `tiktok.html` | TikTok Integration page written for TikTok reviewers: who we are, what we integrate, Login Kit (OAuth 2.0) + scopes, Direct Post flow, Upload as Draft flow, data handling & compliance, contact. |
| `privacy.html` | Privacy Policy covering the website and the TikTok integration. Effective December 22, 2026. |
| `terms.html` | Terms of Service (Colombia governing law). Effective December 22, 2026. |
| `styles.css` | All styling, design tokens, responsive rules, print and reduced-motion rules. |
| `script.js` | Mobile menu toggle (click, Escape, outside click, resize) — no tracking. |
| `favicon.svg` | SVG favicon / logo mark (also inlined in page headers and footers). |
| `docs/tiktok-api-application.md` | Ready-to-copy answers for the TikTok Developer application form, plus a field mapping table and pre-submit checklist. |
| `README.md` | This file. |

No `robots.txt`, `sitemap.xml` or canonical URLs are included on purpose: the final URL is not decided yet.

---

## Local preview

From the repository root (Python 3):

```sh
python -m http.server 8080
```

Then open <http://localhost:8080/> (and `/tiktok.html`, `/privacy.html`, `/terms.html`).

Any static server works, for example `npx serve .` if Node is available. Opening `index.html` directly via `file://` also works, but serving over HTTP is closer to production and lets you verify status codes.

---

## What to replace before deploying

### 1. Contact email (REQUIRED before submitting the TikTok application)

`contact@codavids.com` is a **placeholder**. Replace every occurrence with David's real, monitored email address. Search the repo for `contact@codavids.com` and replace both the `mailto:` href and the visible text.

Current occurrences (18 total, line numbers at the time of writing):

| File | Lines |
| --- | --- |
| `index.html` | 300, 307, 350 |
| `tiktok.html` | 474, 481, 524 |
| `privacy.html` | 311, 316, 332, 339, 382 |
| `terms.html` | 253, 257, 273, 280, 323 |
| `docs/tiktok-api-application.md` | 8, 76 |

A quick way to find them all:

```sh
grep -rn "contact@codavids.com" --include="*.html" --include="*.md" .
```

(On PowerShell: `Select-String -Path *.html,docs/*.md -Pattern "contact@codavids.com"`.)

Do **not** invent a domain mailbox you don't control — the email must actually receive mail when TikTok reviewers write to it.

### 2. Other placeholders / pending items

- **Public website URL:** not decided. Keep links relative and do not add canonical URLs until the domain is final. Once the site is live, add the final URL to the TikTok Developer Portal and to `docs/tiktok-api-application.md`.
- **Address / phone / social profiles:** intentionally omitted (no facts provided). Do not add fake ones.
- **Copyright year:** `© 2026 Codavids` is static in every page footer (per requirement). Update by search/replace in future years.
- **Client names:** none are mentioned anywhere; keep it that way unless real, consented mutual clients exist (see `docs/tiktok-api-application.md`).

---

## Deployment

The site is plain static files with relative links. Deploy the repository root; no build command, no output directory, no environment variables.

### Cloudflare Pages — Direct Upload (fastest, no Git needed)

1. Go to the Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets** (or "Direct Upload").
2. Name the project (e.g. `codavids-site`).
3. Drag the site folder (the repo root, containing `index.html`) or select the files. Do not upload `.git/` or `docs/` if you prefer a minimal upload, though they are harmless.
4. Deploy. Cloudflare gives you a `https://<project>.pages.dev` URL.
5. Later, add a custom domain under the project's **Custom domains** tab.

### Cloudflare Pages — Git integration (auto-deploy on push)

1. Push this repository to GitHub (or GitLab).
2. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git** → select the repo.
3. Build settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/` (or leave empty / `.`)
4. Save and deploy. Every push to the production branch redeploys automatically; other branches get preview URLs.

### Netlify Drop

1. Open <https://app.netlify.com/drop>.
2. Drag the site folder (repo root) onto the drop area.
3. Netlify returns a `https://<random>.netlify.app` URL immediately.
4. Claim the site (create a free account) to keep it, rename it, or attach a custom domain under **Domain management**.

Alternatively, with the Netlify CLI: `netlify deploy --prod --dir .` from the repo root.

### GitHub Pages

1. Push the repository to GitHub.
2. Repo **Settings** → **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main` (or your default branch), folder `/ (root)`. Save.
4. Wait for the Pages build; the site appears at `https://<user>.github.io/<repo>/`. All links are relative, so the `/repo/` subpath works without changes.
5. For a custom domain, add it under **Custom domain** on the same page and configure DNS as GitHub instructs.

### After deploying: update the TikTok Developer Portal

1. Confirm all four pages load over HTTPS: `/`, `/tiktok.html`, `/privacy.html`, `/terms.html`.
2. In the TikTok Developer Portal, set **Company Website** to the final public URL (top-level URL; reviewers can reach Privacy Policy and Terms from the footer of every page).
3. Fill the remaining fields using `docs/tiktok-api-application.md` (long description verbatim, or the short fallback if the form's limit requires it).
4. Make sure the portal's requested scopes match the site: `user.info.basic`, `video.publish`, `video.upload`.
5. Only then submit the application / Content Posting API audit.

---

## Audit checklist

Use this before submitting to TikTok and after any site change:

- [ ] `contact@codavids.com` replaced with a real, monitored email in all 4 HTML pages and the docs file.
- [ ] Site deployed over HTTPS at the final public URL; `index.html`, `tiktok.html`, `privacy.html`, `terms.html` all return HTTP 200.
- [ ] Footer on every page links to Privacy Policy, Terms of Service and TikTok Integration, and those links work.
- [ ] TikTok Integration page shows: who Codavids is, Login Kit + the three scopes, Direct Post (Query Creator Info → account/privacy/settings display → explicit consent → initialize + chunked upload → status tracking), Upload as Draft, and data-handling/compliance commitments.
- [ ] Privacy Policy effective date and Terms effective date both read **December 22, 2026**; Terms state Colombia governing law.
- [ ] No lorem ipsum, no invented clients, testimonials, team members, awards, phone numbers, addresses, social handles, metrics or revenue claims.
- [ ] No analytics, tracking pixels, external fonts/images or contact-form backend.
- [ ] Mobile nav opens/closes on a phone-width viewport (360–400px) and links navigate correctly; layout holds on desktop.
- [ ] Company Website in the TikTok Developer Portal matches the live URL.
- [ ] `docs/tiktok-api-application.md` long description is copied verbatim; "Top 5 mutual clients" is not fabricated.
- [ ] Contact email in the TikTok Developer account matches the published site email.
