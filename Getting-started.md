# Getting started

This page takes you from nothing to a checked PowerPoint deck in a few minutes.

## Install

### Download a release

Pre-built binaries are on the [v0.15.1-fork.3 release page](https://github.com/TJC-LP/typst/releases/tag/v0.15.1-fork.3):

| File | For |
|---|---|
| `typst-macos-aarch64.tar.gz` | Apple silicon Macs |
| `typst-linux-x86_64.tar.gz` | x86_64 Linux with glibc 2.36 or newer (Debian 12 or newer, for example) |

There's no pre-built binary for Windows, Intel Macs or Arm Linux. Each archive holds the `typst` binary plus LICENSE and NOTICE, and `sha256sums.txt` on the release page has their checksums. On a Mac:

```sh
curl -LO https://github.com/TJC-LP/typst/releases/download/v0.15.1-fork.3/typst-macos-aarch64.tar.gz
tar -xzf typst-macos-aarch64.tar.gz
./typst pptx --help
```

On Linux, use `typst-linux-x86_64.tar.gz` instead. Then copy `typst` somewhere on your `PATH`. The binary isn't signed, so if you download the archive with a browser instead, macOS may refuse to open it; `xattr -d com.apple.quarantine typst` clears that.

### Build from source

You need [Rust](https://rustup.rs) 1.92 or newer and Git. On Linux you also need pkg-config and the OpenSSL development package (for example `libssl-dev` on Debian or Ubuntu). Or add `--features vendor-openssl` to the build command, which builds OpenSSL from source (this needs Perl, make and a C compiler).

```sh
git clone --branch v0.15.1-fork.3 https://github.com/TJC-LP/typst.git
cd typst
cargo build --release -p typst-cli
```

To try the newest unreleased changes, use `--branch develop` instead. It can change between releases.

The build takes a few minutes. The CLI ends up at `target/release/typst`. Copy it somewhere on your `PATH`, or run it from there. Or let Cargo fetch, build and install it in one step (it lands in `~/.cargo/bin`):

```sh
cargo install --locked --git https://github.com/TJC-LP/typst --tag v0.15.1-fork.3 typst-cli
```

Check that you have the fork:

```sh
typst pptx --help
```

You should see the `export`, `verify` and `list-layouts` commands. Plain Typst doesn't have them.

## Your first deck

Save this as `hello.typ`. A 960 × 540 pt page is a standard 16:9 slide.

```typst
#set page(width: 960pt, height: 540pt, margin: 48pt)
#set text(size: 20pt)

= Hello from Typst

This slide is real PowerPoint text, so anyone can edit it.

- Bullets stay bullets
- Tables become PowerPoint tables

#table(
  columns: 3,
  [Roast], [Origin], [Bags],
  [Light], [Ethiopia], [120],
  [Dark], [Brazil], [95],
)
```

<p align="right"><sub><a href="#getting-started">↑ Back to top</a></sub></p>

## Export it

Give `typst compile` an output file that ends in `.pptx`:

```sh
typst compile hello.typ hello.pptx
```

You'll get `hello.pptx`, and one warning:

```text
warning: PowerPoint export, slide 1: text in a face the deck can't name as typst drew it; PowerPoint draws another
 = hint: slide 1: typst drew text in its own default face Libertinus Serif (the document names no font typst has, or none); the deck names no font for it, so PowerPoint uses the deck's
```

The warning is telling you that the slide uses Typst's built-in default font, which the deck can't name. Add a `#set text(font: "...")` line naming a font that Typst can find when you export (installed, or passed with `--font-path`) and that is also installed wherever the deck will be opened, and the warning goes away.

Warnings never fail `typst compile`. To export and check in one step, with exit codes for scripts and CI, use `typst pptx export`:

```sh
typst pptx export hello.typ --verify
```

| Exit code | Meaning |
|---|---|
| 0 | Success, possibly with warnings |
| 1 | Usage, compile or export error |
| 2 | The export finished, but text was lost or the deck is broken (a verify error) |
| 3 | Compile or export warnings were recorded and you passed `--strict-warnings` (unknown-font warnings and verify warnings don't count) |

Other options: `-o FILE` sets the output path, `--pages 2-3` exports only those pages (`typst compile` takes it too, and `typst pptx verify --pages` checks such a deck), `--report FILE` writes the check results as JSON, and `--ppi N` sets the resolution of anything drawn as a picture (default 192). The usual Typst options (`--root`, `--input`, `--font-path` and so on) work too.

<p align="right"><sub><a href="#getting-started">↑ Back to top</a></sub></p>

## Check the deck

`typst pptx verify` compiles the Typst file again and checks the deck against it:

```sh
typst pptx verify hello.typ hello.pptx
```

```text
┌─ VERIFY
│  Source: hello.typ
│  PPTX:   hello.pptx
└─
  text-runs:  30/30 claimed token occurrence(s) found across 1 page(s) / 1 slide(s)
  assets:     0 media part(s), 4 rels part(s), 0 error(s), 0 warning(s)
  occlusion:  1 slide(s) checked, 0 error(s)
  contrast:   0 warning(s)
  duplicates: 0 warning(s)
verify: 0 error(s), 0 warning(s)
```

It runs five checks:

| Check | What it looks for | Level |
|---|---|---|
| `text-runs` | The text in the compiled pages is somewhere in the deck (slides, layouts, masters, notes, or chart data) | error |
| `assets` | Pictures, relationships and the content-type list inside the file agree with each other | error |
| `occlusion` | A fill covering 90% or more of the slide, painted on top of content, or a text box overlapping a table by more than 0.5 pt both across and down | error |
| `contrast` | Text in exactly the same colour as the fill of its own text box or table cell, so it's invisible | warning |
| `duplicates` | The same text written by more than one shape on a slide | warning |

Errors make `verify` exit with code 2. Warnings are advice and never change the exit code. The [Examples](Examples#the-verify-report) page shows what a warning looks like.

A few things to know:

- The check goes one way. It proves the Typst content made it into the deck, not that the deck has nothing extra.
- Single characters aren't checked, and text that also appears on the template (layout, master or notes) can hide a word missing from a slide.
- It compares text, not pixels. A slide can pass and still look a little different, for example where PowerPoint wraps a line elsewhere.
- Use the same `--root`, `--input`, font and package options you exported with, so it checks the same document.

<p align="right"><sub><a href="#getting-started">↑ Back to top</a></sub></p>

## Using a template

To put a deck on an existing PowerPoint template, first see what layouts and placeholders the template has:

```sh
typst pptx list-layouts assets/alder-template.pptx
```

```text
┌─ TEMPLATE LAYOUTS
│  File: assets/alder-template.pptx
│
│  Master 0: Master
│
│    Layout 0: "Title and Picture"
│      • title (title, idx=0) @ (56, 40) 848×64 pt
│      • pic (pic, idx=1) @ (56, 124) 848×360 pt
│
│    Layout 1: "Title and Table"
│      • title (title, idx=0) @ (56, 40) 848×64 pt
│      • tbl (tbl, idx=1) @ (56, 124) 848×360 pt
│
│    Layout 2: "Blank"
│      (no placeholders)
└─
…
```

This is the example template behind the chart examples. The command then prints a hint that uses `presentation` and `slide` functions from a separate deck-template package. That package isn't published and isn't part of this export, so skip the hint and write the labels yourself.

Then attach the template to your document and label your slides. The [template example](Examples#template-from-a-dictionary) walks through it.

<p align="right"><sub><a href="#getting-started">↑ Back to top</a></sub></p>

## Next

- [Examples](Examples): everything the export can do, each shown as PDF and as PowerPoint
- [Home](Home): what the export can and can't do
