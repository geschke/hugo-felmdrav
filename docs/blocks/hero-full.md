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

Full-width hero with a background image, a darkening overlay and text on top. Built from Bootstrap classes only (`position-*`, `object-fit-cover`, `bg-dark` with `bg-opacity-*`), no theme CSS. With the options below it becomes a hero that fills the first screen from edge to edge, see [Full-screen hero](#full-screen-hero).


### Usage

* Home page: `type: hero-full`, `content: blocks/<name>`
* Markdown: `{{< block type="hero-full" content="blocks/<name>" >}}`

### Block Content (`content/blocks/<name>/index.md`)

**Fields:**

* **title**
  Main heading, rendered as a large display heading. *(optional)*

* **eyebrow**
  Small pill above the title, e.g. a version. Markdown and shortcodes work:
  `"v{{< param version >}}"`. *(optional)*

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
  decorative. `position` sets which part stays visible when the image is
  cropped, e.g. on phones (CSS `object-position`: `left`, `right`,
  `30% 50%`; default is the center). *(optional)*

* **overlay**
  Darkening over the image: `0`, `25`, `50` (default) or `75`, mapped to
  Bootstrap's `bg-opacity-*`. `0` means no overlay; then make sure the text
  stays readable on the image. Other values give a warning and fall back to `50`.

* **overlay_style**
  `solid` (default) darkens the whole image evenly. `gradient` is dark at the
  bottom and almost clear at the top; `overlay` sets the strength at the
  bottom. Use it with `valign: end`, so the text sits on the dark part.

* **align**
  Horizontal position of the text: `start`, `center` (default) or `end`.

* **valign**
  Vertical position of the text: `start` (top), `center` (default) or `end`
  (bottom).

* **height**
  `sm` (as high as the content), `md` (default, at least half the viewport
  height), `lg` (three quarters), `full` (`min-vh-100`) or `screen`
  (the visible screen minus the navbar, so the lower edge is in view when the
  page opens). `screen` uses `params.navbar.height`, see
  [Configuration](../configuration.md#navbar-height).
  `image` lets the image decide: as high as the image at full width, at most
  the screen. The image is hardly cropped, and on square or narrow windows the
  next content starts earlier. On phones and tablets in portrait format the
  image stands on top, fades to black, and the text follows below. Choose it
  when the subject fills the whole image, and `screen` for images that can
  lose their sides.

* **heading**
  HTML element for the title: `h1` (default) or `h2` … `h6`. Use `h2` when
  the page already has an `<h1>`, e.g. on single pages.

* **title_size**
  Size of the title, `1` (largest) to `6`, Bootstrap's `display-*`. Default `5`.

* **scroll_hint**
  `true` shows a round arrow at the bottom that leads to the content below the
  hero. No JavaScript. Default `false`.

* **bleed**
  `true`: from edge to edge, without rounding and shadow, see
  [Backgrounds and full width](README.md#backgrounds-and-full-width).

* **behind_navbar**
  `true`: the image starts at the top of the page, behind the navbar. Only for
  the first block of the home page, with `bleed: true` and the navbar style
  `modern`; otherwise it has no effect. Looks best with `float = true`.

* **Markdown content**
  The body of the block's `index.md` is rendered below the lead. *(optional)*

`overlay`, `overlay_style`, `align`, `valign`, `height`, `heading`,
`title_size`, `scroll_hint`, `bleed` and `behind_navbar` can also be given per
section on the home page or as `block` shortcode parameters; these override the
block's own values:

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

### Full-screen hero

```
---
title: "Hero heading"
eyebrow: "v1.0"
lead: "The image fills the first screen, the text sits at the bottom."
image:
  src: "img/hero.jpg"          # 1920 px wide or more
  alt: ""
  position: "70% 50%"
title_size: 2
height: "screen"
valign: "end"
align: "start"
overlay: 75
overlay_style: "gradient"
scroll_hint: true
bleed: true
behind_navbar: true            # navbar style "modern" only
---
```

Add `1920` to `params.images.srcset_widths`, so large screens get a matching
size instead of the original.

### Notes

* Without an image the block renders as a plain text hero in the page colors.
* Text is white whenever an image is set, independent of the color mode.
* With `params.theme.style = "modern"` the block gets rounded corners and a shadow.
* If the block content page cannot be resolved, nothing is rendered.

--- 

← Previous: [Features Cards](features-cards.md)
Next: [CTA](cta.md) →
