website
=======

Source for leksah.org / leksah.github.io.

The site is published by .github/workflows/pages.yml with GitHub Pages'
own actions (Settings → Pages → Source: GitHub Actions), not from this
branch.  The homepage (index.html, media/) and the in-browser demo (/try/)
are built from the main leksah repo (docs/website/, by its "devx JS demo"
workflow) — edit them there.  The workflow follows leksah master nightly,
runs on every push here, and can be run by hand for another leksah ref.

What this repository contributes are the files maintained here: the
metadata-0.16/ and metadata-0.17/ directories (prebuilt package metadata
fetched by leksah-server — keep them), favicon.ico and robots.txt.  The
copies of the homepage and demo still committed here are older mirrors;
where the build has a file, the built one is published.
