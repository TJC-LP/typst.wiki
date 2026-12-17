# Examples

A tour of what the PowerPoint export can do, using slides from the quarterly review of **Alder & Anvil Coffee Roasters**, a small roaster we made up. Each example has a short note, the Typst source, and the same file exported two ways: **PDF** on the left, **PowerPoint** on the right. Every slide example passes `typst pptx verify` with no errors and no warnings; the one exception is the deliberate price-list mistake under [The verify report](#the-verify-report).

> Most PowerPoint panels were rendered with LibreOffice (`soffice --headless --convert-to pdf`), so spacing can differ slightly from what PowerPoint itself shows. The panels for both equation examples, both line examples, see-through and turned shapes, and tables with gaps are screenshots of PowerPoint itself. The decks use the free [Barlow](https://fonts.google.com/specimen/Barlow), [Barlow Condensed](https://fonts.google.com/specimen/Barlow+Condensed) and [Fira Math](https://github.com/firamath/firamath) fonts (SIL Open Font License); install them to open the decks as shown. Fira Math only sets the PDF's equations: PowerPoint's equations use Cambria Math, which comes with Microsoft Office. The `assets/` files these examples use (the template, pictures and logo) aren't published, so swap in your own.

## More features

The examples below show the highlights. Here's what else it supports, no picture needed (click one to see the code):

<details>
<summary><b>Column and bar charts</b>, clustered, with data labels, axis titles and a colour per bar (<code>ext</code> <code>point-colors</code>)</summary>

```typst
#import "alder.typ": *
#show: deck

// Horizontal bars with labels and axis titles; the first bar gets its own colour
#native-chart(0pt, 0pt, 408pt, 300pt,
  kind: "bar", dir: "bar",
  cats: ("Juniper Bistro", "Cedar Market", "Ridge Bakery"),
  series: (("Bags per month", (420, 310, 260), pal.moss),),
  point-colors: (pal.forest, pal.moss, pal.moss),
  labels: true, label-pos: "outside", legend: none,
  xat: "Bags per month", yat: "Account",
  ymin: 0, ymax: 500, ystep: 100,
  plot: (x: 112, y: 32, width: 270, height: 226),
)
```

`native-chart` is the helper in `alder.typ`, just below.

</details>

<details>
<summary><b>Native shapes</b>: rectangles (square or rounded, filled or outlined), circles, ellipses, and horizontal, vertical or falling lines</summary>

```typst
#rect(width: 120pt, height: 60pt, radius: 14pt, fill: olive)
#circle(radius: 30pt, stroke: 2pt + gray)
#ellipse(width: 130pt, height: 60pt, fill: maroon)
#line(length: 120pt, stroke: 3pt)
#line(end: (90pt, 60pt))  // a falling line
```

</details>

<details>
<summary><b>Pictures</b>: PNG and JPG images go into the deck as the same files. EMF and WMF files can too, through a labelled preview</summary>

```typst
#image("assets/pines.png", width: 200pt)

// EMF or WMF: a labelled box holding the file, plus a preview for the PDF
#let emf = read("assets/logo.emf", encoding: none)
#let preview = image("assets/logo.png", width: 100%, height: 100%, fit: "stretch")
#[#box(width: 200pt, height: 100pt)[#metadata(emf) #preview] <pptx:media:emf>]
```

</details>

<details>
<summary><b>Lists and columns</b>: nested bullet lists, nested numbered lists, and Typst's <code>columns</code></summary>

```typst
#columns(2)[
  - Espresso bar
    - Two-group machine
  - Brew bar

  #colbreak()
  + Weigh 18 g of coffee
  + Pull 36 g in 28 seconds
    + Stop at the target weight
]
```

</details>

<details>
<summary><b>Template files</b>: a <code>.pptx</code> or <code>.potx</code> template's picture and table placeholders. A table in a placeholder continues on more slides of the same layout, with its header and the slide's title on each</summary>

```typst
#import "alder.typ": layout, ph, phb
#metadata(read("assets/alder-template.pptx", encoding: none)) <pptx:template>
#set page(width: 960pt, height: 540pt, margin: 0pt)
#set text(font: "Barlow")
#let title = (x: 56pt, y: 40pt, w: 848pt, h: 64pt)
#let body = (x: 56pt, y: 124pt, w: 848pt, h: 360pt)

// A picture placeholder
#layout("Title and Picture")
#ph("title", title)[The new label]
#ph("pic", body, image("assets/pines.png", height: 100%))

#pagebreak()

// A table placeholder: five body rows per slide, then more slides
#layout("Title and Table")
#ph("title", title)[Wholesale deliveries]
#ph("table", body, {
  phb("rps", 5)
  table(columns: 2, table.header[Account][Bags],
    ..range(1, 11).map(i => ([Account #i], [#(i * 10)])).flatten())
})
```

`layout`, `ph` and `phb` are the label helpers in `alder.typ`, just below.

</details>

<details>
<summary><b>Links</b> to web pages, and links that jump to another slide</summary>

```typst
Order online at #link("https://example.com")[example.com]

= Agenda <agenda>

- #link(<results>)[Results]

#pagebreak()

= Results <results>

#link(<agenda>)[Back to the agenda]
```

A link to a label, a location or a page jumps to the slide its target is on. A page that runs over several slides is linked at its first slide. Table of contents entries and `@` references jump too: see [Agenda and references](#agenda-and-references).

</details>

<details>
<summary><b>Dashed and dotted lines</b>, on shapes, lines and table borders</summary>

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Shapes")[Dashed and dotted lines]

#let label(body) = text(..cond, size: 15pt, weight: "bold", fill: pal.forest, upper(body))

#grid(
  columns: (300pt, 1fr),
  column-gutter: 48pt,
  row-gutter: 0pt,
  [
    #v(14pt)
    #label[Dashed, 2 pt]
    #v(2pt)
    #line(length: 260pt, stroke: (paint: rgb("#1F4E79"), thickness: 2pt, dash: "dashed"))
    #v(26pt)
    #label[Round dots, 4 pt]
    #v(4pt)
    #line(length: 260pt, stroke: (paint: rgb("#548235"), thickness: 4pt, cap: "round", dash: (0pt, 8pt)))
    #v(26pt)
    #label[Dotted outline]
    #v(4pt)
    #rect(width: 160pt, height: 90pt, stroke: (paint: rgb("#C55A11"), thickness: 2pt, dash: "dotted"))
  ],
  [
    #v(14pt)
    #label[Dashed table borders]
    #v(4pt)
    #set text(size: 16pt)
    #table(
      columns: (1fr, auto, auto),
      inset: (x: 12pt, y: 9pt),
      stroke: (x, y) => (
        bottom: if y == 0 { 1.5pt + pal.forest } else { (paint: pal.steel, thickness: 1pt, dash: "dashed") },
      ),
      align: (left, right, right),
      table.header[*Café*][*Cups*][*Beans (kg)*],
      [Mill Street], [1,240], [86],
      [Harbour Road], [980], [71],
      [Station Square], [1,510], [104],
      [Total], [3,730], [261],
    )
  ],
)

#mark
```

![Dashed and dotted lines and dashed table borders, exported to PDF and PowerPoint](images/dashed-lines.png)

Typst's named patterns and your own `(dash, gap, ...)` lengths both carry over, with the line's cap. See also [Dots, caps and direction](#dots-caps-and-direction).

</details>

<details>
<summary><b><code>typst pptx list-layouts</code></b> shows a template's layouts and placeholders</summary>

```sh
typst pptx list-layouts assets/alder-template.pptx
```

The output is shown in [Getting started](Getting-started#using-a-template).

</details>

<details>
<summary><b>The shared style file, <code>alder.typ</code></b>: palette, fonts, titles, pines, chart and template helpers</summary>

Typst lists Barlow Condensed under the family "Barlow" at 75% width, so the file sets headings with `font: "Barlow", stretch: 75%`. The deck names that face "Barlow Condensed", as PowerPoint does.

```typst
// Alder & Anvil Coffee Roasters: a made-up roaster for the PPTX examples.
// Palette, fonts and the small helpers every example deck shares.

#let pal = (
  concrete: rgb("#ECEBE6"),
  panel: rgb("#DEDDD6"),
  paper: rgb("#F7F6F2"),
  charcoal: rgb("#2B2D2B"),
  steel: rgb("#5B6266"),
  rule: rgb("#B9BDBC"),
  forest: rgb("#2F4A3A"),
  pine: rgb("#3E5F4A"),
  moss: rgb("#8A9A7B"),
  moss-deep: rgb("#5E7356"),
  walnut: rgb("#5A3E2B"),
)

