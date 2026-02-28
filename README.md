# AWP Financials — Stock Basics (8th Grade)

This folder contains:
- `lessons/` — 6 kid-friendly lesson pages (Markdown)
- `videos/` — 3 ready-to-record video scripts (Markdown)
- `site/` — landing page (static HTML/CSS)
- `netlify.toml` — Netlify publish config

## Branding
Every lesson and video script includes AWP Financials branding at the start and end.

## How to view locally
Open `site/index.html` in a browser (double click).

## Publish on Netlify (two easy options)

### Option A — Drag & drop (fastest)
1. Go to Netlify and log in.
2. Click **Add new site → Deploy manually**.
3. Drag and drop the **`site/` folder**.

### Option B — From Git (recommended)
1. Create a new GitHub repo and upload this project folder.
2. In Netlify: **Add new site → Import an existing project**.
3. Select the repo.
4. Netlify settings:
   - Build command: *(leave blank)*
   - Publish directory: `site`
   - Netlify will also read `netlify.toml`.

## Customize
- Update contact info in `site/index.html` if needed.
- Edit lesson text in `lessons/*.md`.
- Edit scripts in `videos/*.md`.

---
AWP Financials • 4893 Ezra Ct, Mason, Ohio 45040 • mona.singh@awpenterprises.us • 513 496 4000
