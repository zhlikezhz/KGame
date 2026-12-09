# Company Website (GitHub Pages)

Minimal one-page company site: Home / Work / About / Services / Contact. English only, no build step.

## Local preview

```bash
# any static server works, e.g.
python -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `company-site`, or `yourname.github.io` for a root domain).
2. Push these files to the `main` branch:

   ```bash
   git init
   git add .
   git commit -m "Initial company website"
   git branch -M main
   git remote add origin https://github.com/<user>/<repo>.git
   git push -u origin main
   ```

3. In the repo: **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
4. Wait 1–2 minutes, then visit `https://<user>.github.io/<repo>/` (or `https://<user>.github.io/`).

## Custom domain (optional)

1. Add a `CNAME` file containing your domain, e.g. `www.example.com`.
2. At your DNS provider, point `www` as a CNAME to `<user>.github.io`.
3. In **Settings → Pages**, enter the domain and enable **Enforce HTTPS**.

## Before going live — replace placeholders

- `index.html`: company name "Northwind", taglines, project names/descriptions, stats numbers
- `index.html`: contact email `hello@example.com` (two places: link text and `mailto:`)
- `index.html`: footer social links (Twitter / LinkedIn / GitHub)
- `assets/css/style.css`: `.thumb-1/2/3` gradient placeholders — swap in real project images via `background: url(...)`
- `index.html`: `<title>` and `<meta name="description">` for SEO
