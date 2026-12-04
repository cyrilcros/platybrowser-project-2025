# Wiki source

Skeleton documentation for PlatyBrowser: how to install the viewer, access the
project, use it, and what the data is.

## Drafting

- **`DRAFT.md`** — write here freely, in any order, unpolished. It is a
  scratchpad: it is never published, and I fold its content into the pages.
- **Any page** — edit `Home.md`, `Install.md`, … directly. `<!-- TODO(cyril): -->`
  markers show where a fact, a screenshot, or a decision is still missing.

## Publishing to the GitHub wiki

GitHub wikis are a separate git repository (`<repo>.wiki.git`) with no branches,
so these pages cannot be published by pushing `improving_docs_reviewers`. The
wiki is populated by copying this directory over:

```bash
git clone https://github.com/cyrilcros/platybrowser-project-2025.wiki.git /tmp/pb-wiki
cp docs/wiki/*.md /tmp/pb-wiki/             # DRAFT.md and this README excluded
cp -r docs/wiki/docs_images /tmp/pb-wiki/
cd /tmp/pb-wiki && git add -A && git commit -m "Sync wiki from docs/wiki" && git push
```

## Images

Put screenshots and figures in **`docs_images/`** — drop them in as they come,
any filename. Reference them from a page with a relative path:

```markdown
![The display panel](docs_images/display-panel.png)
```

`docs_images/` is copied along with the pages, so the same relative path works
in the repository and in the published wiki.

The wiki repository does not exist yet — it is created when the first page is
saved in the web UI (or by pushing to that URL).

`_Sidebar.md` is GitHub wiki navigation: one entry per page, in reading order.

## Naming

Page filenames are the wiki URLs: `Using-PlatyBrowser.md` → `…/wiki/Using-PlatyBrowser`.
Adding a page means adding it to `_Sidebar.md` and to the table in `Home.md`.
