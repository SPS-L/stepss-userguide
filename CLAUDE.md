# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is the LaTeX source for the STEPSS (Static and Transient Electric Power Systems Simulation) user guide — a formal reference manual covering data formats, model library, installation, and the three integrated modules: Helios (power flow), RAMSES (dynamic simulation), and CODEGEN (user-defined model compiler).

Authors: Dr. Petros Aristidou, Dr. Thierry Van Cutsem.

This *document* is licensed CC BY 4.0 (see LICENSE). The *software* it documents is not, and it is not under a single licence: STEPSS is an umbrella over components licensed separately. The two user interfaces are Apache 2.0; RAMSES is proprietary to the University of Liège, free for non-commercial use; Helios and CODEGEN are under Academic Public Licenses. Do not describe the platform as a whole under any one of these, in either direction. `getting-started/license.md` in stepss-docs owns these facts, the guide prints that page as `generated/license`, and the README summarises in one paragraph and links out. Anything more here becomes a third copy.

The free-of-charge limits (1000 buses, 2 cores) are lifted by a `$LICENSE` record in the user's data files, not by a separate build. There is one RAMSES binary, so nothing that is not the engine can tell which way it is running.

## Build

No Makefile or build scripts exist. Compile with three passes of `pdflatex`: the
first two resolve cross-references, and the guide is long enough that the table
of contents still shifts page numbers on the second.

```bash
pdflatex stepss_doc.tex
pdflatex stepss_doc.tex
pdflatex stepss_doc.tex
```

Output: `stepss_doc.pdf`, about 540 pages. Prerequisites: a LaTeX distribution
with `pdflatex` and the packages listed below.

**Check the log for `\end occurred inside a group`, which is not an error and
does not fail the build.** An unclosed `{\it ...` in `codegen/functions.tex`
leaked slanted roman type into everything that followed it. That file used to be
the last thing included, so it discoloured a few lines and nobody saw it; the
generated chapters now sit after it, and the same bug slanted 350 pages. Any
group left open in an early file does this, silently.

## Document Structure

Main file: `stepss_doc.tex`, which holds parts, chapters and includes and no
prose of its own. The design comes from `sps-report.cls`, the SPS-L report
class: Palatino body, Roboto Slab titles, a photographic cover with the CUT and
SPS-L logo, and a title page carrying the STEPSS logo from `stepss-docs`.

The class is derived from the TU Delft report template (CC BY-NC 4.0, Daan
Zwaneveld). Changes on top of it are listed at the head of the file. Keep that
list current: it is the only record of how far this has diverged from upstream.

`tools/from_docs.py` refuses to emit a character `pdflatex` cannot set.

Every chapter, the licence at the front included, is under `generated/` and
comes from stepss-docs, as the next section describes. There are no
hand-written chapters: the site is the one source and the guide its printed
form. Every image is in `figures/`.

Front matter: `generated/license`. Then eight parts.

**Part I, General:** `generated/overview`, `generated/install`, `generated/updating`,
`generated/quickstart`, `generated/files`, `generated/network`

**Part II, The graphical interface:** `generated/gui-first-run`,
`generated/gui-interface`, `generated/gui-running`

**Part III, Power Flow (Helios):** `generated/power-flow`

**Part IV, Dynamic Simulation (RAMSES):** `generated/ref-init`,
`generated/dyn-records`, `generated/disturbances`,
`generated/solver-settings`, the four `generated/model-dctl*` chapters,
`generated/eigenanalysis`

**Part V, Model library:** `generated/model-index` plus eight
`generated/model-*` chapters

**Part VI, User-defined models (CODEGEN):** `generated/user-models`, the
block library as `generated/cg-blocks` and one `generated/cg-blocks-*`
chapter per category, then `generated/codegen-examples` and
`generated/cg-studio`

**Part VII, STEPSS in Python:** `generated/py-*`, `generated/uramses`

**Part VIII, Test systems and resources:** `generated/ts-*`, `generated/res-*`


## Generated chapters

`tools/from_docs.py` converts stepss-docs pages into `generated/*.tex` with
pandoc. Run it after any change to a page it lists, and `--check` in review to
catch a stale one. The outputs are committed so the guide builds without the
site checked out.

Six things about it are load-bearing:

- **`MANIFEST` is the guide's table of contents.** Every chapter is a page
  listed there; a new chapter is a new page on the site plus a line in
  `MANIFEST` and an `\include` in `stepss_doc.tex`. Do not bring back a
  hand-written chapter beside a generated one: that is the duplication that
  left the guide out of step with the site.
- **Do not edit `generated/`.** Every file says so in its header, and the next
  run overwrites it.
- **Code fences are masked before anything else runs**, using CommonMark's rule
  of up to three spaces of indent. Most fences on those pages sit inside a list
  and are indented; matching only column-zero backticks pairs an opening fence
  with some later block's closing one, and every transformation past that point
  stops firing without any error.
- **Unicode is mapped, not passed through.** The site draws block diagrams out
  of box-drawing characters and labels them in Greek, and this document is
  pdflatex under OT1. `CODE_MAP` takes the ASCII form inside a fence, where
  verbatim can hold no commands; `TEXT_MAP` takes `\ensuremath{...}` outside
  one, which is legal in both modes. The mapping runs on the finished LaTeX,
  after pandoc has decided what is math: doing it to the Markdown puts a dollar
  next to one pandoc has not resolved and it pairs the wrong two.
- **pandoc is pinned.** `PANDOC_VERSION` in the script names the release the
  committed chapters came from, and the script refuses any other: another
  release lays display math out differently and rewrites every chapter. An
  upgrade is a bump of that constant plus the regenerated chapters, in one
  commit.
- **An SVG figure is converted only when its source changes.**
  `figures/.sources.sha256` holds the SHA-256 of the SVG behind each PDF, and
  `--check` fails on a mismatch or a missing PDF. `rsvg-convert` picks up the
  machine's fonts, so a conversion on every run would rewrite every PDF.

## Key Directories

- `models/`, standalone companion notes for individual device models (wind turbines, thermal torque controllers, discrete controllers). Compiled separately, not part of this document.
- `generated/`, every chapter, mirrored from stepss-docs. Generated; do not edit.
- `figures/`, every image. The ones the generator collects from stepss-docs are its output: raster images are copied on each run, SVGs are converted to PDF when their hash in `figures/.sources.sha256` no longer matches. The rest, `cover.jpg` and the two logos (`FIG_KEEP` in the script), are not touched. Any other file there that no chapter uses any more is removed on the next run, and `--check` reports it.
- `tools/`, the generator.

## LaTeX Conventions

- **Page style**: `sps-report.cls` sets the geometry (`hscale=0.75`, `vscale=0.8` on A4), two-sided with `openright`, and the running heads. There is no `A4.STY` any more.
- **Figures**: referenced by name, resolved through `\graphicspath{{figures/}{./}}`. A chapter never spells out a directory, which is what let the 42 block files move without being touched: they ask for `codegen/<block>.pdf` and that resolves under `figures/`.
- **Key packages**: `amsmath`, `mdframed`, `algorithmic`, `fontawesome5` (for `\faHandPointRight`), `hyperref`, `enumitem` (with `nolistsep`), `epsfig`, `bm`, `xcolor`. The generated chapters add `longtable`, `booktabs`, `array`, `calc`, `graphicx` and `fvextra`, all loaded from `docs-preamble.tex` along with the `docsnote` box and the `hypersetup` that colours links instead of boxing them.
