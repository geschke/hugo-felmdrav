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


## Block: `cta`

Call-to-action band with a title, a short text and buttons, on a colored background. Built from Bootstrap classes only.


### Usage

* Home page: `type: cta`, `content: blocks/<name>`
* Markdown: `{{< block type="cta" content="blocks/<name>" >}}`

### Block Content (`content/blocks/<name>/index.md`)

**Fields:**

* **title**
  Heading of the band. *(optional)*

* **text**
  Short text, Markdown allowed. If empty, the Markdown body of the block's
  `index.md` is used. *(optional)*

* **buttons**
  Optional list of buttons, as in [`hero-split`](hero-split.md): `text`,
  `ref` or `url`, `style`. The default style is `light` on colored
  backgrounds and `primary` if `style` contains `light` or `body`.

* **style**
  Bootstrap background class of the band, e.g. `text-bg-primary` (default),
  `text-bg-dark`, `text-bg-light` or `bg-body-tertiary`. `text-bg-*` also
  sets a matching text color and adapts to the color mode where Bootstrap does.

* **align**
  `center` (default) or `start`.

* **rounded**
  Corners of the band: `true` (default, the style's rounding), `false`
  (square) or a Bootstrap level, see below.

* **shadow**
  Shadow of the band, see below. *(optional)*

* **heading**
  HTML element for the title: `h2` (default) or `h1`, `h3` … `h6`.

`style`, `align`, `rounded`, `shadow` and `heading` can also be given per section on
the home page or as `block` shortcode parameters:

```md
{{< block type="cta" content="blocks/download" style="text-bg-dark" rounded="false" >}}
```

### Rounding and Shadow

`rounded` and `shadow` set the corners and the shadow of the band, in the
block's front matter, per section or as `block` shortcode parameters
(e.g. `rounded="0"`, `shadow="lg"`). Without them the style's defaults apply.
Values: see [Rounding and shadows](README.md#rounding-and-shadows).

### Full Width

`bleed: true` lets the colored band fill the whole width, without rounding and
shadow. See [Backgrounds and full width](README.md#backgrounds-and-full-width).

### Example

```
---
title: "Ready to try Felmdrav?"
text: "Install the theme, copy the **exampleSite** configuration and start writing."
buttons:
  - text: "Get started"
    ref: "about"
  - text: "Read the posts"
    ref: "posts"
    style: "outline-light"
style: "text-bg-primary"
align: "center"
rounded: true
---
```

### Notes

* With `params.theme.style = "modern"` the band gets larger corners, a soft shadow and more space around it.
* If the block content page cannot be resolved, nothing is rendered.

--- 

← Previous: [Hero Full](hero-full.md)
Next: [Gallery](gallery.md) →
