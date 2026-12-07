# Farmer's Ahrefs Learning Notes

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

### SEO checklist for each note
- **Title:** says what the note is about, under ~60 characters (it becomes the `<title>` and the H1).
- **File name = URL:** short, lowercase, words joined by hyphens (`where-are-the-customers.md` → `/posts/where-are-the-customers/`). Don't rename after publishing.
- **description:** one sentence for Google's snippet, under ~155 characters. Different for every note.
- **Headings:** only `##` and `###` inside the note (the title is already the H1).
- **Images:** go in `static/images/` with a descriptive file name and alt text: `![what the image shows](/images/name.png)`.
- **Links:** link to sources you mention, and to your own earlier notes when they're related.

The theme handles the rest: canonical URL, `index, follow` robots tag, Open Graph and Twitter cards, JSON-LD structured
data, `sitemap.xml` and `robots.txt`. Git commit dates become each page's "last modified" date.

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
