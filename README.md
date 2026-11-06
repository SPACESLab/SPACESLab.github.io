# SPACES Lab website

Showcase site for **SPACES Lab**: Smart, Proactive, Adaptive and Cooperative Environments and Systems.

It is a plain static site: HTML and CSS, no build step, no JavaScript, no external fonts or trackers (system fonts only, which also keeps it simple on privacy and GDPR).

## Structure

```
index.html            single-page site (all content)
assets/style.css      styles, light and dark theme, reduced-motion support
assets/favicon.svg    icon
.github/workflows/    GitHub Pages deployment
```

## Preview locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. In **Settings, Pages**, set **Source** to **GitHub Actions**.
3. Every push to `main` deploys the site (see `.github/workflows/pages.yml`).

Check the pinned action versions in the workflow against the current ones before relying on it.

## Content to complete

Search `index.html` for `TODO` and for text in square brackets:

- People, projects and publications (the section currently shows short placeholders).
- Contact details (department, university, address, email).
- Optionally add a licence for the code (`LICENSE`) and a content licence for text and images.

## Ideas for next iterations

- Italian version (`/it/`) with a language switch.
- Separate pages or data files for people, projects and publications.
- Lab logo to replace the placeholder mark.
- A repository per tool or platform the lab develops, linked from the projects section.
