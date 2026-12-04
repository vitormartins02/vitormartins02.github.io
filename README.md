# Personal homepage

A static site for GitHub Pages. Design adapted (with permission) from Xueyan Zou's homepage.

## Edit your content
All text lives in `content/` as Markdown. You don't need to edit HTML.

| Section | File |
|---|---|
| Intro / bio | `content/intro.md` |
| News | `content/news.md` |
| Professional timeline & goals | `content/timeline.md` (`WHEN \| done/now/goal \| TITLE \| DESCRIPTION`) |
| Research highlight cards | `content/research.md` + images/videos in `src/research/1.png`, `2.mp4`, ... |
| Publications | `content/publications-selected.md`, `publications.md`, `publications-preprints.md` |
| Teaching UCs | `content/teaching.md` (a Markdown table) |
| Awards & grants | `content/grants.md` |
| Sidebar boxes | `content/highlights/highlights.md` (blocks separated by `---`), order in `posts.json` |
| "Last edited" date | `scripts/last-updated.json` |

Files you add:
- `src/photo.jpg`: your profile photo (square works best)
- `src/cv.pdf`: your CV (linked from the "CV" tab and the "Download CV" button)
- `src/logo.png`: optional browser-tab icon

Your name, position, university and social links are in the sidebar of `index.html` (search for "Your Name").

## Preview locally
The page loads its Markdown with `fetch`, so opening `index.html` by double-click won't work. Run a small server instead:

```
python -m http.server 8000
```
Then open http://localhost:8000

## Publish
1. Rename this folder to `<your-github-username>.github.io`.
2. Create a public GitHub repository with exactly that name.
3. Push this folder to it. The site goes live at `https://<your-github-username>.github.io`.
