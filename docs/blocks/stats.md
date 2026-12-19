← [Docs Overview](../../README.md) ·
[Featured Posts](featured-posts.md) ·
[Hero Split](hero-split.md) ·
[Hero Centered](hero-centered.md) ·
[Features Icons](features-icons.md) ·
[Features Hanging Icons](features-hanging-icons.md) ·
[Features Cards](features-cards.md) ·
[Hero Full](hero-full.md) ·
[CTA](cta.md) ·
[Gallery](gallery.md) ·
[Stats](stats.md) ·
[Steps](steps.md) ·
[FAQ](faq.md)


## Block: `stats`

A row of large numbers with short labels and optional icons, e.g. "3 buildings,
68 rooms". Bootstrap grid and typography classes only.


### Usage

* Home page: `type: stats`, `content: blocks/<name>`
* Markdown: `{{< block type="stats" content="blocks/<name>" >}}`

### Block Content (`content/blocks/<name>/index.md`)

**Fields:**

* **title**
  Heading above the row. *(optional)*

* **items**
  List of entries:
  * **value**: the number (or short text), shown large (`display-5`).
  * **label**: text below the number. *(optional)*
  * **icon**: Bootstrap Icons class, e.g. `bi bi-buildings`. *(optional)*

* **columns**
  Entries per row from the `md` breakpoint on: `1` to `6`. Default: the
  number of entries, at most 4. Small screens show two per row.

* **heading**
  HTML element for the title: `h2` (default) or `h1`, `h3` … `h6`.

The Markdown body of the block's `index.md` is shown below the title.
`columns` and `heading` can also be given per section on the home page or
as `block` shortcode parameters.

### Rounding and Shadow

`rounded` and `shadow` set the corners and the shadow of each entry's box, in
the block's front matter, per section or as `block` shortcode parameters.
Without them the style's defaults apply. Values: see
[Rounding and shadows](README.md#rounding-and-shadows).

### Example

```
---
title: "Felmdrav in numbers"
items:
  - value: "12"
    label: "content blocks"
    icon: "bi bi-grid-3x3-gap"
  - value: "3"
    label: "color modes: light, dark and auto"
    icon: "bi bi-circle-half"
---
```

### Notes

* Icons use `text-primary`, the primary color of the Bootstrap or Bootswatch theme.
* With `params.theme.style = "modern"` each entry sits on a light box
  (`bg-body-tertiary`, `rounded-4`); `classic` shows the entries without a box.
* If the block content page cannot be resolved or has no items, nothing is rendered.

--- 

← Previous: [Gallery](gallery.md)
Next: [Steps](steps.md) →
