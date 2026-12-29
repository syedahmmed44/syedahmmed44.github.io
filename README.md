# Syed Ahmmed — Personal Website

Personal academic website of **Syed Ahmmed**, Machine Learning Researcher.

- Live site: <https://syedahmmed44.github.io/>
- Built with [Academic Pages](https://github.com/academicpages/academicpages.github.io) (Jekyll) and hosted on GitHub Pages.

## Repository layout

| Path | Purpose |
|---|---|
| `_config.yml` | Site-wide settings: title, description, author sidebar (bio, email, GitHub, LinkedIn), theme |
| `_data/navigation.yml` | Top navigation links |
| `_pages/about.md` | Home page |
| `_pages/cv.md` | CV page (Markdown) |
| `_pages/publications.html` | Publications page, generated from `_publications/` |
| `_publications/` | One Markdown file per paper (title, venue, date, category, citation) |
| `files/syed_ahmmed_cv.pdf` | Downloadable CV |
| `images/profile.png` | Sidebar profile photo |
| `images/og-image.png` | Social-share preview image |

## Updating content

- **Add a publication:** create a Markdown file in `_publications/` following the existing ones. Use `category: manuscripts` for journal articles or `category: conferences` for conference papers.
- **Update the CV:** edit `_pages/cv.md` (Markdown page), and replace `files/syed_ahmmed_cv.pdf` with the new PDF.
- **Change the photo:** replace `images/profile.png` (square image recommended).
- **Sidebar details:** edit the `author:` block in `_config.yml`.

Pushing to `main` automatically rebuilds the site with GitHub Pages (usually within a minute or two).
