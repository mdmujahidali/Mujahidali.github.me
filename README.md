# Mohammad Mujahid Ali — Portfolio (Single HTML File)

This is a **single self-contained HTML file** — no build step, no npm, no framework. Open it directly in a browser or drop it on any static host.

## What's inside
- All CSS is inlined in a `<style>` block in the `<head>`.
- All JavaScript (Three.js scene, scroll reveals, theme toggle, typewriter, skill tabs, contact form) is inlined in a `<script>` block before `</body>`.
- Three.js itself loads from a CDN (`cdnjs.cloudflare.com`) — this requires an internet connection when the page is viewed. No other dependencies.

## How to use it
1. **View locally**: just double-click `index.html`, or open it in any browser.
2. **Replace the resume**: swap `Mohammad_Mujahid_Ali_Resume.pdf` with an updated file, keeping the same filename — it's linked by relative path in the Hero and Contact sections.
3. **Edit content**: all text lives directly in the HTML body — search for the section you want (`<section id="about">`, `<section id="skills">`, etc.) and edit the text in place. Skills data and role rotation text live in the `<script>` block under `skillCategories` and `roles` if you'd rather edit structured data instead of HTML.

## Deploying to GitHub Pages
1. Create a new repo and push these two files (`index.html` + the resume PDF) to it.
2. Go to **Settings → Pages**.
3. Under "Build and deployment," set **Source** to "Deploy from a branch," branch = `main`, folder = `/ (root)`.
4. Save — your site goes live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

No `base` path config, no build command, no `gh-pages` package needed — because there's no build step at all.

## Deploying anywhere else
Any static host works the same way: Netlify (drag-and-drop the folder), Vercel, Cloudflare Pages, or even a basic shared-hosting FTP upload. Just make sure both files stay in the same folder.

## Notes
- **Internet required for the 3D scene**: the Three.js library loads from a CDN. If you ever need a fully offline version, download `three.min.js` and reference it locally instead of the CDN `<script src="https://cdnjs...">` tag.
- **Reduced motion**: the 3D background and most animations automatically turn off for visitors with "reduce motion" enabled in their OS settings.
- **Contact form**: opens the visitor's email client with a prefilled message — there's no backend, so no server or database needed.
