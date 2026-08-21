# Hot Crumb Bakehouse — static site

Single self-contained file. No build step, no dependencies.

## Hosting on GitHub Pages

1. Create a new repository (e.g. `hot-crumb`).
2. Upload `index.html` and `.nojekyll` to the repository root.
3. Settings → Pages → Source: **Deploy from a branch**, Branch: `main`, Folder: `/ (root)`.
4. Site goes live at `https://<username>.github.io/<repo>/` in a minute or two.

## Notes

- Fonts (Anton, Archivo, DM Mono) load from Google Fonts; photos load from Unsplash. Both need an internet connection.
- Navigation is in-page anchors (`#bake`, `#creed`, `#visit`) with smooth scrolling — same behaviour as the preview.
- Layout is full-bleed edge to edge, no max-width container on sections.
- To swap photography, replace the Unsplash URLs in the source design and re-export.
