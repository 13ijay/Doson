# MONE SERMA PURAW MEROM DOSON, 2026

A traditional Santali cultural event website for ASRA Club, Kasia.

## Files
- `index.html` — website layout, CSS and JavaScript
- `event.json` — event content and prize data

## Preview locally
Because the website loads `event.json` using `fetch()`, run it through a local web server instead of opening `index.html` directly.

For example, with Python installed:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Publish with GitHub Pages
1. Create or open a GitHub repository.
2. Upload `index.html`, `event.json` and this README to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select your `main` branch and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## Updating event information
Edit `event.json` and commit the changes. The website reads the data from this file automatically.

The website uses the event details and prize information supplied for this project. Check the committee contact numbers and public-facing details before publishing.