// Typst files Barlow Condensed under the family "Barlow" at 75% width;
// PowerPoint (and the deck) call it "Barlow Condensed".
#let heading-font = "Barlow Condensed"
#let cond = (font: "Barlow", stretch: 75%)
#let body-font = "Barlow"

/// A 16:9 slide deck in the roaster's style.
#let deck(body) = {
  set page(width: 960pt, height: 540pt, margin: (x: 56pt, top: 48pt, bottom: 40pt), fill: pal.concrete)
  set text(font: body-font, size: 18pt, fill: pal.charcoal)
  set par(leading: 0.55em)
  set list(marker: [■])
  body
}

/// The brand mark: a steel rule across the foot of the slide, three
/// green swatches and the name.
#let mark = {
  place(bottom + left, dy: 14pt, rect(width: 100%, height: 1pt, fill: pal.rule))
  place(bottom + right, dy: 30pt, box[
    #set text(..cond, size: 10pt, weight: "bold", fill: pal.steel)
    #stack(dir: ltr, spacing: 5pt,
      box(width: 8pt, height: 8pt, fill: pal.forest),
      box(width: 8pt, height: 8pt, fill: pal.pine),
      box(width: 8pt, height: 8pt, fill: pal.moss),
      h(3pt),
      [ALDER & ANVIL COFFEE ROASTERS],
    )
  ])
}

/// A slide title: a small steel kicker, a condensed heading, and a
/// forest block on a thin steel rule.
#let slide-title(body, kicker: none) = {
  if kicker != none {
    text(..cond, size: 13pt, weight: "bold", fill: pal.steel)[#upper(kicker)]
    v(-8pt)
  }
  text(..cond, size: 38pt, weight: "bold", fill: pal.charcoal, upper(body))
  v(-12pt)
  stack(dir: ltr, box(width: 28pt, height: 5pt, fill: pal.forest), box(width: 140pt, height: 5pt, inset: (top: 2pt), box(width: 100%, height: 1pt, fill: pal.steel)))
  v(4pt)
}

/// A stepped pine, four tiers and a trunk, standing on (`x`, `y`):
/// all rectangles, so the deck keeps it as native shapes.
#let pine(x, y, height, color) = {
  let w = height * 0.5
  let trunk = height * 0.1
  let tier = (height - trunk) / 4
  place(dx: x - w * 0.05, dy: y - trunk, rect(width: w * 0.1, height: trunk, fill: pal.walnut))
  for (i, f) in (1.0, 0.74, 0.5, 0.26).enumerate() {
    place(dx: x - w * f / 2, dy: y - trunk - tier * (i + 1), rect(width: w * f, height: tier + 0.5pt, fill: color))
  }
}

/// A ridge of pines along a walnut ground line, `width` wide.
#let ridge(x, y, width, trees) = {
  for (dx, h, color) in trees { pine(x + dx, y, h, color) }
  place(dx: x, dy: y, rect(width: width, height: 6pt, fill: pal.walnut))
}

/// Thin blueprint grid lines over a `width` × `height` area.
#let grid-lines(x, y, width, height, step: 24pt) = {
  let n = int(width / step)
  let m = int(height / step)
  for i in range(n + 1) { place(dx: x + step * i, dy: y, line(angle: 90deg, length: height, stroke: 0.5pt + pal.rule)) }
  for j in range(m + 1) { place(dx: x, dy: y + step * j, line(length: width, stroke: 0.5pt + pal.rule)) }
}

// --- Native charts --------------------------------------------------------
// The export replaces a labelled preview with a native PowerPoint chart.
// The label is `pptx:slide:<page>:chart:<index>:<key=value;...>`; the
// preview needs an image in it (its rectangle is the chart's). Here the
// image is an empty transparent SVG, and the bars drawn on top of it are
// the PDF's picture of the chart (the deck leaves them out).

#let _chart-index = counter("alder-chart")
#let _blank = bytes("<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 4 3'></svg>")

/// One chart field, written the way the label reads it.
#let _field(value) = {
  if value == none { return "none" }
  let s = str(value)
  if s == "none" { return "%6Eone" }
  s.replace("%", "%25").replace(";", "%3B")
}

/// A native chart at (`x`, `y`) on the page, `width` by `height`.
/// `fields` are the chart's data and options; `preview` is what the PDF shows.
#let chart(x, y, width, height, fields, preview) = {
  _chart-index.step()
  context {
    let pairs = fields.pairs().map(((k, v)) => k + "=" + _field(v))
    let kind = "pptx:slide:" + str(here().page()) + ":chart:" + str(_chart-index.get().first()) + ":" + pairs.join(";")
    place(top + left, dx: x, dy: y)[
      #box(width: width, height: height)[
        #place(image(_blank, format: "svg", width: width, height: height, fit: "stretch"))
        #preview
      ] #label(kind)
    ]
  }
}

/// The JSON a chart's `ext` field carries.
#let ext(..opts) = json.encode(opts.named(), pretty: false)

/// Hex for a chart colour, without the `#`.
#let hex(c) = c.to-hex().slice(1)

// --- Chart previews --------------------------------------------------------
// The PDF's picture of each chart is an SVG drawn from the same data, so its
// text (axis numbers, labels) is part of a picture, which `typst pptx verify`
// doesn't look for: the native chart's XML holds the data, not its axis labels.

/// A number as a label shows it: thousands separated, or a percentage.
#let fmt(v, percent: false, digits: 0) = {
  if percent { return str(calc.round(v * 100)) + "%" }
  let neg = v < 0
  let s = str(calc.round(calc.abs(v), digits: digits))
  let (whole, frac) = if s.contains(".") { s.split(".") } else { (s, none) }
  let out = ""
  for (i, c) in whole.clusters().rev().enumerate() {
    if i > 0 and calc.rem(i, 3) == 0 { out = "," + out }
    out = c + out
  }
  (if neg { "−" } else { "" }) + out + (if frac != none { "." + frac } else { "" })
}

#let _esc(s) = s.replace("&", "&amp;").replace("<", "&lt;")
#let _t(x, y, body, anchor: "middle", size: 12, fill: pal.steel, weight: "normal") = (
  "<text x='" + str(x) + "' y='" + str(y) + "' text-anchor='" + anchor + "' font-size='" + str(size)
    + "' font-weight='" + weight + "' fill='" + fill.to-hex() + "'>" + _esc(body) + "</text>"
)
#let _r(x, y, w, h, fill) = "<rect x='" + str(x) + "' y='" + str(y) + "' width='" + str(calc.max(w, 0)) + "' height='" + str(calc.max(h, 0)) + "' fill='" + fill.to-hex() + "'/>"
#let _l(x1, y1, x2, y2, stroke, w: 0.75) = "<line x1='" + str(x1) + "' y1='" + str(y1) + "' x2='" + str(x2) + "' y2='" + str(y2) + "' stroke='" + stroke.to-hex() + "' stroke-width='" + str(w) + "'/>"

/// The legend, centred under the chart or stacked on its right.
#let _legend(items, w, h, pos) = {
  let parts = ()
  if pos == "b" {
    let widths = items.map(((name, _)) => 16 + name.len() * 6.2 + 14)
    let x = (w - widths.sum()) / 2
    for ((name, color), iw) in items.zip(widths) {
      parts.push(_r(x, h - 15, 9, 9, color))
      parts.push(_t(x + 13, h - 7, name, anchor: "start", size: 11))
      x += iw
    }
  } else {
    let y = h / 2 - items.len() * 9
    for (name, color) in items {
      parts.push(_r(w - 92, y, 9, 9, color))
      parts.push(_t(w - 79, y + 8, name, anchor: "start", size: 11))
      y += 18
    }
  }
  parts.join()
}

