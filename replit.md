# Chef Alvo AI Studio

Cinematic AI branding agency website for Chef Alvo AI Studio, Nairobi — with embedded autoplay videos in the Studio section that link to WhatsApp.

## Run & Operate

- `pnpm --filter @workspace/chef-alvo run dev` — run the website (port 24536)
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: Static HTML served via Vite (no React mount — site is self-contained HTML)
- CSS/JS: All inline in `artifacts/chef-alvo/index.html`
- Videos: Served from `artifacts/chef-alvo/public/videos/`

## Where things live

- `artifacts/chef-alvo/index.html` — the full site (modified from `attached_assets/chefalvo-final_1780030654598.html`)
- `artifacts/chef-alvo/public/videos/` — the 7 embedded video files
- `artifacts/chef-alvo/src/main.tsx` — empty stub (Vite entry, not used)

## Architecture decisions

- The site is a self-contained HTML file with all CSS and JavaScript inline.
- Videos are copied from `attached_assets/` to `public/videos/` so they are served at runtime.
- All 7 video tiles use `autoplay loop muted playsinline` and link to WhatsApp on click.
- Video tiles are appended after the existing image tiles inside `#studioGrid` with `data-cat="Video"` for the filter.
- The `sitemap.xml` and `robots.txt` from attached assets are canonical for the chefalvo.com domain.

## Product

- Full cinematic AI branding website for chefalvo.com
- Studio section with 18 image tiles + 8 video tiles (1 original + 7 new)
- Videos autoplay on loop, muted, and clicking opens WhatsApp chat
- Navigation, preloader, scroll animations, call strip, WhatsApp float button, ERP login gate

## User preferences

- Videos must autoplay loop muted — clicking any video opens WhatsApp chat
- Videos placed in studio section AFTER the images

## Gotchas

- The HTML file has all assets (images) embedded as base64 — it is ~4.4MB
- Do NOT run a regex on alt attributes without accounting for valid `alt="text" class=` patterns
- Vite will warn about HTML parsing for very long base64 lines — this is non-fatal
