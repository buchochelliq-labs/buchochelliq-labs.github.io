# buchochelliq-labs.github.io

The landing page and documentation hub for [Buchochelliq Labs](https://github.com/buchochelliq-labs),
built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

Live at **https://buchochelliq-labs.github.io/**.

Each project keeps its own docs site at `https://buchochelliq-labs.github.io/<repo>/`.
This site links to those sites. It doesn't duplicate them.

## Where it's linked from

- **Org profile:** the README in [`buchochelliq-labs/.github`](https://github.com/buchochelliq-labs/.github)
  (`profile/README.md`) links here, so the site shows on
  [github.com/buchochelliq-labs](https://github.com/buchochelliq-labs).
- **About page:** `docs/about.md` is a shortened copy of that profile README. If you
  change one, update the other.

## Develop

```sh
pip install -r requirements.txt
python scripts/gen_catalog.py   # refresh docs/catalog.md from the GitHub API
mkdocs serve                    # http://127.0.0.1:8000
```

## Layout

| Path | What it is |
|---|---|
| `docs/index.md` | Landing page |
| `docs/projects/` | One overview page per project family |
| `docs/catalog.md` | Generated list of every public repository. Don't edit it by hand. |
| `scripts/gen_catalog.py` | Catalog generator. Edit `GROUPS` and `FALLBACK_DESCRIPTIONS` here. |
| `.github/workflows/deploy.yml` | Builds and deploys to GitHub Pages on every push to `main`, and nightly |

## Adding a project

Project pages are grouped under **Projects** in `nav` in `mkdocs.yml`: code review and releases,
data and analytics engineering, and terminal. Put a new page in the group that fits it, or add a group.


1. Add `docs/projects/<name>.md`.
2. Add it to `nav` in `mkdocs.yml` and to the cards in `docs/index.md`.
3. If the repository prefix doesn't match an existing group, add one to `GROUPS` in `scripts/gen_catalog.py`.

New repositories need none of this to appear on [All repositories](https://buchochelliq-labs.github.io/catalog/).
The nightly deploy picks them up. Follow these steps only to give a project its own card and overview page.