/// The SVG of a bar, line, pie, waterfall or range-bar chart.
#let _svg(kind, w, h, plot, cats, series, dir, grp, ymin, ymax, ystep, labels, percent-labels, legend, title, xat, yat, point-colors, hidden-first) = {
  let parts = ()
  let (px, py, pw, ph) = (plot.x, plot.y, plot.width, plot.height)
  if title != none { parts.push(_t(w / 2, 16, title, size: 14, fill: pal.charcoal, weight: "bold")) }
  if kind == "pie" {
    let values = series.first().at(1)
    let total = values.sum()
    let (cx, cy, r) = (px + pw / 2, py + ph / 2, calc.min(pw, ph) / 2)
    let a = -90deg
    for (i, v) in values.enumerate() {
      let b = a + 360deg * v / total
      let large = if b - a > 180deg { 1 } else { 0 }
      let (x1, y1) = (cx + r * calc.cos(a), cy + r * calc.sin(a))
      let (x2, y2) = (cx + r * calc.cos(b), cy + r * calc.sin(b))
      parts.push("<path d='M " + str(cx) + " " + str(cy) + " L " + str(x1) + " " + str(y1) + " A " + str(r) + " " + str(r) + " 0 " + str(large) + " 1 " + str(x2) + " " + str(y2) + " Z' fill='" + point-colors.at(i).to-hex() + "' stroke='" + pal.concrete.to-hex() + "' stroke-width='1.5'/>")
      if labels {
        let m = (a + b) / 2
        parts.push(_t(cx + r * 0.62 * calc.cos(m), cy + r * 0.62 * calc.sin(m) + 4, fmt(v / total, percent: true), size: 12, fill: pal.paper, weight: "bold"))
      }
      a = b
    }
    if legend != none { parts.push(_legend(cats.zip(point-colors), w, h, legend)) }
    return parts.join()
  }
  let horizontal = dir == "bar"
  // Value -> distance along the value axis.
  let vlen = if horizontal { pw } else { ph }
  let scale(v) = vlen * (v - ymin) / (ymax - ymin)
  // Gridlines and value labels.
  let v = ymin
  while v <= ymax + 1e-9 {
    let label = if grp == "percentStacked" { fmt(v, percent: true) } else { fmt(v) }
    if horizontal {
      let x = px + scale(v)
      parts.push(_l(x, py, x, py + ph, pal.rule))
      parts.push(_t(x, py + ph + 14, label, size: 11))
    } else {
      let y = py + ph - scale(v)
      parts.push(_l(px, y, px + pw, y, pal.rule))
      parts.push(_t(px - 6, y + 4, label, anchor: "end", size: 11))
    }
    v += ystep
  }
  let n = cats.len()
  let band = (if horizontal { ph } else { pw }) / n
  // Category labels.
  for (i, c) in cats.enumerate() {
    if horizontal { parts.push(_t(px - 6, py + band * (i + 0.5) + 4, c, anchor: "end", size: 11)) }
    else { parts.push(_t(px + band * (i + 0.5), py + ph + 15, c, size: 11)) }
  }
  if kind == "line" {
    for (name, values, color) in series {
      let pts = values.enumerate().map(((i, v)) => (px + band * (i + 0.5), py + ph - scale(v)))
      parts.push("<polyline fill='none' stroke='" + color.to-hex() + "' stroke-width='2.25' points='" + pts.map(((x, y)) => str(x) + "," + str(y)).join(" ") + "'/>")
      if labels {
        for ((x, y), v) in pts.zip(values) {
          // One decimal, as the deck's `0.0` label format shows it.
          let s = fmt(v, digits: 1)
          if not s.contains(".") { s += ".0" }
          parts.push(_t(x, y - 7, s, size: 10, fill: color))
        }
      }
    }
  } else {
    let stacked = grp in ("stacked", "percentStacked")
    let visible = series.enumerate().filter(((i, _)) => not (hidden-first and i == 0))
    let k = if stacked { 1 } else { series.len() }
    let bw = band / 1.6
    let each = bw / k
    for i in range(n) {
      let total = series.map(s => s.at(1).at(i)).sum()
      let base = 0
      for (j, (name, values, color)) in series.enumerate() {
        let raw = values.at(i)
        let v = if grp == "percentStacked" { raw / total } else { raw }
        let start = if stacked { base } else { 0 }
        let off = (band - bw) / 2 + (if stacked { 0 } else { each * j })
        let fill = if j == 0 and point-colors != none { point-colors.at(i) } else { color }
        if not (hidden-first and j == 0) {
          if horizontal {
            let x = px + scale(start)
            let y = py + band * i + off
            parts.push(_r(x, y, scale(start + v) - scale(start), each, fill))
            if labels {
              let text = if percent-labels { fmt(v, percent: true) } else { fmt(raw) }
              if stacked { parts.push(_t(x + (scale(start + v) - scale(start)) / 2, y + each / 2 + 4, text, size: 11, fill: pal.paper, weight: "bold")) }
              else { parts.push(_t(px + scale(start + v) + 4, y + each / 2 + 4, text, anchor: "start", size: 11, fill: pal.charcoal)) }
            }
          } else {
            let x = px + band * i + off
            let y = py + ph - scale(start + v)
            parts.push(_r(x, y, each, scale(start + v) - scale(start), fill))
            if labels {
              let text = if kind == "waterfall" and j == 1 { "+" + fmt(raw) } else if kind == "waterfall" and j == 2 { "−" + fmt(raw) } else { fmt(raw) }
              if raw != 0 {
                if stacked { parts.push(_t(x + each / 2, y + (scale(start + v) - scale(start)) / 2 + 4, text, size: 11, fill: pal.paper, weight: "bold")) }
                else { parts.push(_t(x + each / 2, y - 5, text, size: 11, fill: pal.charcoal)) }
              }
            }
          }
        }
        base += v
      }
    }
  }
  parts.push(if horizontal { _l(px, py, px, py + ph, pal.steel) } else { _l(px, py + ph, px + pw, py + ph, pal.steel) })
  if xat != none { parts.push(_t(px + pw / 2, h - (if legend == "b" { 24 } else { 4 }), xat, size: 11, fill: pal.charcoal)) }
  if yat != none { parts.push("<text transform='translate(12 " + str(py + ph / 2) + ") rotate(-90)' text-anchor='middle' font-size='11' fill='" + pal.charcoal.to-hex() + "'>" + _esc(yat) + "</text>") }
  if legend != none {
    let items = series.enumerate().filter(((i, _)) => not (hidden-first and i == 0)).map(((_, (name, _, color))) => (name, color))
    parts.push(_legend(items, w, h, legend))
  }
  parts.join()
}

/// A native PowerPoint chart in the deck, drawn as an SVG preview in the PDF.
/// `series` is a list of (name, values, colour).
#let native-chart(
  x, y, width, height,
  kind: "bar", dir: "col", grp: "clustered",
  cats: (), series: (),
  title: none, xat: none, yat: none,
  labels: false, label-pos: none, label-format: none, label-number: none, label-color: none,
  legend: "b",
  ymin: 0, ymax: 100, ystep: 20, ynf: none,
  point-colors: none,
  plot: (x: 56, y: 12, width: 400, height: 200),
  exact: auto,
) = {
  let exact = if exact == auto { kind == "bar" } else { exact }
  let (w, h) = (width.pt(), height.pt())
  let hidden-first = kind in ("waterfall", "range-bar")
  let svg-dir = if kind == "range-bar" { "bar" } else { dir }
  let svg-grp = if hidden-first { "stacked" } else { grp }
  let body = _svg(kind, w, h, plot, cats, series, svg-dir, svg-grp, ymin, ymax, ystep, labels, label-format == "percent" or label-number == "0%", legend, title, xat, yat, point-colors, hidden-first)
  let svg = "<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 " + str(w) + " " + str(h) + "' font-family='Barlow'>" + body + "</svg>"
  let fields = (
    ct: kind, dir: dir, grp: grp,
    cats: cats.join("|"),
    ser: series.map(((name, values, _)) => name + "~" + values.map(str).join("~")).join("||"),
    sc: series.map(((_, _, c)) => if c == none { "none" } else { hex(c) }).join(","),
    sl: if legend == none { 0 } else { 1 },
    sdl: if labels { 1 } else { 0 },
  )
  if legend != none { fields.insert("lgp", legend) }
  if title != none { fields.insert("ttl", title) }
  if xat != none { fields.insert("xat", xat) }
  if yat != none { fields.insert("yat", yat) }
  if label-pos != none { fields.insert("lp", label-pos) }
  if label-format != none { fields.insert("lf", label-format) }
  if label-number != none { fields.insert("lnf", label-number) }
  if labels { fields.insert("lfs", 11) }
  // Pie slices take their colours from `pc`. Bar charts can too; this
  // helper sends theirs in the exact-layout options (`ext`).
  if point-colors != none and kind == "pie" { fields.insert("pc", point-colors.map(hex).join(",")) }
  if label-color != none { fields.insert("lc", hex(label-color)) }
  if kind not in ("pie",) {
    fields.insert("ymin", ymin)
    fields.insert("ymax", ymax)
    fields.insert("yint", ystep)
    if ynf != none { fields.insert("ynf", ynf) }
  }
  if exact {
    let opts = (font: "Barlow", font-size: 11, text-color: hex(pal.steel), frame: false, gap-width: 60, plot-area: plot)
    if kind == "bar" and dir == "bar" { opts.insert("reverse-categories", true) }
    if point-colors != none { opts.insert("point-colors", (point-colors.map(hex),)) }
    fields.insert("ext", ext(..opts))
  }
  chart(x, y, width, height, fields, image(bytes(svg), format: "svg", width: width, height: height))
}

