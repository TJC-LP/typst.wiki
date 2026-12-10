# Typst to PowerPoint

This fork of [Typst](https://github.com/typst/typst) (based on the Typst 0.15.1 release) adds one more output format: **`.pptx`**. You write your slides in Typst, as usual, and get a PowerPoint deck that people can open and edit. The text is real text, tables are real PowerPoint tables, and charts are real PowerPoint charts. Nothing is a flattened picture of a slide.

![Three slides exported to PowerPoint from Typst](images/hero.png)

This is an unofficial fork, not made or supported by the Typst team. Download it from the [v0.15.1-fork.1 release](https://github.com/TJC-LP/typst/releases/tag/v0.15.1-fork.1) (Linux x86_64 and Apple silicon Macs), or find the code on the [`release/v0.15.1-fork.1` branch](https://github.com/TJC-LP/typst/tree/release/v0.15.1-fork.1). [Getting started](Getting-started) has the steps.

## Why

**Write slides in plain text. Ship real PowerPoint.**

- **Built for AI.** AI tools are awkward and notoriously bad with .pptx files, but great at plain text like Typst. Don't feel like writing Typst yourself? Let the AI write it, and your team still gets a deck they can open and edit
- **Real PowerPoint, not pictures.** Text, tables and charts come out as native PowerPoint objects, so the deck stays editable after you hand it over
- **Checks its own work.** `typst pptx verify` flags missing text, broken media and invisible text, with exit codes for CI, so you (or your AI) can check a deck without opening it
- **Lives in git.** Slides are plain text, so they diff, review and version like code
- **Your template, your brand.** Put the deck on your company's `.pptx` or `.potx` template, with text in its real placeholders

The result: write slides the way you write code, and hand over the file everyone else already uses.

## Who it's for

People who like writing documents in Typst but have to hand over PowerPoint: a quarterly review for a team that edits in PowerPoint, or a report someone else will update next month.

And AI agents: writing plain text is a cheaper, faster and more efficient way for an agent to create and edit PowerPoint decks. It uses fewer tokens, and a change is a small text edit instead of a rewrite of the .pptx file.

## What it does

- **One page, one slide.** Every page Typst lays out becomes a slide. The slides take the first page's size or, on a template, the template's slide size (a `.pptx`/`.potx` file's own size, or a dictionary's `slide-width` and `slide-height`). Make your pages the same size as the template: the export doesn't warn when they differ.
- **Text stays text.** Each paragraph, list and text block becomes a PowerPoint text box where Typst put it, in the same font, size, style and colour. Lists keep real PowerPoint bullets.
- **Native tables.** A Typst `table` becomes a PowerPoint table with Typst's column widths, row heights, fills, borders, alignment, merged cells and header rows. A table that breaks across pages becomes one table per slide, with the header repeated.
- **Native charts.** Bar (and column), line, pie, waterfall and range-bar charts become PowerPoint charts, with their categories, series, colours, labels, axes and legend. See [Examples](Examples#stacked-and-100-stacked-charts).
- **Shapes and pictures.** Rectangles, ellipses and lines become PowerPoint shapes; images become pictures. Curves, gradients and SVG images become pictures too (192 PPI by default; change it with `--ppi`).
- **Templates.** A deck can go onto a `.pptx` or `.potx` template, or onto a template described in Typst as a dictionary. Text goes into the layout's placeholders. A long table in a placeholder continues on as many slides as it needs.
- **A check for lost text.** `typst pptx verify` compiles the Typst source again and checks that its text made it into the deck, plus a few other problems: broken media links, content covered by a near-full-slide fill, text overlapping a table, text in the same colour as its box, and duplicated text. It looks for missing text, not extra text, and can miss some losses (see `typst pptx verify --help`). See [Getting started](Getting-started#check-the-deck).

## What it can't do (yet)

- **Fonts aren't embedded.** The deck names each font. Whoever opens it needs those fonts installed, or PowerPoint picks a substitute. Typst's default font, Libertinus Serif, isn't named at all, so PowerPoint uses the deck's default font for it.
- **Some text styling is approximated.** Each text box has one line spacing. Letter spacing (`tracking`), word spacing and baseline shifts are dropped. Typst's hyphenation and justification can come out a little differently, and PowerPoint re-wraps each text box itself, so a line can break at a different word.
- **Equations** are exported as their characters, not as PowerPoint equations. Write them inline, on lines that start with plain words; display equations land in the wrong place. See the [equations example](Examples#equations).
- **Links inside the document** (to a label or a page) are left off. Links to web pages work.
- **Dashes, see-through or gradient colours, rotation and clipping** don't carry over exactly. Dashed strokes are drawn solid; shapes with gradient or see-through fills or strokes, rising lines, and rotated shapes or images become pictures; rotated text loses its rotation; and content a clip cuts off shows in full.
- **Tables with shapes, pictures or other tables in their cells** are drawn as shapes and text boxes, not as a PowerPoint table.
- **Charts and templates need labels.** The exporter reads charts, template layouts and placeholders from labels in your document. You write them yourself: the [Examples](Examples) show how, with small helper functions you can copy.
- **Charts have no spreadsheet behind them.** A chart's numbers are stored in the chart itself; no workbook is embedded with it.
- **Some chart options only reach bar and column charts.** The exact-layout options (`ext`: plot area, chart fonts, per-point colours and labels) apply to bar and column charts only (waterfall charts take just a label colour per series), and waterfall and range-bar charts pick their own axis range. Line charts take their line colours from the theme, so put them on a template whose theme has your colours. See the [chart examples](Examples#line-and-pie-charts).
- **No speaker notes.** There's no way yet to write speaker notes from Typst.
- **No page selection.** `typst compile` ignores `--pages` for `.pptx` output (with a warning) and exports every page; `typst pptx export` doesn't take `--pages`.
- **Bullets on a dictionary template lose their hanging indent.** On a template written as a Typst dictionary, wrapped bullet lines start under the bullet, with no gap after it. Until this is fixed, put the hidden label `pptx:phb:as=0` inside the placeholder (see the [dictionary template example](Examples#template-from-a-dictionary)).

The export warns about content it lost or drew differently (pictures, dropped links, solid strokes and so on), and `typst pptx verify` checks the finished deck. Small text differences, such as line spacing, letter and word spacing, and hyphenation, aren't printed.

## Pages

- [Getting started](Getting-started): download or build the CLI, export your first deck, check it
- [Examples](Examples): everything the export can do, from text styling to charts and templates, each shown as PDF and as PowerPoint
- [Contribute](https://github.com/TJC-LP/typst/pulls): if there's something you'd like to fix or build on, open a pull request: https://github.com/TJC-LP/typst/pulls
