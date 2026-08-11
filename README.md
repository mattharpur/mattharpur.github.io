# Portfolio — Matthew Harpur

A single-page personal site. Plain HTML, CSS, and ~15 lines of JS — no framework,
no build step, nothing to install. Edit a file, push, done.

```
index.html          all the content lives here
css/style.css       one stylesheet, light + dark via CSS variables
js/main.js          theme toggle only
assets/             résumé download
.nojekyll           tells GitHub Pages to serve the files as-is
```

## Publishing to GitHub Pages

1. Create a repo on GitHub. The name decides your URL:
   - `mattharpur.github.io` → served at `https://mattharpur.github.io`
   - anything else, e.g. `portfolio` → `https://mattharpur.github.io/portfolio/`
2. From this directory:

```bash
git init && git add -A && git commit -m "Portfolio site" && git branch -M main && git remote add origin https://github.com/mattharpur/<repo>.git && git push -u origin main
```

3. On GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.
   First build takes a minute or two.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. (Opening `index.html` directly by double-clicking
works too — nothing here needs a server.)

## Before you publish — four things to fill in

- **Every linked repo is private.** `Repora-App-iOS` and `repora-app-web` are the
  real repos behind the featured card's links, but both are private — a visitor
  clicking them gets a 404. Make them public, or delete the `card__links` list.
  A dead repo link reads worse than no link.
- **The two team projects have no repo of yours.** Nothing under your account
  matches the movie theater or macro tracker apps, so those repos are presumably on
  a teammate's account. Their links currently point at your GitHub profile as a
  placeholder — get the real URLs or remove those `card__links` blocks.
- **Résumé format.** `assets/` currently holds the `.docx`. Export a PDF from Word,
  save it as `assets/Matthew_Harpur_Resume.pdf`, and update the Résumé link in
  `index.html` (search for `Matthew_Harpur_Resume.docx`). Recruiters open PDFs;
  a `.docx` download is friction.
- **Portfolio URL on the résumé.** Your résumé has a `[Portfolio URL]` placeholder.
  Replace it with the Pages URL once it's live.

## How Repora is split

It appears twice, on purpose, with no duplicated sentences:

- **Experience** — the business: founding the LLC, CREATE funding, the
  coach-in-the-loop pivot, cost as a product constraint, deciding what not to build.
- **Projects** — the engineering: multi-tenant Postgres with RLS, the HIBP
  k-anonymity auth flow, Claude API model routing. Full-width featured card above
  the two smaller ones.

The Experience entry ends with a link down to Projects so a reader following the
business story lands on the technical detail.

> Heads up: you already have a repo named `mattharpur/portfolio` ("Career and Life
> Planning"). Pick a different name, or rename that one first.

## Editing

Everything is in `index.html`, in the order it appears on the page: hero → about →
experience → projects → leadership → contact. Section markers look like
`<!-- ── Projects ── -->`. To add a project, copy an existing `<article class="card">`
block; the grid reflows on its own.

## Hero — split field

The hero is a fixed brand block styled after olaolu.dev: Bulldog Red field with
an Arch Black panel on the right, the graduation portrait straddling the seam
(the red stole in the photo echoes the field), an offset white frame and a dot
grid as the geometric accents. It deliberately does **not** change with the
theme — only the page below it does. On screens under 900px the black panel
drops and everything stacks on red.

Photo files in `assets/`: `portrait.jpg` (1067×1600, ~660KB) and
`portrait-small.jpg` (640w) are the web versions, wired up via `srcset`.
**`IMG_4408.JPG` is the 32MB original — don't commit it.** Add a `.gitignore`
with `assets/IMG_4408.JPG` before the first push, or move it out of the folder.

## Theme — UGA

Bulldog Red `#BA0C2F`, Arch Black, Chapel Bell White — fixed at the top of
`css/style.css` as `--uga-red`, `--uga-black`, `--uga-white`. Red carries every
interactive element; black is the hero's counter-field and the emphasis ink.
Corners are squared throughout (`--radius: 0`) to match the flat, geometric look.

The brand values never change between themes; the *usage* colours do:

| Role | Light | Dark |
|---|---|---|
| `--accent` — links, buttons, section numbers | `--uga-red` `#BA0C2F` | `#ff6f7f` (red, brightened) |
| `--btn-ink` — text on the primary button | white | black |
| `--code-ink` — inline `code` | `#8f1029` | `#ff97a3` |
| `--rule-2` — second spec rule | black | white |

The hero (red field, black panel) is theme-fixed. Every text/background pair was
measured in both themes and clears 4.5:1 (WCAG AA); the hero title is white on
Bulldog Red at 6.6:1. If you change `--accent`, re-check the primary button:
bright reds need dark ink, deep reds need white.
