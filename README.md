# NCINS27 call for papers

Landing page for the special session **Nature-Inspired Computing for Intelligent Network Systems in the Era of Generative, Agentic, and Physical AI (NCINS27)** at IEEE CEC 2027, Edinburgh, 25–28 July 2027.

Live page: https://yu-wei-wen.github.io/IEEE-CEC-NCINS27/

## Files

- `index.html`: the whole page (content, styles and a small script).
- `assets/`: CEC 2027 logo (normal and reversed), Edinburgh photo, transparent favicon, and the link-preview image `og-image.jpg`.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Updating the page

- **Dates:** edit the `<li class="date" data-d="YYYY-MM-DD">` rows in the *Important dates* section. The `data-d` value drives the "Next · in N days" label. The hero countdown uses the full-paper deadline in the script (`parse('2027-02-28')`).
- **Submission link:** the buttons point to https://ieeecec.org/2027. Replace them with the submission system's URL once it is announced.
- **Link preview:** if the title or deadline changes, update the `og:` meta tags in `<head>` and regenerate `assets/og-image.jpg` (1200 × 630).

Dates follow the official IEEE CEC 2027 call for papers (November 2026). The CEC 2027 logo comes from the conference's materials. The Edinburgh photo is by Clément Proust on Pexels (https://www.pexels.com/photo/32793402/), free to use under the Pexels license.
