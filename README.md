# Reading Studio · 双语精读书房

A static English/French reading and annotation website.

## Features
- Separate English and French article collections
- Add, edit, and delete articles
- Select original text to create vocabulary, expression, grammar, and idea highlights
- Save notes for vocabulary, grammar, sentences, translation, and personal reflections
- Browser-local autosave and JSON import/export backup

## Deploy with GitHub Pages
This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.
In GitHub, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source. The workflow will publish the site on pushes to `main`.

## Data storage
This is a static site. Notes, highlights, and articles are saved in the current browser's local storage. They do not automatically sync between devices or browsers. Use Export backup / Import backup to move data.
