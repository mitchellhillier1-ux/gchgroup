
# GCH Consulting — Astro Framework Site (GitHub Pages)

This repo contains a professional Astro site ready for GitHub Pages + custom domain.

## Local dev
```bash
npm i
npm run dev
```
Open http://localhost:4321

## Deploy (GitHub Pages)
1) Push this repo to GitHub on a branch named `main`.
2) In GitHub: **Settings → Pages → Build and deployment**: set **Source = GitHub Actions**.
3) The workflow `.github/workflows/deploy.yml` will build and deploy automatically on every push.
4) Custom domain is set via `public/CNAME` → **gchgroupconsulting.ca**.

## Customize
- `src/components/SiteConfig.ts` — name, email, phone, url
- `src/pages/*.astro` — page content
- `src/styles/global.css` — styling
- `public/assets/icons/logo.png` — your logo file

## Contact form
Uses Formspree (works on static hosting). Create a form at https://formspree.io and replace `YOUR_FORM_ID` in `src/pages/contact.astro`.
