# Spare cycles, open problems (static site)

Editorial static site for Coleman Maher's ongoing Lean 4 formal-verification experiment (`coleman415`).

## Daily updates (no HTML edits required)

1. Edit `data/progress.json` (update `meta.updated`, `summary`, `projects`, `contributions`, or prepend a new entry to `updates`) and commit.
2. Deploy to GitHub Pages (when Coleman approves): copy `docs/spare-cycles-site/` to the root (or `docs/`) of the target public repository and enable GitHub Pages on that branch/folder.

`index.html` loads `./data/progress.json` at runtime and embeds the latest JSON snapshot as an inline fallback so local `file://` views work with zero server.
