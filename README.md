# Rosie's Walk Picker

A phone-friendly web app that tells you whether to walk Rosie in **Hamlin** (Hamlin Town Center, Winter Garden) or **Celebration** (downtown lakefront), based on live traffic for the drive there and back from home in Sereno, Davenport.

- **Live drive times** from TomTom: the drive there for when you leave, and the drive home for when your walk ends. Refreshed every 5 minutes, whenever you reopen the app, or when you tap **Refresh traffic**.
- **The pick** is whichever town means less total time in the car. It says "Either" when they're within 5 minutes.
- **Leave now, in 30 min, in 1 hr, or at a set time**, with a 30, 45, 60 or 90 minute walk.
- **When-to-leave chart** for the next four hours, plus one-tap Google Maps and Waze buttons.
- If TomTom can't be reached, it falls back to typical-traffic estimates and says so.
- Installs on your Home Screen like an app. No build step and no server.

## Put it online with GitHub Pages (about 5 minutes)

1. Sign in at [github.com](https://github.com).
2. Click **+** (top right) → **New repository**. Name it `rosie-walk`, set it to **Public** (free GitHub Pages needs a public repo), and click **Create repository**.
3. On the new repo's page, click **uploading an existing file**. Drag in every file from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, the three `icon-*.png` files and this `README.md`) and click **Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, then click **Save**.
5. Wait a minute or two, then refresh that settings page. Your link appears at the top: `https://nyy2smp.github.io/rosie-walk/`.

## Put it on your iPhone

1. Open the link in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open **Rosie Walk** from its new icon, then do the key setup below *inside the Home Screen app*. iPhone keeps Home Screen apps' storage separate from Safari, so a key saved in Safari won't carry over.

## Get live traffic (free TomTom key, one time)

1. Sign up free at [developer.tomtom.com](https://developer.tomtom.com/). The free plan allows 2,500 requests a day, and each check uses 4, so that's more than enough.
2. Open your **Dashboard → Keys** and copy the API key.
3. In the app, scroll to **Live traffic setup**, paste the key, and tap **Save**.

The key is saved only on your phone, not in this public repo. Want your wife's phone to have it too? Paste the same key into the app on her phone.

(Instead, you can put the key in `TOMTOM_KEY` near the top of the script in `index.html`. Because the repo is public, anyone could see it there. If you do it this way, limit the key to your GitHub Pages site in the TomTom dashboard.)

## Tweaks

- **Walk spots:** the `T` list in `index.html` has each town's name, its address for the map buttons, and its coordinates `c` as `[longitude, latitude]`.
- **Home:** `HOME` (address for the map buttons) and `HOMEC` (`[longitude, latitude]`).
- **How often it refreshes:** `REFRESH_MS` (default 5 minutes).
- **Typical-traffic fallback:** each town's `base` (light-traffic minutes there and back) and `sens` (how much rush hour hurts that route).

Drive times are planning estimates. Drive by what your map app shows.