/// Waterfall series from steps: (label, change) pairs, then the total.
/// Returns the categories and the Base / Increase / Decrease / Total series
/// the waterfall chart expects, in that order.
#let waterfall-series(start-label, start, steps, total-label, colors: (pal.pine, pal.steel, pal.forest)) = {
  let cats = (start-label,) + steps.map(s => s.at(0)) + (total-label,)
  let (base, up, down, tot) = ((0,), (0,), (0,), (start,))
  let run = start
  for (_, d) in steps {
    if d >= 0 { base.push(run); up.push(d); down.push(0) } else { base.push(run + d); up.push(0); down.push(-d) }
    tot.push(0)
    run += d
  }
  base.push(0); up.push(0); down.push(0); tot.push(run)
  (cats, (("Base", base, none), ("Increase", up, colors.at(0)), ("Decrease", down, colors.at(1)), ("Total", tot, colors.at(2))))
}

/// Range-bar series from (label, start, end) rows: Base and Range.
#let range-series(rows, color: pal.pine) = {
  let cats = rows.map(r => r.at(0))
  let base = rows.map(r => calc.min(r.at(1), r.at(2)))
  let span = rows.map(r => calc.abs(r.at(2) - r.at(1)))
  (cats, (("Base", base, none), ("Range", span, color)))
}

// --- Template labels --------------------------------------------------------

/// The template layout this slide goes on.
#let layout(name) = context [#place(hide(box(width: 1pt, height: 1pt))) #label("pptx:slide:" + str(here().page()) + ":layout:" + name)]

/// The content of placeholder `name`, placed at its frame.
#let ph(name, frame, body) = context [
  #place(top + left, dx: frame.x, dy: frame.y, box(width: frame.w, height: frame.h, body))
  #label("pptx:slide:" + str(here().page()) + ":ph:" + name)
]

/// A placeholder switch, put inside the placeholder: `phb("rps", 5)`.
#let phb(key, value) = [#place(hide(box(width: 1pt, height: 1pt))) #label("pptx:phb:" + key + "=" + str(value))]

/// Template art: drawn in the PDF, left out of the deck (its master has it).
#let art(body) = [#place(body) <pptx:art>]
```

</details>

## Text and shapes

Paragraphs and lists become PowerPoint text boxes, in the same place and font as in the PDF, with real bullets. The pines are stacked rectangles, so they stay native PowerPoint shapes you can select and recolour.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Q3 review")[From one drum to three cafés]

#grid(
  columns: (480pt, 1fr),
  column-gutter: 40pt,
  [
    We started in a borrowed garage with a 5 kg drum roaster.

    Now we roast six days a week and run three cafés.

    Every batch is still cupped before it leaves the floor.

    #v(4pt)
    This quarter in short:
    - Wholesale grew to 41 accounts, up from 29
    - The new 15 kg roaster cut our batch queue by half
    - Our Saturday cupping class sold out every week
  ],
  box(width: 328pt, height: 300pt)[
    #place(rect(width: 328pt, height: 270pt, fill: pal.panel))
    #grid-lines(0pt, 0pt, 328pt, 264pt)
    #ridge(0pt, 264pt, 328pt, (
      (34pt, 120pt, pal.moss-deep), (82pt, 196pt, pal.forest), (132pt, 140pt, pal.pine),
      (178pt, 170pt, pal.forest), (224pt, 104pt, pal.moss-deep), (264pt, 150pt, pal.pine),
      (300pt, 84pt, pal.moss),
    ))
    #place(dx: 228pt, dy: 0pt, box(width: 100pt, height: 92pt, fill: pal.charcoal, inset: 12pt)[
      #set text(..cond, fill: pal.paper)
      #text(size: 44pt, weight: "bold")[3]
      #v(-36pt)
      #text(size: 15pt, weight: "bold")[CAFÉS]
    ])
  ],
)

#mark
```

![A text slide exported to PDF and PowerPoint](images/text-and-shapes.png)

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Text styling

Bold, italic, underline, strikethrough, colours, sizes, two fonts, subscript and superscript all carry over as PowerPoint text formatting. The link opens the web page from PowerPoint. Each paragraph keeps its alignment, including justified text.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Text")[Text styling]

#grid(
  columns: (1fr, 1fr),
  column-gutter: 40pt,
  [
    *Bold*, _italic_ and *_both_*. \
    #underline[Underlined] and #strike[struck through]. \
    #text(fill: pal.forest)[Forest], #text(fill: pal.steel)[steel] and #text(fill: pal.walnut)[walnut] text. \
    #text(size: 12pt)[Small], #text(size: 18pt)[regular], #text(size: 26pt)[large]. \
    #text(..cond, size: 22pt, weight: "bold")[BARLOW CONDENSED] and Barlow. \
    CO#sub[2] from the roaster, and our 3#super[rd] café. \
    Order online at #link("https://example.com/alder-anvil")[example.com/alder-anvil].
  ],
  [
    #set text(size: 16pt)
    #box(width: 100%, fill: pal.paper, inset: 12pt, stroke: 1pt + pal.rule)[
      #align(left)[Left aligned: the roast log.]
    ]
    #v(4pt)
    #box(width: 100%, fill: pal.paper, inset: 12pt, stroke: 1pt + pal.rule)[
      #align(center)[Centred: the menu board.]
    ]
    #v(4pt)
    #box(width: 100%, fill: pal.paper, inset: 12pt, stroke: 1pt + pal.rule)[
      #box(width: 100%, align(right)[Right aligned: the price list.])
    ]
    #v(4pt)
    #box(width: 100%, fill: pal.paper, inset: 12pt, stroke: 1pt + pal.rule)[
      #par(justify: true)[Justified: every line of this paragraph runs from the left edge to the right edge.]
    ]
  ],
)

#mark
```

![Text styling exported to PDF and PowerPoint](images/text-styling.png)

For a single right-aligned line in a padded box, put a full-width box around it (`box(width: 100%, align(right)[...])`), and write `par(justify: true)[...]` for a justified paragraph, as above.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Dots, caps and direction

Round dots come out as round dots, and dashes and gaps keep the lengths they have in Typst, with round, square or flat caps. A line drawn backwards (right to left, bottom to top, or up a slope) starts its pattern at the same end as in Typst, so the two lines on the right end differently, just as in the PDF.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Shapes")[Dots, caps and direction]

#let label(body) = text(..cond, size: 15pt, weight: "bold", fill: pal.forest, upper(body))
#let sample(name, body) = [#label(name) #v(2pt) #body #v(30pt)]

// A long dash, a short one: easy to see which end a line starts at.
#let pattern = (paint: pal.walnut, thickness: 3pt, dash: (18pt, 5pt, 4pt, 5pt))

#grid(
  columns: (1fr, 1fr),
  column-gutter: 48pt,
  [
    #v(14pt)
    #sample[Round dots, 4 pt][#line(length: 300pt, stroke: (paint: pal.moss-deep, thickness: 4pt, cap: "round", dash: (0pt, 8pt)))]
    #sample[Round dashes, 3 pt][#line(length: 300pt, stroke: (paint: pal.forest, thickness: 3pt, cap: "round", dash: (10pt, 8pt)))]
    #sample[Square dashes, 3 pt][#line(length: 300pt, stroke: (paint: rgb("#1F4E79"), thickness: 3pt, cap: "square", dash: (10pt, 8pt)))]
  ],
  [
    #v(14pt)
    #sample[Left to right][#line(length: 300pt, stroke: pattern)]
    #sample[Right to left][#line(start: (300pt, 0pt), end: (0pt, 0pt), stroke: pattern)]
    #sample[Dash and dot, round caps][#line(length: 300pt, stroke: (paint: pal.steel, thickness: 3pt, cap: "round", dash: (14pt, 7pt, 0pt, 7pt)))]
  ],
)

#mark
```

![Round dots, capped dashes and lines drawn both ways, exported to PDF and PowerPoint](images/dots-direction.png)

Where the caps close every gap (round dots no farther apart than they are wide, or `"dotted"` with round caps), the line is drawn solid, as Typst draws it.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## See-through and turned

