# Tea Point Manor Park website

A single-page site: `index.html` plus the `img/` folder. There's no build step and no framework.

## Preview it
Run a tiny local server from this folder, then open http://localhost:8000:

    python3 -m http.server 8000

(Double-clicking `index.html` mostly works, but some browsers block the loader's logo mask on `file://`, so a local server is the reliable way to preview.)

## Put it online
Any static host works. Upload this whole folder, keeping `index.html` and `img/` side by side.
- Netlify Drop: drag the folder onto app.netlify.com/drop
- Vercel, Cloudflare Pages or GitHub Pages: deploy the folder as a static site
- Regular web hosting: upload via FTP/cPanel into `public_html`

## Loaded from the web
- Fonts: Inter Tight and Fraunces from Google Fonts
- Smooth scrolling: Lenis 1.1.13 from cdn.jsdelivr.net (the site still works without it)

## Before launch
- Chicken karaage shows "Ask in store": add its price in the `MENU` list in `index.html`
- Some images look AI-generated (burger, cans cut-out, skewers, shopfront): swap in real photos when you have them
- Get the owner's OK for any photos taken from Google or Instagram
- Prices come from the in-store menu: update the `MENU` list whenever they change
