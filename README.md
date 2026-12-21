# fTracker website

Static site for the fTracker iOS app, published with GitHub Pages from `main` (root):

- `index.html` — Showcase homepage: features (through v1.5), screenshots, App Store link. The site root is also the **Support URL** in App Store Connect — the footer links to the support page and shows the contact email.
- `support.html` — Support page & FAQ (the original homepage content, moved Dec 8, 2026).
- `privacy.html` — Privacy Policy (the **Privacy Policy URL** for App Store Connect).
- `facts.json` — The app's hosted Did You Know facts. The app fetches this file at most daily; do not move or rename it.
- `assets/` — Web-sized app screenshots used by the homepage. They are stored as `.jpg.b64` text files and decoded by a small script in `index.html` at load time, because the GitHub connection used to publish this site can only push text files. To tidy up: upload the real `.jpg` files here via the GitHub web UI, point the `<img>` tags back at them, delete the script and the `.b64` files.

Live at https://pl0711.github.io/ftracker-site/

## Notes

- Text is taken from the App Store listing kit (Nov 12) with the placeholders filled in: date = November 13, 2026, contact = p1orellana@outlook.com.
- v1.5 shipped Dec 20, 2026: the Title Fight section is back on the homepage (tab, progression chart, teammate head-to-heads), along with the starting-grids and Add-to-Calendar bullets, and the screenshots were refreshed from the 1.5 set. (The copy was written Dec 8, 2026 and trimmed to the live 1.4 feature set at Pablo's direction until the release.)
