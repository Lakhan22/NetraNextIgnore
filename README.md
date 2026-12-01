# NetraNext — Landing Page

Marketing site for **NetraNext**, a smart attendance & travel tracking platform for field teams, synced with ERPNext HRMS.

Single static page — plain HTML/CSS/JS, no build step.

## Deploy

Any static host works (GitHub Pages, Vercel, Netlify, Cloudflare Pages):

- **GitHub Pages**: repo Settings → Pages → deploy from branch `main`, root `/`.
- **Vercel / Netlify / Cloudflare Pages**: import the repo, framework preset "Other/Static", output dir `/`.

## Demo form

The demo request form is client-side only. Point its `action` at your Frappe web form / API endpoint and remove the `preventDefault` in `#demoForm` (see the TODO comment in `index.html`).
