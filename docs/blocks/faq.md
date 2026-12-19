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


## Block: `faq`

Questions and answers as a Bootstrap accordion. A click on a question opens
its answer. The look (borders, corners, colors) is that of the Bootstrap or
Bootswatch theme's accordion.


### Usage

* Home page: `type: faq`, `content: blocks/<name>`
* Markdown: `{{< block type="faq" content="blocks/<name>" >}}`

### Block Content (`content/blocks/<name>/index.md`)

**Fields:**

* **title**
  Heading above the questions. *(optional)*

* **items**
  List of entries:
  * **question**: the question (button text).
  * **answer**: the answer, Markdown allowed (several paragraphs with `|`).

* **open_first**
  `true`: the first answer is open when the page loads. Default `false`.

* **always_open**
  `true`: answers stay open when another one is opened. Default `false`
  (only one answer open at a time).

* **flush**
  `true`: no outer borders and corners (`accordion-flush`), for use inside
  cards or narrow columns. Default `false`.

* **heading**
  HTML element for the title: `h2` (default) or `h1`, `h3` … `h6`. The
  questions use the next level (`h3` by default).

The Markdown body of the block's `index.md` is shown below the title.
`open_first`, `always_open`, `flush` and `heading` can also be given per
section on the home page or as `block` shortcode parameters:

```md
{{< block type="faq" content="blocks/questions" always_open="true" >}}
```

Inside a page with its own Markdown heading (e.g. `## Questions?`), leave
`title` empty; the questions then are `h3`.

### Example

```
---
title: "Frequently asked questions"
open_first: true
items:
  - question: "Does it support dark mode?"
    answer: "Yes. Set `params.theme.color_mode` to `light`, `dark` or `auto`."
  - question: "Can I use several FAQ blocks on one page?"
    answer: "Yes. Each block gets its own IDs."
---
```

### Notes

* Uses Bootstrap's collapse plugin (`bootstrap.bundle.min.js`, loaded by the
  theme). Without JavaScript only answers opened with `open_first` are visible.
* Buttons carry `aria-expanded` and `aria-controls`, answers are regions
  labelled by their question.
* IDs are derived from the page, the block and the section parameters, so
  several FAQ blocks work on one page.
* `rounded` and `shadow` are not available here; the accordion's corners
  come from the Bootstrap or Bootswatch theme (`--bs-accordion-border-radius`,
  changeable with `params.theme.css_vars`).
* If the block content page cannot be resolved or has no items, nothing is rendered.

--- 

← Previous: [Steps](steps.md)