See-through colours (`transparentize`, or an `rgb` with an alpha) keep their transparency on fills, lines, text, table cells and cell borders, and stay native shapes and text. Rotated shapes, pictures and text boxes come out as PowerPoint objects turned to the same angle, so they can still be edited and turned further.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Shapes")[See-through and turned]

#box(width: 100%, height: 300pt)[
  // See-through fills: where the circles overlap, the colours mix.
  #place(dx: 0pt, dy: 0pt, circle(radius: 78pt, fill: pal.forest.transparentize(35%)))
  #place(dx: 104pt, dy: 0pt, circle(radius: 78pt, fill: pal.moss.transparentize(35%)))
  #place(dx: 52pt, dy: 88pt, circle(radius: 78pt, fill: pal.walnut.transparentize(35%)))
  #place(dx: 0pt, dy: 262pt, text(fill: pal.charcoal.transparentize(50%), size: 20pt)[Faint, see-through text])

  // Turned shapes, a turned picture and a turned text box.
  #place(dx: 400pt, dy: 6pt, rotate(-6deg, image("assets/pines.png", width: 200pt)))
  #place(dx: 650pt, dy: 10pt, rotate(12deg, box(
    stroke: 3pt + rgb("#B03A2E").transparentize(15%),
    radius: 4pt,
    inset: (x: 14pt, y: 8pt),
    text(..cond, size: 30pt, weight: "bold", fill: rgb("#B03A2E").transparentize(15%))[SOLD OUT],
  )))
  #place(dx: 470pt, dy: 176pt, rotate(4deg, block(
    width: 340pt,
    fill: pal.paper,
    stroke: 1pt + pal.rule,
    inset: 16pt,
  )[
    #text(..cond, size: 15pt, weight: "bold", fill: pal.forest)[SATURDAY CUPPING CLASS] \
    Six seats, three coffees, one hour. Book at the counter.
  ]))
]

#mark
```

![See-through circles and text, and a turned picture, stamp and card, exported to PDF and PowerPoint](images/see-through-turned.png)

A skew, a mirror image, or a rotation inside a table cell stays as Typst drew it, and the export warns.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Tables with merged cells

A Typst `table` becomes a PowerPoint table: column widths, fills, borders and alignment carry over, and cells that span columns or rows (`table.cell(colspan: ..)`, `rowspan: ..`) become merged cells. A table with a `table.header` has PowerPoint's Header Row option turned on. Click into any cell in PowerPoint and type.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Tables")[Merged cells and header rows]

#set text(size: 15pt)
#let head(body) = text(..cond, size: 15pt, weight: "bold", fill: pal.paper, upper(body))
#table(
  columns: (110pt, 1fr, 1fr, 1fr, 1fr),
  inset: (x: 10pt, y: 9pt),
  align: (x, y) => if x == 0 { left + horizon } else { center + horizon },
  stroke: 0.75pt + pal.rule,
  fill: (x, y) => if y < 2 { pal.forest } else if x == 0 { pal.panel } else { none },
  table.header(
    table.cell(rowspan: 2, head[Café]),
    table.cell(colspan: 2, head[Weekday]),
    table.cell(colspan: 2, head[Weekend]),
    head[Opens], head[Closes], head[Opens], head[Closes],
  ),
  [Mill Street], [6:30], [18:00], [7:30], [17:00],
  [Harbor Road], [6:00], [16:00], table.cell(colspan: 2, text(fill: pal.steel)[Closed]),
  [Old Depot], [7:00], [19:00], [8:00], [19:00],
  table.cell(colspan: 5, fill: pal.paper, align: left)[
    #text(size: 13pt, fill: pal.steel)[Holiday hours are posted in each café a week ahead.]
  ],
)

#mark
```

![A table with merged cells exported to PDF and PowerPoint](images/merged-cells.png)

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Long table across slides

When a table is too long for one page, Typst breaks it and repeats the header. Each page becomes a slide with its own PowerPoint table, header included. Nothing extra to do.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Production")[Roast schedule, week 42]

#let coffees = (
  ("Huila", "Light", 12), ("Guji", "Light", 9), ("Huehuetenango", "Medium", 15),
  ("Nyeri", "Light", 6), ("Cerrado", "Medium-dark", 15), ("Cajamarca", "Medium", 12),
  ("House espresso", "Medium-dark", 15), ("Decaf Huila", "Medium", 9),
)
#let days = ("Mon", "Tue", "Wed", "Thu", "Fri", "Sat")
#let times = ("6:00", "7:15", "8:30", "9:45")
#let tone = (Light: pal.moss-deep, Medium: pal.walnut, Medium-dark: pal.charcoal)

