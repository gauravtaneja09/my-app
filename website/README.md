# Personal website

A single-page personal brand site: plain HTML, CSS and JavaScript with no build step.

- `index.html` – the whole site (content, styles, script)
- `../netlify.toml` – tells Netlify to publish this folder

## Preview locally

Open `index.html` in a browser, or run:

```bash
python3 -m http.server --directory website 8000
```

## Editing content

All text lives in `index.html`. Projects and blog posts are the `projects` and `posts`
arrays near the bottom of the file. Content should be
kept up to date with your own details.

## Contact form

The form uses Netlify Forms, so it works automatically once deployed on Netlify.
Submissions appear in the Netlify dashboard under **Forms**.

## Deploying

Netlify deploys automatically on every push to the site's branch. After enabling
form detection in Netlify, a fresh deploy is needed for the `enquiry` form to be detected.
