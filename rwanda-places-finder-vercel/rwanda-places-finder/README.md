# Hagati RW — Rwanda Places Finder (static, single-file)

A self-contained `index.html` — markets, ceremony/wedding venues, meeting
spaces, hotels, lodges, and entertainment & nightlife across Rwanda, with
an interactive stylized map, search/filters, an "Add your place" flow,
and a swipeable Reels-style feed. No build step, no npm install — React,
ReactDOM, and Babel are loaded from a public CDN inside the HTML file
itself.

## Host it free on Vercel

### Option A — Drag and drop (fastest, no account setup beyond signing in)
1. Go to https://vercel.com and sign in (GitHub, GitLab, or email).
2. Click **"Add New..." → "Project"**.
3. Choose **"Deploy a folder"** / drag-and-drop area, and drop this whole
   `rwanda-places-finder` folder onto it (the one containing `index.html`).
4. Vercel detects it as a static site automatically — no framework, no
   build command needed. Click **Deploy**.
5. You'll get a live URL like `https://rwanda-places-finder.vercel.app`
   within seconds.

### Option B — Vercel CLI
If you have Node.js installed:
```
npm install -g vercel
cd rwanda-places-finder
vercel
```
Follow the prompts (link or create a project, accept defaults). It will
print your live URL when done. Run `vercel --prod` to push to your
production URL.

### Option C — Connect a GitHub repo
1. Push this folder to a new GitHub repository.
2. On vercel.com, click **"Add New..." → "Project"** → **"Import Git
   Repository"** and select your repo.
3. Leave all build settings empty/default (it's a static HTML file —
   no framework preset needed).
4. Click **Deploy**. Every future push to the repo will auto-redeploy.

## Notes
- The map is a custom stylized SVG of Rwanda, not live Google Maps tiles.
  The "Get directions" button in each place's detail panel links out to
  real Google Maps using that place's coordinates.
- All "Add your place" submissions are in-memory only for the current
  browser tab/session — refreshing resets to the original seed data.
  Persisting submissions would need a small backend or database, which
  is a natural next step once this is live.
- Icons are small hand-drawn SVGs (no icon library dependency), so the
  whole app has zero npm packages to install — just open or host the
  HTML file as-is.
