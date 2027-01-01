# KartikUppalapati.github.io

Personal site: a static GitHub Pages site in plain HTML and CSS, with no build step or tests.

## Run
`python3 -m http.server` from the repo root, then open http://localhost:8000.

## Layout
- `index.html`: the home page, a Finder-style window, with its script inline. The address picks the open folder or file (`/#projects`, `/#coup`). To add a file, put a link in its folder's nav and an article with the matching id in `main`
- `styles.css`: the site's only stylesheet
- Blog posts are articles with `class="post"` in `index.html`, linked from the top of the Blog folder's nav
- `blog/ai-coding.html`: only redirects the post's old address
- `images/`, `Kartik_U_Resume.pdf`: assets the site uses

## Gotchas
- The phone layout starts at 760px, set in both `styles.css` and the script in `index.html`. From 761px to 960px an open folder replaces the first column, with a Back link in the title bar.
- `index.css`, `js/` and `plugins/` are left over from an old dashboard template. The site doesn't use them.
- Easter eggs in `index.html`: the three window dots work, typing `duke` with Coup open deals a card, and the console says hello.
- GoatCounter (site code `kartsballer25`) counts visits. The line at the bottom of the window shows its total plus 773, or "773+ visitors" if GoatCounter can't be reached, which is common with ad blockers.
- The coin flip fetches quotes from dummyjson.com and falls back to the built-in list.

## Git
Don't create branches, and don't commit or push until I say to commit. When I say "commit", I always mean commit and push: push to the branch's remote right after committing, without asking, even if older unpushed commits go with it. Commit as me, with the name and email of my earlier commits (check `git log`), never as Claude, and leave out any Claude co-author, footer or session link lines.
