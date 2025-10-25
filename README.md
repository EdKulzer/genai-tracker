# GenAI Visual Tools Tracker

A small single-file demo app for tracking generative visual models, prompting techniques, practicing prompts, and comparing prompt quality. Built as a self-contained HTML file that uses React (via UMD), Tailwind, and an in-browser prompt analyzer and localStorage persistence.

## Files in this branch
- `index.html` — The single-file app (React via UMD + Tailwind). Open it locally to use the app.
- `README.md` — This file.
- `LICENSE` — MIT License.

## Usage

Quick way (open locally)
1. Download or clone the repository.
2. Open `index.html` in your browser (double-click the file or open the file URL). The app runs fully in the browser (no server required).

Serve with a static server (recommended for certain browsers)
- Using Python 3:
  - python -m http.server 8000
  - Open http://localhost:8000/index.html
- Using a node static server (http-server):
  - npx http-server -c-1
  - Open the printed URL in your browser.

The app stores bookmarks and saved practice sessions in browser localStorage.

## Development notes
- This is a single-file demo using React via UMD and Babel standalone in the browser. For production or larger development you should split the app into modules and use a build toolchain (Vite/Create React App/Next).
- Suggested improvements:
  - Convert to a proper React project (JSX + bundler).
  - Add unit tests.
  - Add CI (GitHub Actions) to run linting and builds.
  - Move data into JSON files or a small API backend for dynamic updates.

## License
This project is available under the MIT License. See `LICENSE` for details.

## Author
EdKulzer