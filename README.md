# Yunhao Li — Academic homepage

A lightweight, responsive static site. No JavaScript, package installation, or build step is required. GitHub Pages can serve these files with its normal Jekyll build; `_config.yml` excludes the source archive and documentation.

## Files

- `index.html`: homepage, About Me, selected papers and education/experience.
- `publications.html`: all ten publications from the previous homepage.
- `assets/site.css`: shared styles and responsive layouts.
- `assets/images/research/`: paper figures in WebP and author-provided landscape JPEG teasers.
- `assets/images/logos/`: emblems extracted from the original logo strips.
- `docs/original-homepage.md`: unchanged copy of the previous homepage (excluded from Jekyll output).
- Existing portrait, PDFs and source logo strips remain in place.

## Preview

Run `python3 -m http.server 8000 --bind 127.0.0.1` in this directory, then visit http://127.0.0.1:8000. Stop with Ctrl-C.

## Updating

Edit the text and links directly in the HTML. When adding a selected paper, use an existing `<article class="paper">` as the template and update its image, alt text, dimensions and links. Update the full publication list separately. Keep both CV links pointed at the desired PDF versions.

Use relative local asset paths so the site works at either a domain root or a project subdirectory. Publish the complete folder, including `assets/`. Do not restore `index.md` at the root: it would compete with `index.html` for the homepage URL.

## Figure sources

- SCINeRF, Figure 1: https://openaccess.thecvf.com/content/CVPR2024/papers/Li_SCINeRF_Neural_Radiance_Fields_from_a_Snapshot_Compressive_Image_CVPR_2024_paper.pdf
- DerainNeRF: author-provided landscape `derainnerf_teaser.jpg`, copied to `assets/images/research/derainnerf-teaser.jpg`.
- TI-3DGS: author-provided landscape `ti3dgs_teaser.jpg`, copied to `assets/images/research/ti3dgs-teaser.jpg`.
- SCIGaussian-D: author-provided `teaser_1(2).jpg`.

The figures use original sources or author-provided teasers, not generated mockups. The older DerainNeRF and TI-3DGS WebP files are retained but no longer referenced by the homepage. The portrait retains its original 200×301 resolution. Logo sources are `combinedLogos5.png` and `combinedLogos2.png`.
