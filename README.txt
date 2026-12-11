# Sehrish's Portfolio Website

A responsive personal portfolio made with HTML, CSS and JavaScript.

## Files
- `index.html` — page content and project cards
- `style.css` — design and responsive layout
- `script.js` — mobile menu and scroll reveal effects

## Open the portfolio
1. Extract the ZIP file.
2. Open the `portfolio_website` folder.
3. Double-click `index.html` to view it in your browser.
4. For editing, open the folder in VS Code.

## Personalize it before publishing
Search in `index.html` and replace:
- `Sehrish` if you want a different display name.
- `your-email@example.com` with your email address.
- The GitHub and LinkedIn profile URLs with your own profile links.
- The Give-AID `href="#"` links with your real deployed website and GitHub repository URLs.

## Add a real website screenshot to a project
1. Save a screenshot of your website inside the `assets` folder, for example `give-aid.png`.
2. In `index.html`, replace the decorative preview `<div class="project-preview ngo-preview"> ... </div>` with:
   `<div class="project-preview"><img src="assets/give-aid.png" alt="Give-AID website screenshot" style="width:100%;height:100%;object-fit:cover;border-radius:8px"></div>`
3. Add the actual links in the project card:
   - Live preview: `href="https://your-live-site-url"`
   - GitHub: `href="https://github.com/your-username/your-repository"`

## Publish free with GitHub Pages
1. Create a GitHub repository named `your-username.github.io` (or any repository name).
2. Upload `index.html`, `style.css`, `script.js`, and the `assets` folder.
3. Open repository Settings → Pages.
4. Under Build and deployment, select Deploy from a branch, choose `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Your portfolio URL will appear in the Pages section.

Note: Give-AID is shown as a project preview concept. The Live preview and GitHub links are placeholders until you add your real URLs.
