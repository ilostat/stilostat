# ILOSTAT for Stata documentation website

This directory contains the source for **https://ilostat.github.io/stilostat/**.
It is separate from the SSC-distributed Stata package. Existing repository
`docs/`, `README.md`, `ilostat.ado` and help files are deliberately untouched.

## Publish with GitHub Pages

1. On https://github.com/ilostat/stilostat/settings/pages select **Build and deployment → Source: GitHub Actions**. This needs repository administration permission.
2. Merge or push `website/` and `.github/workflows/stilostat-pages.yml` into `main`.
3. Open https://github.com/ilostat/stilostat/actions/workflows/stilostat-pages.yml to follow the build. You can use **Run workflow** to redeploy manually.
4. The site address will be https://ilostat.github.io/stilostat/ once the workflow succeeds and GitHub Pages is enabled.
5. In GitHub repository **About**, set the Website field to that URL. Optionally also add a documentation link to the root README.

The GitHub Action runs `mkdocs build --strict` before deployment; broken internal links should fail the build.

## Optional local preview in Windows / Positron

Python 3.11+ is required **only to build this documentation website**, not to use the Stata package.
From the repository root in PowerShell:

```powershell
py -3.12 -m venv website/.venv
& website/.venv/Scripts/python.exe -m pip install -r website/requirements.txt
& website/.venv/Scripts/python.exe -m mkdocs build --strict -f website/mkdocs.yml
& website/.venv/Scripts/python.exe -m mkdocs serve -f website/mkdocs.yml
```

Open http://127.0.0.1:8000/ to preview. Press Ctrl+C to stop the local server.
If `py -3.12` is unavailable, use an existing supported Python 3.11+ interpreter.

## Update content

- Markdown pages are in `website/docs/`.
- Navigation, site URL and theme configuration are in `website/mkdocs.yml`.
- Styling is in `website/docs/assets/stylesheets/extra.css`.
- Publishing workflow is `.github/workflows/stilostat-pages.yml`.
- GitHub Pages is built from `main`. No `gh-pages` branch or extra Git token is needed.
- This documentation targets the **v1.0.1 GitHub source**. SSC is a separate distribution channel, so verify its published version before asserting SSC provides v1.0.1.

Do not run `mkdocs gh-deploy`: this repository uses GitHub Actions for deployment.

## Documentation dependency lifecycle

The site initially uses Material for MkDocs 9.8.2 to match the existing
pyilostat site. Material for MkDocs announced end of maintenance in May 2027;
plan a future evaluation of Zensical or another maintained theme. This does
not affect the Stata package itself.
