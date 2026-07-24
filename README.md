# day one Run

Static multi-page website for "day one Run" — a running-community/apparel brand. No build step: plain HTML, `css/style.css`, `js/script.js`, and the Tailwind CDN script.

## Run locally

```bash
python -m http.server 8080
```

Then open http://localhost:8080.

## Deploy

### Netlify (drag-and-drop, fastest)
1. Go to https://app.netlify.com/drop
2. Drag this entire project folder onto the page.
3. Netlify assigns a live `*.netlify.app` URL immediately. `netlify.toml` already configures the publish directory and cache headers.

### Netlify (via GitHub, for auto-deploy on every push)
1. Push this repo to GitHub (see below).
2. In Netlify: **Add new site → Import an existing project → GitHub**, pick this repo.
3. Build command: none. Publish directory: `.` (already set in `netlify.toml`).

### GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Known limitations
- Contact and checkout forms are simulated client-side (no real backend) — submissions aren't actually sent or stored anywhere. Wire up [Netlify Forms](https://docs.netlify.com/forms/setup/) for the contact form and a real payment processor (e.g. Stripe) for checkout before taking real orders.
- Tailwind is loaded via the CDN script (`cdn.tailwindcss.com`), which Tailwind itself warns against for production — fine for a demo, but for a production-grade site consider a proper Tailwind build step.
- `robots.txt` and `sitemap.xml` use a placeholder domain — replace `REPLACE-WITH-YOUR-DOMAIN` with your real domain once you have one.
