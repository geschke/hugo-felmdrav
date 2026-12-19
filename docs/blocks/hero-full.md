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


## Block: `hero-full`

Full-width hero with a background image, a darkening overlay and text on top. Built from Bootstrap classes only (`position-*`, `object-fit-cover`, `bg-dark` with `bg-opacity-*`), no theme CSS.


### Usage

* Home page: `type: hero-full`, `content: blocks/<name>`
* Markdown: `{{< block type="hero-full" content="blocks/<name>" >}}`

### Block Content (`content/blocks/<name>/index.md`)

**Fields:**

* **title**
  Main heading, rendered as a large display heading. *(optional)*

* **lead**
  Short text below the title. *(optional)*

* **buttons**
  Optional list of buttons, as in [`hero-split`](hero-split.md): `text`,
  `ref` or `url`, `style`. With an image the default style is `light`
  (e.g. use `outline-light` for a second button), without an image `primary`.

* **image**
  Background image, a map with `src` and `alt` or just a path. Looked up like
  all block images (page resource, `assets/`, path as given). With
  `params.images.format` it is delivered in the web format with `srcset`
  (see [Image Processing](../images.md)). An empty `alt` marks the image as
  decorative. *(optional)*

* **overlay**
  Darkening over the image: `0`, `25`, `50` (default) or `75`, mapped to
  Bootstrap's `bg-opacity-*`. `0` means no overlay; then make sure the text
  stays readable on the image. Other values give a warning and fall back to `50`.

* **align**
  Text alignment: `start`, `center` (default) or `end`.

* **height**
  `sm` (as high as the content), `md` (default, at least half the viewport
  height), `lg` (three quarters) or `full` (`min-vh-100`).

* **heading**
  HTML element for the title: `h1` (default) or `h2` … `h6`. Use `h2` when
  the page already has an `<h1>`, e.g. on single pages.

* **Markdown content**
  The body of the block's `index.md` is rendered below the lead. *(optional)*

`overlay`, `align`, `height` and `heading` can also be given per section on
the home page or as `block` shortcode parameters; these override the block's
own values:

```md
{{< block type="hero-full" content="blocks/hero" height="lg" overlay="75" >}}
```

### Rounding and Shadow

`rounded` and `shadow` set the corners and the shadow of the block (the image area), in the
block's front matter, per section or as `block` shortcode parameters
(e.g. `rounded="0"`, `shadow="lg"`). Without them the style's defaults apply.
Values: see [Rounding and shadows](README.md#rounding-and-shadows).

### Example

```
---
title: "Hero heading, full width"
lead: "A background image, a darkening overlay and text on top."
buttons:
  - text: "Primary action"
    ref: "posts"
  - text: "Secondary"
    ref: "about"
    style: "outline-light"
image:
  src: "hero-full.jpg"
  alt: ""
overlay: 50
align: "center"
height: "md"
---
```

### Notes

* Without an image the block renders as a plain text hero in the page colors.
* Text is white whenever an image is set, independent of the color mode.
* With `params.theme.style = "modern"` the block gets rounded corners and a shadow.
* If the block content page cannot be resolved, nothing is rendered.

--- 

← Previous: [Features Cards](features-cards.md)
Next: [CTA](cta.md) →
