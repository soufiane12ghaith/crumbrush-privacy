# CrumbRush Official Developer & Compliance Site

Complete static website for **CrumbRush** (`com.sb.crumbrush`) by **CrumbRushStudio** — ready to upload to GitHub and deploy directly on **Vercel**.

## Included Files
- `index.html` — Official CrumbRush landing page (use this URL as **Developer Website** in Google Play Console).
- `privacy-policy.html` — Official Privacy Policy (`/privacy-policy` and `/privacy-policy.html`).
- `terms.html` — Terms of Service (`/terms`).
- `support.html` — Support, FAQ, and Data Deletion guide (`/support` & `/data-deletion`).
- `app-ads.txt` — Valid IAB `app-ads.txt` file ready for **AdMob** & **Unity Ads** (edit directly on GitHub later to paste your real publisher IDs).
- `robots.txt` — Explicitly allows Googlebot & `Google-adstxt` crawlers.
- `404.html` — Custom branded 404 page.
- `styles.css` — Shared responsive stylesheet.
- `vercel.json` — Clean URLs, rewrites, and exact `text/plain` headers for `app-ads.txt` and `robots.txt`.
- `assets/` — Optimized web icon, favicon, feature banner, and 3 game screenshots.

## Deploy to GitHub + Vercel (Once)
1. Create a public GitHub repo (e.g. `crumbrush-site`).
2. Upload **all files and the `assets` folder** from this directory to the root of the repo.
   *(Tip: drag & drop them on github.com — make sure `index.html` is directly in the repo root, not inside a nested folder!)*
3. Open https://vercel.com/new → Import `crumbrush-site` → Click **Deploy** (Framework Preset: **Other**).
4. Use these exact URLs in **Google Play Console**:
   - **Developer Website:** `https://<your-project>.vercel.app`
   - **Privacy Policy URL:** `https://<your-project>.vercel.app/privacy-policy`
   - **AdMob / Unity Ads `app-ads.txt`:** `https://<your-project>.vercel.app/app-ads.txt`

## Later: When You Add AdMob or Unity Ads
You do **not** need to upload new files! Just click `app-ads.txt` directly on GitHub → click the **Edit (pencil)** icon → paste your real authorized seller lines from AdMob / Unity Ads → Commit. Vercel will auto-redeploy in seconds!