#set text(size: 14pt)
#table(
  columns: (70pt, 70pt, 1fr, 140pt, 90pt, 110pt),
  inset: (x: 10pt, y: 6pt),
  stroke: (x, y) => if y == 0 { none } else { (bottom: 0.75pt + pal.rule) },
  fill: (x, y) => if y == 0 { pal.forest } else if calc.even(y) { pal.paper } else { none },
  align: (x, y) => if x in (4,) { right + horizon } else { left + horizon },
  table.header(
    ..([Day], [Start], [Coffee], [Roast], [Batch], [Roaster])
      .map(h => text(..cond, size: 15pt, fill: pal.paper, weight: "bold", upper(h))),
  ),
  ..for (d, day) in days.enumerate() {
    for (t, time) in times.enumerate() {
      let (name, roast, kg) = coffees.at(calc.rem(d * 3 + t, coffees.len()))
      (
        [#day], [#time], [#name],
        text(fill: tone.at(roast), weight: "bold", roast),
        [#kg kg], [#if kg > 9 [15 kg drum] else [5 kg drum]],
      )
    }
  },
)

#mark
```

![A long table split across two slides, in PDF and PowerPoint](images/long-table.png)

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Tables with gaps

A table with gaps between its cells (`gutter`, `column-gutter` or `row-gutter`) stays one PowerPoint table. Each gap becomes a thin empty column or row with no fill and no lines, and a merged cell spans the gaps it covers. Pictures and shapes in cells sit on top of the table, where Typst put them, so the table itself stays editable.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Tables")[Cafés at a glance]

#let head(body) = text(..cond, size: 15pt, weight: "bold", fill: pal.paper, upper(body))
// A bar for the week's cups: a shape on its own in a cell.
#let bar(cups) = rect(width: cups * 0.1pt, height: 14pt, fill: pal.moss)

#set text(size: 16pt)
#table(
  columns: (120pt, 1fr, 90pt, 170pt, 110pt),
  column-gutter: 10pt,
  row-gutter: 6pt,
  inset: (x: 12pt, y: 8pt),
  align: (center + horizon, left + horizon, right + horizon, left + horizon, right + horizon),
  fill: (x, y) => if y == 0 { pal.forest } else { pal.paper },
  stroke: none,
  table.header[][#head[Café]][#head[Cups]][][#head[Beans (kg)]],
  image("assets/mill-street.png", height: 52pt), [Mill Street], [1,240], bar(1240), [86],
  image("assets/harbour-road.png", height: 52pt), [Harbour Road], [980], bar(980), [71],
  image("assets/station-square.png", height: 52pt), [Station Square], [1,510], bar(1510), [104],
  table.cell(colspan: 2, align: left + horizon)[*All three cafés*], [*3,730*], [], [*261*],
)

#mark
```

![A table with gaps, pictures and bars in its cells, exported to PDF and PowerPoint](images/gap-table.png)

A gap row stays on the slide of the row above it when a table runs over several slides. A few tables are still drawn as shapes and text boxes, with a warning saying why (see [What it can't do](Home#what-it-cant-do-yet)). Keep a picture or shape in a cell of its own, as the bars here are, rather than next to text.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Stacked and 100% stacked charts

Charts come out as real PowerPoint charts, with their data inside. Typst has no chart element, so a chart is a *labelled preview*: a picture you draw for the PDF, plus a label that carries the chart's data. The export swaps the preview for a native chart in the same spot. Here, `native-chart` in `alder.typ` writes the label and draws the preview as an SVG from the same data.

`grp: "stacked"` stacks the series; `grp: "percentStacked"` stacks them to 100%. Data labels show the values you give, so for labels that read as percentages, give the values as fractions with a `0%` label number format.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Charts")[Stacked and 100% stacked]

// Stacked columns: bags sold by channel.
#native-chart(0pt, 112pt, 440pt, 310pt,
  kind: "bar", dir: "col", grp: "stacked",
  cats: ("Jan", "Feb", "Mar", "Apr", "May", "Jun"),
  series: (
    ("Wholesale", (1240, 1300, 1420, 1510, 1630, 1720), pal.forest),
    ("Cafés", (820, 790, 880, 940, 1010, 1080), pal.moss),
    ("Online", (310, 280, 350, 420, 460, 530), pal.steel),
  ),
  ymin: 0, ymax: 3500, ystep: 500, ynf: "#,##0",
  plot: (x: 52, y: 10, width: 380, height: 240),
)

// 100% stacked bars: each café's sales mix, with labels in the bars.
#native-chart(464pt, 112pt, 384pt, 310pt,
  kind: "bar", dir: "bar", grp: "percentStacked",
  cats: ("Mill Street", "Harbor Road", "Old Depot"),
  series: (
    ("Espresso drinks", (0.55, 0.48, 0.62), pal.forest),
    ("Drip & pour-over", (0.30, 0.37, 0.22), pal.moss),
    ("Beans to go", (0.15, 0.15, 0.16), pal.steel),
  ),
  labels: true, label-pos: "center", label-number: "0%", label-color: pal.paper,
  ymin: 0, ymax: 1, ystep: 0.25, ynf: "0%",
  plot: (x: 84, y: 10, width: 290, height: 236),
)

#mark
```

![Stacked and 100% stacked charts exported to PDF and PowerPoint](images/native-chart.png)

<details>
<summary><b>The chart label, field by field</b></summary>

- The label is `pptx:slide:<page>:chart:<index>:<fields>`, where the fields are `key=value` pairs joined by `;`. Escape `;` as `%3B` and `%` as `%25`.
- The preview must contain at least one image: the chart takes the image's rectangle. Everything inside the preview is left out of the deck.
- Data: `ct` (`bar`, `line`, `pie`, `waterfall`, `range-bar`), `dir` (`col` or `bar`), `grp` (`clustered`, `stacked`, `percentStacked`), `cats` (categories joined by `|`), `ser` (series joined by `||`, each `name~value~value...`), `sc` (series colours, hex without `#`; on a line chart, the line and marker colour).
- Text: `ttl` (chart title), `xat` and `yat` (axis titles).
- Data labels: `sdl` (`0` hides them; they show when it's left out), `lp` (`inside`, `outside`, `center`, `inside-base`), `lf` (`value`, `category`, `percent`, `category-percent`, or `none` to hide them; waterfall and range-bar labels always show the value), `lnf` (number format), `lc` (colour), `lfs` (size), `lsk` (points to skip).
- Value axis: `ymin`, `ymax`, `yint`, `ynf` (number format), `sg` (`0` hides gridlines). Category labels: `tlp` (`next-to`, `high`, `low`, `none`).
- Legend: `sl` (`0` hides it), `lgp` (`b`, `t`, `l`, `r`, `tr`).
- Point colours: `pc`, hex colours joined by `,`, one per category (`none` keeps the series colour). A pie colours its slices; a bar or column chart colours its first series' bars. Line, waterfall and range-bar charts ignore it, with a warning.
- Exact layout: `ext`, a JSON object. Every chart kind takes `plot-area`, `font`, `font-size`, `text-color`, `auto-title` and `frame`, and every chart with axes (all but pie) takes `show-value-axis`. `reverse-categories` works on bar, column, line and waterfall charts; `gap-width` and `series-label-colors` on bar, column, waterfall and range-bar charts. `overlap`, `point-colors` and point labels are for bar and column charts only. An option a chart kind doesn't take is left off, with a warning.

`typst pptx verify` looks for every piece of text the page draws as Typst text. The chart's XML holds the categories, series names and values, but not the axis numbers, so the previews here draw their text inside the SVG picture, which `verify` doesn't read.

</details>

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Line and pie charts

A line chart takes one series per line, each in its own colour; a pie chart takes one series, with a colour for each slice. This slide sits on our template file only for its theme fonts (see [Template from a dictionary](#template-from-a-dictionary) for how a deck attaches a template).

```typst
#import "alder.typ": *
#show: deck

// The deck goes on our template file, for its theme: PowerPoint sets
// these charts' text in the theme's fonts.
#metadata(read("assets/alder-template.pptx", encoding: none)) <pptx:template>

#slide-title(kicker: "Charts")[Line and pie charts]

// A line chart with two series and data labels.
#native-chart(0pt, 112pt, 450pt, 310pt,
  kind: "line",
  cats: ("Jan", "Feb", "Mar", "Apr", "May", "Jun"),
  series: (
    ("House espresso", (84.5, 85.0, 85.5, 86.0, 86.25, 86.5), pal.forest),
    ("Single origins", (86.0, 86.5, 87.25, 87.5, 88.0, 88.5), pal.moss),
  ),
  labels: true, label-number: "0.0",
  title: "Average cupping score",
  ymin: 82, ymax: 90, ystep: 2,
  plot: (x: 44, y: 34, width: 396, height: 220),
)

// A pie chart: one colour per slice, percentage labels, legend on the right.
#native-chart(480pt, 112pt, 368pt, 310pt,
  kind: "pie",
  cats: ("Colombia", "Ethiopia", "Brazil", "Kenya", "Other"),
  series: (("Share of green coffee", (34, 24, 20, 12, 10), none),),
  point-colors: (pal.forest, pal.pine, pal.moss, pal.steel, pal.walnut),
  labels: true, label-format: "percent", label-pos: "inside", label-color: pal.paper,
  legend: "r",
  title: "Green coffee by origin",
  plot: (x: 20, y: 36, width: 240, height: 240),
)

#mark
```

![Line and pie charts exported to PDF and PowerPoint](images/charts-line-pie.png)

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Waterfall and range-bar charts

A waterfall chart shows how a starting value changes step by step. Its label carries four series in this order: an invisible base, the increases, the decreases and the totals; `waterfall-series` in `alder.typ` works them out from a list of steps. A range-bar chart shows a span for each category, as an invisible base and the span; `range-series` works those out from (label, start, end) rows.

```typst
#import "alder.typ": *
#show: deck

// The deck goes on our template file, for its theme: PowerPoint sets
// these charts' text in the theme's fonts.
#metadata(read("assets/alder-template.pptx", encoding: none)) <pptx:template>

#slide-title(kicker: "Charts")[Waterfall and range-bar charts]

// A waterfall: the change in monthly profit, step by step.
#let (cats, series) = waterfall-series("May", 18400, (
  ("Wholesale", 4200), ("Cafés", 2100), ("Green coffee", -3300), ("Staff", -1600),
), "June")
#native-chart(0pt, 112pt, 480pt, 310pt,
  kind: "waterfall",
  cats: cats, series: series,
  labels: true, label-number: "#,##0", label-color: pal.paper,
  legend: none,
  title: "Profit bridge, May to June ($)",
  ymin: 0, ymax: 30000, ystep: 5000,
  plot: (x: 52, y: 34, width: 420, height: 236),
)

// A range-bar chart: where each roast level should finish, in °C.
#let (cats, series) = range-series((
  ("Light", 196, 205), ("Medium", 210, 219), ("Medium-dark", 220, 226), ("Dark", 226, 232),
))
#native-chart(504pt, 112pt, 344pt, 310pt,
  kind: "range-bar",
  cats: cats, series: series,
  legend: none,
  title: "Drop temperature by roast (°C)",
  ymin: 170, ymax: 240, ystep: 10,
  plot: (x: 86, y: 34, width: 244, height: 236),
)

#mark
```

![Waterfall and range-bar charts exported to PDF and PowerPoint](images/charts-waterfall-range.png)

`ymin`, `ymax` and `yint` set the value axis on these two chart kinds too, so the deck uses the same scale as the PDF.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Template from a dictionary

A deck can go onto a template, so its slides use the template's master and layouts and its text lands in real placeholders. The template can be a `.pptx` or `.potx` file:

```typst
#metadata(read("template.pptx", encoding: none)) <pptx:template>
```

or, as here, a Typst dictionary with the slide size, a solid background and each layout's placeholders. Each slide names its layout, and each placeholder's content is a `place` with a label:

- `pptx:slide:<page>:layout:<name>` on an invisible `place`: the layout this slide goes on (`layout` in `alder.typ`)
- `pptx:slide:<page>:ph:<name>` on a `place`: the content for placeholder `<name>` (`ph`)
- `pptx:art` on a `place`: art the PDF draws but the template already has, which the deck leaves out (`art`)

```typst
#import "alder.typ": pal, heading-font, body-font, cond, pine, ridge, layout, ph, art

// The deck's template, as a dictionary: slide size, master background,
// and each layout's placeholders (frame, size, colour, font).
#let frames = (
  cover-title: (x: 72pt, y: 170pt, w: 560pt, h: 120pt),
  cover-sub: (x: 72pt, y: 300pt, w: 560pt, h: 60pt),
  title: (x: 56pt, y: 40pt, w: 848pt, h: 64pt),
  body: (x: 56pt, y: 124pt, w: 520pt, h: 360pt),
)
#let ph-style(frame, size, color, font, ..extra) = (..frame, size: size, fill: color, font: font, ..extra.named())

#metadata((
  slide-width: 960pt,
  slide-height: 540pt,
  master: (background: (type: "solid", fill: pal.concrete), fixed-shapes: (), footer: none),
  layouts: (
    "Title Slide": (
      placeholders: (
        title: ph-style(frames.cover-title, 54pt, pal.charcoal, heading-font, weight: "bold"),
        subtitle: ph-style(frames.cover-sub, 20pt, pal.steel, body-font),
      ),
      fixed-shapes: (),
    ),
    "Title and Content": (
      placeholders: (
        title: ph-style(frames.title, 38pt, pal.charcoal, heading-font, weight: "bold"),
        body: ph-style(frames.body, 19pt, pal.charcoal, body-font),
      ),
      fixed-shapes: (),
    ),
  ),
)) <pptx:template>

#set page(width: 960pt, height: 540pt, margin: 0pt, background: [
  // Template art: the PDF draws the background; the deck's master has it.
  #art(rect(width: 960pt, height: 540pt, fill: pal.concrete))
])
#set text(font: body-font, fill: pal.charcoal)

// Slide 1: the cover.
#layout("Title Slide")
#place(dx: 640pt, dy: 0pt, rect(width: 320pt, height: 540pt, fill: pal.forest))
#for i in range(1, 13) { place(dx: 640pt + 26.6pt * i, dy: 0pt, line(angle: 90deg, length: 540pt, stroke: 0.5pt + pal.pine)) }
#ridge(640pt, 430pt, 320pt, (
  (52pt, 140pt, pal.moss-deep), (108pt, 220pt, pal.moss), (168pt, 160pt, pal.moss-deep),
  (222pt, 196pt, pal.moss), (274pt, 120pt, pal.moss-deep),
))
#place(dx: 72pt, dy: 150pt, rect(width: 28pt, height: 6pt, fill: pal.forest))
#place(dx: 100pt, dy: 152.5pt, rect(width: 120pt, height: 1pt, fill: pal.steel))
#ph("title", frames.cover-title, text(..cond, size: 54pt, weight: "bold", fill: pal.charcoal)[THIRD QUARTER REVIEW])
#ph("subtitle", frames.cover-sub, text(size: 20pt, fill: pal.steel)[Alder & Anvil Coffee Roasters · October])

#pagebreak()

// Slide 2: title and bullets.
#layout("Title and Content")
#place(dx: 640pt, dy: 124pt, rect(width: 264pt, height: 360pt, fill: pal.paper, stroke: 1pt + pal.steel))
#place(dx: 640pt, dy: 124pt, rect(width: 264pt, height: 8pt, fill: pal.forest))
#pine(860pt, 470pt, 110pt, pal.moss)
#pine(812pt, 470pt, 76pt, pal.moss-deep)
#place(dx: 664pt, dy: 152pt, box(width: 216pt)[
  #set text(size: 15pt, fill: pal.steel)
  #text(..cond, size: 17pt, weight: "bold", fill: pal.forest)[NEXT QUARTER]
  #v(2pt)
  Open the Mill Street café and add a second cupping class on Wednesdays.
])
#ph("title", frames.title, text(..cond, size: 38pt, weight: "bold", fill: pal.charcoal)[ROASTERY HIGHLIGHTS])
#ph("body", frames.body, {
  set text(size: 19pt)
  [
    - Roasted 18.4 tonnes of green coffee, our most in any quarter
    - Moved light roasts to early mornings, when the drum runs most evenly
    - Two new single origins from Peru and Kenya joined the menu
  ]
})
```

![A two-slide deck on a dictionary template, exported to PDF and PowerPoint](images/template.png)

In the PowerPoint file, the title, subtitle and bullets sit in the layout's placeholders. The shapes outside the placeholders stay ordinary shapes. The bullets keep Typst's markers and hanging indent, since this template's body placeholder draws no bullets of its own. Switches for a placeholder: `pptx:phb:as=0` writes the list's own bullets and indents instead of the template's list style, `pptx:phb:af=0` turns off shrink-text-on-overflow, `pptx:phb:pg=0` keeps a table on one slide, and `pptx:phb:rps=<n>` puts `n` body rows on each slide (the header rows repeat on top).

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Equations

Equations come through as real PowerPoint equations, so they can be edited in PowerPoint's equation editor. Display equations (with spaces inside the `$ ... $`) are centred on their own line; inline equations stay in the sentence. In the PDF, this slide sets its equations in Fira Math, a sans-serif math font that sits well next to Barlow; PowerPoint sets them in its own math font, Cambria Math.

A few equations stay as Typst drew them, and the export warns about each one: a display equation PowerPoint's equation format can't hold becomes a picture, and an inline one keeps its plain characters (see [What it can't do](Home#what-it-cant-do-yet)). Apps that can't show PowerPoint equations show a picture of a display equation, or the text of an inline one.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Math")[The numbers behind a good cup]

#set text(size: 20pt)
// A sans-serif math font that matches Barlow, for the PDF; the deck's
// equations use PowerPoint's Cambria Math.
#show math.equation: set text(font: "Fira Math")
Every cup we sell starts with a brew ratio near $1:16$.

#v(6pt)
#grid(
  columns: (1fr, 1fr),
  column-gutter: 24pt,
  row-gutter: 16pt,
  ..(
    ([Brew ratio], [Water $= 18 "g" times 16 = 288 "g"$]),
    ([Extraction yield], [Yield $= 1.35% times 288 "g" div 18 "g" = 21.6%$]),
    ([Water temperature], [Brew at $93 degree"C" plus.minus 2 degree"C"$]),
    ([Batch cost], [Cost $= 0.4 "kg" times \$6.40 = \$2.56$]),
  ).map(((name, formula)) => block(width: 100%, fill: pal.paper, stroke: 1pt + pal.rule, inset: 16pt)[
    #text(..cond, size: 15pt, weight: "bold", fill: pal.forest, upper(name)) \
    #formula
  ]),
)

#mark
```

![Equations exported to PDF and PowerPoint](images/equations.png)

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Spacing and links in equations

Operators next to words or units (`=`, `×`, `−` and the rest) keep the spaces Typst gives them, also inside fractions, roots and matrices, and so does a sign after an operator. A link on an equation, or on part of one, keeps the equation as a PowerPoint equation: a clear click area over the linked part goes where the link goes.

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Math")[Spacing and links in equations]

#set text(size: 22pt)
// A sans-serif math font that matches Barlow, for the PDF; the deck's
// equations use PowerPoint's Cambria Math.
#show math.equation: set text(font: "Fira Math")

Operators beside words keep their spaces: Dose $= 18 "g"$, water $= 16 times "dose"$.

$ "Yield" = ("TDS" times "beverage") / "dose" $

A sign after an operator keeps its space too: $"margin" = -"cost" + "price"$.

Tap the ratio to open the brew guide: #link("https://example.com/brew-guide")[$1:16$].

$ "Strength" = #link("https://example.com/tds")[$"TDS"$] times 100% $

#mark
```

![Spaced operators and linked equations, exported to PDF and PowerPoint](images/math-spacing-links.png)

The links work in Slide Show, where the pointer turns into a hand over the linked part. A link to the slide it's on is left off. A display equation that Typst breaks across pages shows each page's rows on its own slide, as a picture.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Speaker notes

Notes for the presenter go into each slide's PowerPoint notes, where Notes view and Presenter View show them. A note is a `metadata` value `(t: "Note", v: "...")` with the label `<pdfpc>`. That's the format the Polylux and Touying slide packages already write for their `speaker-note` function, so decks made with them get their notes with no changes. In plain Typst, add a one-line helper:

```typst
#import "alder.typ": *
#show: deck

#let note(text) = [#metadata((t: "Note", v: text)) <pdfpc>]

#slide-title(kicker: "Q3 review")[From one drum to three cafés]

#grid(
  columns: (480pt, 1fr),
  column-gutter: 40pt,
  [
    We started in a borrowed garage with a 5 kg drum roaster.

    Now we roast six days a week and run three cafés.

    Every batch is still cupped before it leaves the floor.

    #v(4pt)
    This quarter in short:
    - Wholesale grew to 41 accounts, up from 29
    - The new 15 kg roaster cut our batch queue by half
    - Our Saturday cupping class sold out every week
  ],
  box(width: 328pt, height: 300pt)[
    #place(rect(width: 328pt, height: 270pt, fill: pal.panel))
    #grid-lines(0pt, 0pt, 328pt, 264pt)
    #ridge(0pt, 264pt, 328pt, (
      (34pt, 120pt, pal.moss-deep), (82pt, 196pt, pal.forest), (132pt, 140pt, pal.pine),
      (178pt, 170pt, pal.forest), (224pt, 104pt, pal.moss-deep), (264pt, 150pt, pal.pine),
      (300pt, 84pt, pal.moss),
    ))
    #place(dx: 228pt, dy: 0pt, box(width: 100pt, height: 92pt, fill: pal.charcoal, inset: 12pt)[
      #set text(..cond, fill: pal.paper)
      #text(size: 44pt, weight: "bold")[3]
      #v(-36pt)
      #text(size: 15pt, weight: "bold")[CAFÉS]
    ])
  ],
)

#note("Open with the café count.\nKeep this under a minute.")

#mark
```

![A slide with speaker notes, exported to PDF and shown as a PowerPoint notes page](images/speaker-notes.png)

The note belongs to the slide (page) it's on; a page that runs over several slides has its notes on the first. Each line of the note becomes a paragraph, and several notes on one slide are joined with a blank line between them. Notes are plain text.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Agenda and references

A table of contents (`outline`) and `@` references jump to the slide their target is on, like any other link inside the document. An equation in a heading stays a PowerPoint equation in the outline, and the text around it keeps the jump. A reference to something on its own slide keeps its text, without a jump.

```typst
#import "alder.typ": *
#show: deck

// Each heading starts a slide and becomes its title.
#set heading(numbering: "1.")
#show heading: it => slide-title(kicker: [Section #counter(heading).display("1")], it.body)
// The agenda lists the sections without page numbers.
#show outline.entry: it => link(it.element.location(), text(size: 24pt, it.indented(it.prefix(), it.body())))
#set outline(indent: 0pt)

#slide-title(kicker: "Q3 review")[Agenda]
#outline(title: none, depth: 1)
#mark

#pagebreak()

= Roasting <roasting>

The new 15 kg roaster cut our batch queue by half. What that did for the
cafés is in @cafes.
#mark

#pagebreak()

= Cafés <cafes>

Three cafés now, up from one. Their beans come from the roastery: see
@roasting.
#mark

#pagebreak()

= Next quarter <next>

A fourth café, if @cafes keeps growing.
#mark
```

This makes four slides: the agenda and one slide per section. In Slide Show, click an agenda entry or a "Section 2" reference to jump to that slide.

The agenda leaves out page numbers and dot leaders: in PowerPoint an entry's page number would follow its title instead of sitting at the right edge. Typst's default outline still jumps; only the looks differ.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## Exporting some pages

`--pages` exports only the pages you pick, as with PDF: page numbers and ranges, separated by commas (`2,4-5`, or `3-` for page 3 to the end). It works with `typst compile`, and with `typst pptx export`, which then checks only those pages' text. Using the agenda above:

```sh
typst pptx export agenda.typ --pages 1,3 --verify
```

The deck has two slides: the agenda and "Cafés". Links to pages that weren't exported keep their text but lose the jump, and the export says so:

```text
warning: PowerPoint export, slides 1 and 2: link left off; the text stays (3 times)
 = hint: slide 1: "1." links to page 2, which isn't exported; the deck keeps the text without the link
 = hint: slide 1: "3." links to page 4, which isn't exported; the deck keeps the text without the link
 = hint: slide 2: "Section\u{a0}1" links to page 2, which isn't exported; the deck keeps the text without the link
```

To check a deck made with `--pages` later, pass the same pages to `typst pptx verify`:

```sh
typst pptx verify agenda.typ agenda.pptx --pages 1,3
```

A selection that picks no page is an error.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>

## The verify report

This timeline is plain Typst shapes and text. After exporting it, run `verify`, or export with `--report` to check and save the results in one step:

```typst
#import "alder.typ": *
#show: deck

#slide-title(kicker: "Mill Street café")[Road to opening day]

#let steps = (
  ("AUG", "Lease signed", pal.moss-deep),
  ("SEP", "Walnut bar built", pal.walnut),
  ("OCT", "Espresso line in", pal.steel),
  ("NOV", "Staff training", pal.pine),
  ("DEC", "Doors open", pal.forest),
)
#let (x0, y0, gap) = (24pt, 70pt, 200pt)

#place(dx: x0, dy: y0 + 20pt, rect(width: gap * 4, height: 3pt, fill: pal.steel))
#for (i, (month, what, color)) in steps.enumerate() {
  let x = x0 + gap * i
  place(dx: x - 22pt, dy: y0, rect(width: 44pt, height: 44pt, fill: color))
  place(dx: x - 22pt, dy: y0 + 11pt, box(width: 44pt, align(center, text(..cond, size: 17pt, weight: "bold", fill: pal.paper, month))))
  place(dx: x - 80pt, dy: y0 + 60pt, box(width: 160pt, align(center, text(..cond, size: 20pt, weight: "bold", fill: pal.charcoal, what))))
}

#place(dx: 0pt, dy: 200pt, rect(width: 6pt, height: 80pt, fill: pal.forest))
#place(dx: 6pt, dy: 200pt, box(width: 842pt, height: 80pt, inset: (x: 18pt, y: 16pt), fill: pal.paper, stroke: 1pt + pal.rule)[
  #set text(size: 17pt)
  #text(weight: "bold", fill: pal.forest)[Opening week plan:] free drip coffee
  before 8 a.m., a cupping table every afternoon, and a bag of the
  house espresso for the first hundred guests.
])

#mark
```

![A timeline slide exported to PDF and PowerPoint](images/timeline.png)

```sh
typst pptx export 06-timeline.typ timeline.pptx --report timeline-report.json
```

```text
┌─ VERIFY
│  Source: 06-timeline.typ
│  PPTX:   timeline.pptx
└─
  text-runs:  51/51 claimed token occurrence(s) found across 1 page(s) / 1 slide(s)
  assets:     0 media part(s), 4 rels part(s), 0 error(s), 0 warning(s)
  occlusion:  1 slide(s) checked, 0 error(s)
  contrast:   0 warning(s)
  duplicates: 0 warning(s)
verify: 0 error(s), 0 warning(s)
```

`--report` saves the same results as JSON:

```json
{
  "schema_version": 1,
  "text_runs": {
    "pages": 1,
    "slides": 1,
    "claimed_tokens": 51,
    "matched_tokens": 51,
    "missing": []
  },
  "assets": {
    "media_parts": 0,
    "rels_parts": 4,
    "errors": [],
    "warnings": []
  },
  "occlusion": {
    "slides_checked": 1,
    "errors": []
  },
  "contrast": {
    "warnings": []
  },
  "duplicates": {
    "warnings": []
  },
  "fit": null
}
```

Here's what a problem looks like. In this table the header "Price" is the same colour as its cell, so nobody can read it:

```typst
#set page(width: 960pt, height: 540pt, margin: 48pt)
#set text(font: "Barlow", size: 20pt)
= Price list
#v(12pt)
#table(
  columns: 2,
  fill: (x, y) => if y == 0 { rgb("#2B2D2B") },
  [Drink], text(fill: rgb("#2B2D2B"))[Price],
  [Flat white], [4.50],
)
```

```text
┌─ VERIFY
│  Source: oops.typ
│  PPTX:   oops.pptx
└─
  text-runs:  7/7 claimed token occurrence(s) found across 1 page(s) / 1 slide(s)
  assets:     0 media part(s), 4 rels part(s), 0 error(s), 0 warning(s)
  occlusion:  1 slide(s) checked, 0 error(s)
  contrast:   1 warning(s)
  duplicates: 0 warning(s)
  WARN [contrast] ppt/slides/slide1.xml: run "Price" in table cell uses color #2B2D2B equal to its enclosing fill — the text is invisible
verify: 0 error(s), 1 warning(s)
```

Contrast and duplicate findings are warnings, so this still exits 0. A missing piece of text, a broken file or a text box overlapping a table is an error and exits 2.

<p align="right"><sub><a href="#examples">↑ Back to top</a></sub></p>
