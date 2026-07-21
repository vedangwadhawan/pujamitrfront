# Pujamitr — Frontend

A single-page, no-build-step site (`index.html`) that talks to your Pujamitr FastAPI
backend. Warm dusk-indigo + marigold + vermilion palette, with a flickering diya
as the recurring signature mark. Covers the full flow: browse pujas → browse
pandits → book → auth (signup/login/refresh) → my bookings → leave reviews →
apply to become a pandit → pandit dashboard → admin dashboard.

## Files

- `index.html` — the entire app (HTML + CSS + JS, no framework, no build step)
- `config.js` — one line: your backend's API URL
- `vercel.json` — static hosting config for Vercel

## 1. Point it at your backend

Open `config.js` and set:

```js
window.PUJAMITR_API_BASE = "https://YOUR-BACKEND-URL.onrender.com/api/v1";
```

Use your actual Render backend URL, keeping the `/api/v1` suffix.

(You can also change this later, per-browser, without redeploying — click the
⚙ gear icon in the site's navbar and paste a different API URL.)

## 2. Allow this site in your backend's CORS settings

On Render, open your backend service → **Environment**, and set:

```
BACKEND_CORS_ORIGINS=["https://your-frontend.vercel.app","http://localhost:3000"]
```

Restart/redeploy the backend after changing this — otherwise the browser will
block requests with a CORS error. Add your final Vercel domain once you have it
(step 3), then redeploy the backend again.

## 3. Deploy to Vercel

**Option A — Vercel dashboard (easiest)**
1. Go to https://vercel.com/new
2. "Add New… → Project", then choose **Upload** (or connect a GitHub repo containing this folder)
3. Framework preset: **Other** (it's static — no build command, no output directory needed)
4. Deploy

**Option B — Vercel CLI**
```bash
npm i -g vercel
cd pujamitr-frontend
vercel --prod
```

Either way, Vercel will give you a URL like `https://pujamitr.vercel.app`.
Copy that into your backend's `BACKEND_CORS_ORIGINS` (step 2) and redeploy the backend.

## 4. Try it

Visit your Vercel URL. Sign up a customer account, browse pujas/pandits, and
place a test booking. To see the admin dashboard, log in with the admin
account seeded by the backend (`FIRST_ADMIN_EMAIL` / `FIRST_ADMIN_PASSWORD`
from your backend's `.env` — change these from the defaults before going live).

## Notes

- No npm install, no build step — it's plain HTML/CSS/JS, so any static host
  works (Vercel, Netlify, GitHub Pages, Render Static Site, etc.).
- Auth tokens are stored in the browser's `localStorage`.
- If something looks wrong after a fresh deploy, check the browser console:
  a red toast/banner with "Could not reach the backend…" almost always means
  either `config.js` has the wrong URL, or the backend's CORS list doesn't
  include your frontend's domain yet.
