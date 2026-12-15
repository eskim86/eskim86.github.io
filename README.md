# Homepage

Personal research website, built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT License, see `LICENSE`).

| To change | Edit |
| --- | --- |
| Introduction, photo caption | `_pages/about.md` |
| Photo | `assets/img/prof_pic.jpg` |
| Papers | `_bibliography/papers.bib` |
| CV | `_data/cv.yml` |
| Email and profile links | `_data/socials.yml` |
| News | `_news/` |
| Projects | `_projects/` |
| Posts | `_posts/` (set `nav: true` in `_pages/blog.md` to show the blog in the menu) |
| Teaching | `_pages/teaching.md` |
| Korean text | next to the English in each file (`title_ko`, `text_ko`, `i18n-ko` block); CV: `_data/cv_ko.yml` |
| Marble game | `game/index.html` (link: `footer_text` in `_config.yml`) |
| Colours | `_includes/colors.liquid` |
| Font | `_includes/font.liquid` |
| Name, site address | `_config.yml` |

A push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch. Theme documentation is in `docs/`.
