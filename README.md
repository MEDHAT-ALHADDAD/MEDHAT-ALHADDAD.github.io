# medhat-alhaddad.github.io

Personal site, live at https://medhat-alhaddad.github.io/

Plain HTML and CSS in `site/`, with no build step. To preview it, run
`python3 -m http.server -d site 8000` and open http://localhost:8000.

GitHub Pages serves the `gh-pages` branch, which holds a copy of `site/`. To publish:

    git worktree add ../live gh-pages
    rsync -a --delete --exclude .git site/ ../live/
    git -C ../live add -A && git -C ../live commit -m "Publish site" && git -C ../live push
