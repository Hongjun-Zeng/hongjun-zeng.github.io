# Hongjun Zeng · 曾泓竣

English home at `/`, Chinese home at `/zh/`. The research pages are `/research/` and `/zh/research/`.

| Content | File |
| --- | --- |
| Research interests in both languages | `data/research_interests.json` |
| Name, title, affiliation, contact, academic profiles, portrait alt text | `data/profile.json` |
| Publications in both languages | `data/publications.json` |
| Grants in both languages | `data/grants.json` |
| Shared CV download | `static/files/CV_Hongjun_Zeng.pdf` |
| Portrait | `static/images/portrait.webp` |

Keep `display_order` numeric and unique. Set the year heading with `display_year`. Set `featured.order`, bilingual headings and author roles on featured records. Add bilingual summaries when available. Replace the CV with the final PDF. The editable TeX source stays in the local materials folder.

Use Hugo 0.170.1. Run `hugo server` for preview or `hugo --minify` for a production build. A push to the branch named in `.github/workflows/hugo.yml` builds and deploys the site to GitHub Pages. The workflow also supports manual runs.

Adapted from [Pascal Michaillat’s Hugo academic website template](https://github.com/pmichaillat/hugo-website/tree/510b1a418b0a76c043cf1d6bebe1873cedd2ea1a), including its PaperMod styling and Pages workflow. Template license in `LICENSE.md`, PaperMod license in `licenses/PaperMod.txt`.
