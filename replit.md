# Mauro Web & AI

This is an imported static website. Preserve its existing HTML, CSS, and JavaScript structure; no build step or package installation is required.

## Running on Replit

Use the **Start application** workflow or the Run button. It serves the project with:

```sh
python3 -m http.server 5000 --bind 0.0.0.0
```

Open the web preview to view the site. The entry point is `index.html`.

The site loads three.js from jsDelivr and fonts from Google Fonts, so those features require internet access. No secrets or database are required.

The existing deployment configuration serves this folder as a static site with public directory `.`. The Python server is only for development preview.
