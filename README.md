# berkshire-skies-press

## Publishing
Push to `main`. GitHub Actions builds with Hugo (version pinned in `.github/workflows/hugo.yaml`) and deploys to GitHub Pages.
Preview locally with `hugo server`. Nothing changes on the live site by date; edit, commit, push.

## Adding a book
`hugo new content books/<short-name>` creates the folder from `archetypes/books/`.
New books start as drafts: preview them with `hugo server -D`.
Put `cover.jpg`, `press-kit.pdf` and `sample-chapter.pdf` in that folder when ready.

## Book fields
| Field | Used for |
|---|---|
| `running` | Catalog number: `catalogPrefix` (in `hugo.toml`) + `-` + running |
| `author` | Byline and metadata |
| `description` | Search/social description and metadata |
| `status` | Free text shown on the pages |
| `publication_date` | Metadata only; leave "" until fixed |
| `pages`, `pages_final` | Page count; goes into metadata only when `pages_final: true` |
| `formats[].isbn` | Shown and added to metadata when filled in |
| `formats[].schema_format` | schema.org book format (`Paperback`, `EBook`) |
| `formats[].retailers` | Buy buttons; none shown while empty |
| `sample_chapter` | File name of the sample chapter PDF in the book's folder; adds a link on the home page card. No link while empty or if the file is missing |
| `chapters` | Contents list: `title` and `summary` per chapter, numbered automatically; nothing shown while empty |

Metadata templates: `layouts/partials/head-meta.html` and `book-jsonld.html`.
Contents list: `layouts/partials/book-chapters.html`. Keep the book's body text to prose; chapters go in front matter.
