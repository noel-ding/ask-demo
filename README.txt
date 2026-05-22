Ask — demo site
================

This folder contains 8 self-contained HTML pages with shared navigation.
Each file inlines all its CSS/JSX/fonts, so they work offline by double-click.

Pages
-----
index.html         Landing page (entry)
prototype.html     End-to-end interactive prototype
onboarding.html    First-run flow
app.html           App UI v2 (canvas of screens)
tab.html           Public Ask tab (receipt-style)
notifications.html Notification arrivals
settings.html      Settings & controls
share.html         Share & handoff variants

Navigation
----------
A small "ask · demo" pill sits in the bottom-right corner of every page.
Click it to jump between pages.

Deploy to Netlify Drop (recommended)
------------------------------------
1. Go to https://app.netlify.com/drop
2. Drag THIS FOLDER (not a zip) onto the page
3. You'll get a live URL within seconds
4. Optional: claim the site to keep it permanent / set a custom subdomain

Deploy to GitHub Pages
----------------------
1. Create a new repo and push these files to the root
2. Settings → Pages → Source = "Deploy from branch", branch = main, folder = / (root)
3. Wait ~30s, your site is live at https://<user>.github.io/<repo>/

Notes
-----
- First paint is ~1-2 seconds because Babel transpiles JSX in the browser.
  This is fine for a demo; for production you'd pre-compile.
- No backend, no analytics, no tracking. Pure static HTML.
