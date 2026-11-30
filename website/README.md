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
arrays near the bottom of the file. Everything marked as sample content should be
replaced with your own.

## Contact form

The form uses Netlify Forms, so it works automatically once deployed on Netlify.
Submissions appear in the Netlify dashboard under **Forms**.
