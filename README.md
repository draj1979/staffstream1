# StaffStream website

Static site (no build step): `index.html`, `styles.css`, `assets/`.

- Preview: `python3 -m http.server 8080` in this folder, then open http://localhost:8080
- Share card: `assets/og-image.png` (1200x630), generated from `assets/og.html`. To rebuild after editing it:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --virtual-time-budget=8000 --window-size=1200,630 --screenshot=assets/og-image.png file://$PWD/assets/og.html`
- Public URL: `https://staffstream.kartavyatech.com` is used in the canonical, Open Graph and Twitter tags and the JSON-LD. Change it everywhere if the real domain differs
  (`grep -rn staffstream.kartavyatech.com index.html`). Share cards need absolute URLs, so they won't preview until the site is live there.
- "Sign in" links to the app at https://bizos.kartavyatech.com/login.html.
