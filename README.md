# LIPL Dealer CRM — Demo, Pitch & PRD

A self-contained static site bundling three deliverables for the LIPL Karnataka dealer CRM proposal:

- **`demo/`** — interactive prototype of the sales + after-sales lifecycle (mobile rep, service engineer, back office, dashboard, Google Sheet view, Tally view). Pure HTML/CSS/JS, no server.
- **`pitch/`** — dealer principal approval pitch (opportunity sizing, mockups, POC plan, MVP plan, investment, the ask).
- **`prd/`** — full technical PRD for the implementation vendor (analysis, workflows, modules, data model, architecture, roadmap, costs).

Each is a single self-contained HTML file. No build step, no dependencies, no backend.

## Quick start

### Run locally

Any static file server works. The simplest options:

```bash
# Python (already installed on macOS/Linux)
python3 -m http.server 8080

# Node
npx serve .

# PHP
php -S localhost:8080
```

Then open `http://localhost:8080/` — the landing page links to the three sub-sites.

Or just **double-click `index.html`** in Finder/Explorer. Most browsers will open it directly; the demo runs entirely client-side.

### File tree

```
lipl-dealer-crm/
├── index.html          ← landing page with cards linking to all three
├── demo/index.html     ← the working interactive demo
├── pitch/index.html    ← the dealer pitch
├── prd/index.html      ← the technical PRD
├── README.md           ← this file
├── package.json        ← optional `npm start` for local dev
├── netlify.toml        ← one-click Netlify config
├── vercel.json         ← one-click Vercel config
└── .gitignore
```

## Push to git

```bash
cd lipl-dealer-crm
git init -b main
git add .
git commit -m "LIPL dealer CRM — demo, pitch, PRD"

# Add your remote — example for GitHub:
git remote add origin git@github.com:<your-org>/lipl-dealer-crm.git
git push -u origin main
```

## Deploy

### GitHub Pages (free, simplest)

1. Push the repo to GitHub.
2. Repo → **Settings → Pages**.
3. **Source** = `Deploy from a branch` → **Branch** = `main` → **Folder** = `/ (root)` → **Save**.
4. Wait ~30 seconds. Site goes live at `https://<your-org>.github.io/lipl-dealer-crm/`.

### Netlify (drag-and-drop OR git-connected)

**Drag-and-drop:** drag the `lipl-dealer-crm` folder onto [app.netlify.com/drop](https://app.netlify.com/drop). Done.

**Git-connected:** New site from Git → pick repo → leave build command empty, publish directory = `.`. The `netlify.toml` in this folder handles the rest.

### Vercel

```bash
npm i -g vercel
cd lipl-dealer-crm
vercel
```

Or use the dashboard: Import Project → pick the repo → leave defaults. `vercel.json` handles the rest.

### Cloudflare Pages

Connect the repo, leave build command empty, output directory = `/`.

### AWS S3 / Cloudfront

```bash
aws s3 sync . s3://your-bucket/ --acl public-read --exclude "README.md" --exclude ".git/*"
```

Set the bucket's static website hosting to serve `index.html`.

### Any static host

Upload the entire folder. There is no build step. Make sure the host serves `index.html` from each directory.

## Demo notes

The demo persists state in `localStorage` — refresh the page and your in-flight leads, service requests and Tally entries stay. The **↻ Reset demo** button in the top right wipes it back to the seed scenario.

All customer names, model codes, territory codes, and numerical findings in this bundle are fictional and illustrative only (BlueRock, Cedar, Alpha, Quartz, Metro Excavation, Pioneer). The data shapes and territory codes are modelled on the real source file but no real customers are referenced.

### Demo walk-through script (for the dealer principal)

1. Open **📱 Rep**. Tap **+ New**, fill the form, hit Submit.
2. Switch to **🖥️ Back Office** → Approval Queue. Approve the new lead.
3. Watch the toast cascade (Submitted → Approved → Synced to Sheet).
4. Switch to **🗂️ Sheet**. See the lead written into the master Google Sheet.
5. At the bottom of the Sheet view, fill an OEM field (e.g. Order No) and **Update sheet**. Watch the CRM pull it back.
6. Switch to **🖥️ Back Office** → **Service Desk**. Open the new request from BlueRock Construction. Assess, tick spares in stock, decide.
7. Schedule it. Switch to **🚐 Service Eng** → open the job → Start → capture signature → Mark Complete.
8. Switch to **📒 Tally** → see the auto-generated sales voucher and stock journal.
9. Switch to **📊 Principal** → see all 8 KPIs updated live.

## Contact

[Brightmindworks](mailto:contact@brightmindworks.com)
