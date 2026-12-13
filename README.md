# SYS · Seasonal Yoga Sequencer: phone app

This folder is the whole app. It runs in any phone or computer browser, can be
added to the home screen like a normal app, and works offline after the first visit.

## Put it online (about 2 minutes, free)

**Easiest: Netlify Drop**
1. Go to https://app.netlify.com/drop and sign up (free).
2. Drag the `app` folder (or unzip `sys-seasonal-yoga-sequencer-app.zip` and drag that folder) onto the page.
3. You get a web address like `https://something.netlify.app`. Rename it under Site settings, e.g. `sys-yoga.netlify.app`.

**Also free:** GitHub Pages or Cloudflare Pages. Upload these same files.

The app must be served over **https** for install and offline mode to work. All three hosts above do that automatically.

## Install it on a phone
- **iPhone (Safari):** open the address, tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the address, tap **Install app** in the page or in the browser menu.

## Updating it
1. Change `index.html` in the folder above (SYS), then run `python3 build_app.py` to rebuild `app/index.html`.
2. In `app/sw.js`, change `yps-v1` to `yps-v2` (and so on) so installed phones pick up the update.
3. Drag the folder onto Netlify again (Deploys tab, then drag and drop).

## Good to know
- Photos added with **Add photo** are saved on that phone only. Nobody else sees them, and clearing the browser's data removes them.
- Settings (style, focus areas, filters) are remembered on each device.
- No accounts, no tracking, no server: everything runs on the phone.
