# ericx5.github.io — portfolio

Landing page that links to two self-contained interactive demos. Each demo lives
in its **own** Git repository and is wired in here as a **git submodule**, so the
site is deployed as one GitHub Pages site while each project is versioned
independently.

## Structure

```
ericx5.github.io/                     ← this repo (main page)
├── index.html                        landing page with two menu cards
├── style.css
├── .nojekyll                         serve files as-is (no Jekyll)
├── .github/workflows/deploy.yml      Pages build WITH submodules
├── GA_Conversion2/                   → submodule: github.com/ericx5/GA_Conversion
└── InteractiveArrangement/           → submodule: github.com/ericx5/InteractivePipingArrangement
```

Backend (separate, not a submodule): **github.com/ericx5/sam3fordrawing** —
a Flask + SAM3 service the demos call for PDF/section extraction.

## Wiring the submodules (run once, after the two project repos are pushed)

```bash
cd ericx5.github.io
git init -b main
git submodule add https://github.com/ericx5/GA_Conversion.git GA_Conversion2
git submodule add https://github.com/ericx5/InteractivePipingArrangement.git InteractiveArrangement
git add .
git commit -m "Portfolio landing page with GA + Interactive Arrangement submodules"
git remote add origin https://github.com/ericx5/ericx5.github.io.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
The site publishes at https://ericx5.github.io/ .

### Updating a demo later

```bash
cd GA_Conversion2          # or InteractiveArrangement
git pull origin main       # get latest project work
cd ..
git add GA_Conversion2     # record the new submodule commit
git commit -m "Bump GA_Conversion2"
git push                   # triggers a Pages redeploy
```

## Backend (Cloudflare Tunnel)

The demos talk to the SAM3 Flask backend. In production the frontend needs an
**HTTPS** backend URL (GitHub Pages is HTTPS and cannot call `http://127.0.0.1`).

1. Run the backend locally: `python sam3/flask_backend.py` (serves `127.0.0.1:5000`).
2. Expose it over HTTPS with a Cloudflare Tunnel:
   ```bash
   cloudflared tunnel --url http://127.0.0.1:5000
   ```
   This prints a public `https://<random>.trycloudflare.com` URL.
3. On the live demo, append the URL once — it is saved to `localStorage`:
   ```
   https://ericx5.github.io/GA_Conversion2/?backend=https://<random>.trycloudflare.com
   ```
   The frontend also accepts `window.BACKEND_URL` (set in an optional `config.js`)
   and falls back to `http://127.0.0.1:5000` for local development.

Quick tunnels rotate their URL on each run. For a stable URL, create a *named*
tunnel bound to a domain you manage in Cloudflare.
