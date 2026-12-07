# Farmer's Ahref learning note

A [Hugo](https://gohugo.io) site with the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme
(the same setup as lilianweng.github.io), published with GitHub Pages.

## Layout
- `content/posts/`: one Markdown file per note. The header at the top sets the title, date, tags and summary.
- `static/`: images, chart pages and other files, served as is (e.g. `static/charts/x.html` → `/charts/x.html`).
  Everything here is published, even if no post links to it.
- `hugo.toml`: site title, menu and theme settings.
- `.github/workflows/hugo.yml`: builds and publishes the site on every push to `main`.

## Write a note
```bash
hugo new content posts/my-new-note.md   # creates a draft from archetypes/default.md
```
Notes start as `draft: true` and are not published. Change it to `draft: false` when the note is ready.

## Preview
```bash
brew install hugo      # once
hugo server -D         # -D also shows drafts; open http://localhost:1313
```

## Publish
1. Create a **public** repo. Name it `<your-username>.github.io` for `https://<your-username>.github.io`,
   or any other name for `https://<your-username>.github.io/<name>/`:
   `gh repo create <your-username>.github.io --public --source . --push`
2. On GitHub: repo **Settings → Pages → Source: GitHub Actions**.
3. Every push to `main` rebuilds the site in about a minute.

Keep raw data (Wayback copies, crawl files, big CSVs) out of this folder. They stay in the parent `ahref/` folders.
