# Mingliang Hao Personal Website

The personal website of Mingliang Hao (郝铭梁), built as a plain static
HTML/CSS site and hosted on GitHub Pages.

## Local preview

```sh
python3 -m http.server 4000
```

Open `http://127.0.0.1:4000`.

## Structure

- `index.html` — home page (bio and research interests)
- `about.html` — about page (education, interests, hobbies)
- `projects.html` — project list
- `magnetics-tactile.html`, `ai-finance-camp.html` — project detail pages
- `contact.html` — contact page
- `404.html` — not-found page
- `styles.css` — the single stylesheet
- `sunset-photo.jpg`, `favicon.svg` — shared image and icon

## Deployment

Push to `main`. The GitHub Actions workflow in `.github/workflows/pages.yml`
uploads the repository root to GitHub Pages as a static site.
