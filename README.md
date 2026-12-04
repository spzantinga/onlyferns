# OnlyFerns: installable web app

This folder is the whole app. Upload it to any host that serves static files over **HTTPS**, and people can install it from their phone's browser.

## What's inside

| File | What it does |
|---|---|
| `index.html` | The app: My Garden, Combo Lab and the Plant Directory |
| `manifest.webmanifest` | Name, icons and colors the phone uses when the app is installed |
| `sw.js` | Service worker: caches the app so it opens instantly and works offline |
| `icons/` | Home-screen icons for iPhone and Android, plus the browser favicon |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are |

## Put it online (free)

Pick one. Each gives you an `https://` address, which installing requires.

**GitHub Pages**
1. Create a free account at github.com and make a new public repository, for example `onlyferns`.
2. Click **Add file → Upload files**, drag in everything in this folder (including the `icons` folder), and commit.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the app is live at `https://YOUR-USERNAME.github.io/onlyferns/`.

**Netlify or Cloudflare Pages**
Create a project, choose to upload or drag in this folder, and deploy. No build step or settings are needed.

## Install it on a phone

- **iPhone (Safari):** open the address, tap **Share**, then **Add to Home Screen**. The app also shows these steps on first visit.
- **Android (Chrome):** open the address and tap **Install app** in the banner, or use the browser menu's **Install app** / **Add to Home screen**.

## Releasing an update

1. Replace `index.html` (and any other changed files) on the host.
2. In `sw.js`, change `VERSION` (for example `onlyferns-1.2.0` → `onlyferns-1.2.1`) and upload it too.
3. People who already installed the app get an **Update** button the next time they open it.

## Good to know

- Each person's garden is saved on their own device. There are no accounts or sync yet, so clearing the browser's website data erases it.
- The app works offline after the first visit. The custom fonts are saved after the first online visit; until then it uses the phone's system font.
