# Routeburn personal site

A static, single-page site for GitHub Pages, based on the content of [routeburn.be](https://routeburn.be).

## Files

- `index.html`: the page
- `assets/style.css`: all styling
- `assets/topo.svg`: the contour map behind the hero
- `assets/favicon.svg`: site icon
- `404.html`: page GitHub Pages shows for unknown URLs
- `.nojekyll`: tells GitHub Pages to serve the files as they are

No build step, no dependencies. The only external request is the Schibsted Grotesk font from Google Fonts.

## Publish on GitHub Pages

1. Create a repository named `<your-username>.github.io`.
2. Copy all files from this folder (including `.nojekyll`) into the root of that repository and push to `main`.
3. In the repository, open **Settings > Pages** and set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. The site goes live at `https://<your-username>.github.io` within a minute or two.

To use it as a project site instead (`https://<your-username>.github.io/<repo>/`), the same steps work, except the 404 page's links point at the domain root; change `href="/"` and the favicon path in `404.html` to `/<repo>/`.

## Editing content

All text lives in `index.html`. Blog posts link to routeburn.be; swap in direct post URLs if you have them.
