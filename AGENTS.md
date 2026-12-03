# AGENTS.md

**overpressure/brand** holds every drawing and rendering of [overpressure](https://github.com/overpressure/overpressure):
the logo's drawings in `logo/`, and what each place gets in a folder per place (GitHub, Matrix, Reddit, the app's
icons). The SVG drawings are the source; every PNG is rendered from them. Where each file goes, the colours and how
to render: [README.md](README.md).

The project's rules for issues, documents, code and changes:
[conventions](https://github.com/overpressure/overpressure/blob/main/docs/develop/conventions.md).

## Setup and commands

Python 3 and a Chromium (`CHROME` names one if it isn't found), from the repository root:

```sh
python scripts/render.py --check       # every rendering there, at its size (CI runs it)
python scripts/render.py               # every PNG again from its drawing, and window/overpressure.ico
python scripts/render.py github/social/hollywood.png   # one file, here a social card from cards.json
python scripts/banner.py               # the Reddit banner's drawing, from its parameters
python OVERPRESSURE/scripts/check-docs.py --repo .              # links, AGENTS.md; OVERPRESSURE: a checkout of it
python OVERPRESSURE/scripts/check-private.py --repo . --history # nothing private in any commit
```

The social cards are set in Segoe UI Variable (Windows 11 has it; elsewhere `CARD_FONT` names its file).

## Layout

- `logo/`: the drawings ([logo/README.md](logo/README.md)). `github/`, `matrix/`, `reddit/`, `window/`: each
  place's files ([where each file goes](README.md#where-each-file-goes)). `github/social/`: the social cards,
  one page `card.html` filled from `cards.json`.
- `mockups/`: the artwork in place, to look at before uploading. `scripts/`: `render.py`, `banner.py`.

## Hard rules

- **The drawings are the source:** after a drawing changes, render its PNGs again rather than editing them, and
  list a new file in `scripts/render.py`. Uploading to GitHub, Matrix or Reddit is a maintainer's step.
- **A change to the logo itself** is discussed in an issue first.
- **Licenses:** the artwork is CC BY-SA 4.0, the scripts the Unlicense; the name and logo follow
  [TRADEMARK.md](TRADEMARK.md). Never commit the card font (Microsoft's) or another maker's branding: a headset's
  icon shows it as it looks, without its maker's logo
  ([a new headset](README.md#where-each-file-goes)).

## Changes

A branch and a pull request against `main`, titled as a conventional commit; merged by rebase or squash once `ci`
(links, private data, renderings) passes and the code owners approved
([conventions](https://github.com/overpressure/overpressure/blob/main/docs/develop/conventions.md#changes)).
