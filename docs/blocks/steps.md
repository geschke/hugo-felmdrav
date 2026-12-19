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


## Block: `steps`

Numbered steps, e.g. for an installation guide, as a Bootstrap numbered list
group (`list-group-numbered`). Each step can have an image.


### Usage

* Home page: `type: steps`, `content: blocks/<name>`
* Markdown: `{{< block type="steps" content="blocks/<name>" >}}`

### Block Content (`content/blocks/<name>/index.md`)

**Fields:**

* **title**
  Heading above the list. *(optional)*

* **items**
  List of steps, numbered automatically:
  * **title**: short title of the step (bold). *(optional)*
  * **text**: description, Markdown allowed. *(optional)*
  * **image**: image shown next to the text. Looked up like all block images
    (block resource, `assets/`, path as given), with `srcset` when
    `params.images.format` is set. *(optional)*
  * **alt**: alternative text of the image. *(optional)*

* **heading**
  HTML element for the title: `h2` (default) or `h1`, `h3` … `h6`.

The Markdown body of the block's `index.md` is shown below the title.
`heading` can also be given per section on the home page or as `block`
shortcode parameter. Inside a page with its own Markdown heading, leave
`title` empty.

### Rounding and Shadow

`rounded` and `shadow` set the corners and the shadow of the list, in the
block's front matter, per section or as `block` shortcode parameters.
Without them the style's defaults apply. Values: see
[Rounding and shadows](README.md#rounding-and-shadows).

### Example

```
---
title: "Getting started"
items:
  - title: "Add the theme"
    text: "Clone the repository into `themes/hugo-felmdrav`."
  - title: "Publish"
    text: "Run `hugo` and upload the `public/` folder."
    image: "step-release.jpg"
    alt: "A rocket takes off above a laptop"
---
```

### Notes

* The list is an `<ol>`, so screen readers announce the numbers.
* With `params.theme.style = "modern"` the list gets larger corners and a soft shadow.
* If the block content page cannot be resolved or has no items, nothing is rendered.

--- 

← Previous: [Stats](stats.md)
Next: [FAQ](faq.md) →
