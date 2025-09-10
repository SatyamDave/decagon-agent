# Decagon Telemedicine Agent — Live Demo (One-file)

This is a **single-file** live demo you can deploy anywhere.

## Files
- `index.html` — one file containing UI + logic. Uses Tailwind CDN and React UMD.

## Run locally
- Double-click `index.html` to open in your browser.

## Deploy
### Vercel
1) Create a new project → **Other** → drag & drop this folder.
2) Set **Framework Preset** to **Other** and deploy.

### Netlify
1) Drag-and-drop the folder into **Sites**.
2) No build step needed (static).

### GitHub Pages
1) Create a repo and upload `index.html`.
2) Settings → Pages → Deploy from branch → `main` → root.
3) Wait for the URL.

## Notes
- All data is mocked; no PHI; safe for public demo.
- Emergency phrases trigger safe completion and human-handoff prompt.
- The logic simulates AOP steps: triage → insurance → scheduling with status events.