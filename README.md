# Level Up · Employee Gym Pass

Mobile web app for employees: sign in, choose a membership plan, discover and search gyms, view gym details and reviews, check in with QR, book trainers and events, shop wellness products, and manage your profile, saved lists and visit history.

Designed by Anna Gurung. Content is demonstration data.

## Technology
A static, self-contained HTML web app: an interactive prototype player in plain JavaScript, with every screen, image and icon embedded in `index.html`.
No framework, no build step, no backend, no environment variables. External resources: Google Fonts (Poppins, Inter, Roboto, Caveat Brush).

It is a mobile web app, not a native iOS or Android app, so it is hosted like any static website. On a phone it fills the screen; on a desktop it shows inside a phone frame.

## Run locally
Open `index.html` in a browser, or:

    python3 -m http.server 8000

## Deploy on Vercel
- Framework Preset: **Other**
- Build Command: none (leave empty)
- Output Directory: none (leave empty, files are served from the root)
- Environment variables: none

## Notes
- Tap anywhere on a screen to highlight its hotspots. "Restart" (desktop) returns to the start screen.
- The only change made for deployment: the file was renamed to `index.html`, and favicon links were added to the page head.
- This app and the Company HR Dashboard are separate prototypes. They don't share a backend or live data.
