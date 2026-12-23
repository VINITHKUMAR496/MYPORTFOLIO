# Vinith Kumar M — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS and vanilla JavaScript.

## Project files

All project files are in this folder's root. There are no `images`, `assets`, `css`, or `js` subfolders.

- `index.html` — portfolio content and page structure
- `style.css` — responsive styling
- `main.js` — mobile navigation and footer year
- `profile-photo.jpg` — supplied portrait photo
- `resume.pdf` — PDF converted from the supplied resume document

## Run locally

1. Extract the ZIP file.
2. Open `index.html` in a modern browser.

For a local development server, open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Resume

Both resume buttons link to `./resume.pdf` and use the browser download attribute. Keep `resume.pdf` in the same folder as `index.html`.

## Deployment

For Vercel, import this folder as a static project and leave the framework preset as **Other**. The project root is the folder containing `index.html`. No build command or output directory is required.
