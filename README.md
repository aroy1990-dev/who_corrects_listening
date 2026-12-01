# Listening test

Static page, no build step. Open `index.html` through a web server (GitHub Pages, or
`python -m http.server` in this folder, then http://localhost:8000). Opening it as a local file will not
load `manifest.json`.

Answers are saved in the rater's browser. Each rater downloads a CSV (or JSON) at the end and sends it back.

## Publish on GitHub Pages

Publish only this folder, as the root of its own repository. Never push the main project repository.
Run these commands from the main project root after `python scripts/build_listening_site.py`:

```bash
rm -rf ../listening-test-pages && mkdir ../listening-test-pages
cp -r listening_site/. ../listening-test-pages/
cd ../listening-test-pages
git init -b main
git add .
git commit -m "Listening test"
gh repo create listening-test --public --source . --push   # or: git remote add origin <url> && git push -u origin main
gh api -X POST repos/{owner}/listening-test/pages -f "source[branch]=main" -f "source[path]=/"
```

The site goes live at `https://<user>.github.io/listening-test/` within a minute or two. Anyone with the
link can hear the clips. To update after a rebuild, copy the folder again, then commit and push.
