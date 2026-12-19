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


## Block: `gallery`

Grid of thumbnails with captions. A click on an image opens an enlarged view:
a Bootstrap modal with a carousel, starting at the clicked image. Both
components are part of the theme's `bootstrap.bundle.min.js`, no extra
library is loaded.


### Usage

* Home page: `type: gallery`, `content: blocks/<name>`
* Markdown: `{{< block type="gallery" content="blocks/<name>" >}}`

### Block Content (`content/blocks/<name>/index.md`)

**Fields:**

* **title**
  Heading above the grid. Also used as the (visible) title of the enlarged
  view; without it, the view is titled "Gallery" (i18n key `gallery`).
  *(optional)*

* **items**
  List of images:
  * **src**: image file. Looked up like all block images: resource of the
    block bundle, then `assets/`, then the path as given (see
    [Images](../images.md)). Items without `src` are skipped.
  * **alt**: alternative text. Recommended: it is also the name of the link
    that opens the image. Without it, the link is labelled "Open image 1",
    "Open image 2" … (i18n key `galleryOpen`).
  * **caption**: caption below the thumbnail and in the enlarged view
    (`<figcaption>`). *(optional)*

* **columns**
  Images per row from the `lg` breakpoint on: `1` to `6`, default `3`.
  Smaller screens show two images per row, phones one.

* **ratio**
  Crop all thumbnails to the same aspect ratio with Bootstrap's `ratio`
  helper: `1x1`, `4x3`, `16x9` or `21x9`. Without it, thumbnails keep their
  own shape. The enlarged view always shows the whole image. `none` switches
  off a ratio set in the block (useful as a section or shortcode parameter).
  *(optional)*

* **heading**
  HTML element for the title: `h2` (default) or `h1`, `h3` … `h6`.

The Markdown body of the block's `index.md` is shown between the title and
the grid.

`columns`, `ratio` and `heading` can also be given per section on the home
page or as `block` shortcode parameters:

```md
{{< block type="gallery" content="blocks/screenshots" columns="4" ratio="16x9" >}}
```

### Rounding and Shadow

`rounded` and `shadow` set the corners and the shadow of the thumbnails, in the
block's front matter, per section or as `block` shortcode parameters
(e.g. `rounded="0"`, `shadow="lg"`). Without them the style's defaults apply.
Values: see [Rounding and shadows](README.md#rounding-and-shadows).

### Example

```
---
title: "Gallery"
columns: 3
ratio: "4x3"
items:
  - src: "gallery-1.jpg"
    alt: "Soft white and light blue waves"
    caption: "Waves"
  - src: "gallery-2.jpg"
    alt: "Crossing light beams in white and grey"
    caption: "Light beams"
  - src: "img/screenshots/start.png"   # from assets/
    alt: "Start screen"
---
Click an image to enlarge it.
```

### Images

* Thumbnails are always delivered in several widths (`srcset`,
  `params.images.srcset_widths`, never upscaled), so the grid does not load
  full-size files. Without `params.images.format` they keep their own
  format; with it (e.g. `"webp"`) they are converted.
* The enlarged view uses the same image sizes as `hero-split`: the original
  file without `params.images.format`, converted variants in several widths
  with it. Its images load only when the view is opened (`loading="lazy"`).
* SVG, GIF and files Hugo cannot read (e.g. a JPEG named `.png`) are used as
  they are.

### Keyboard, screen readers, no JavaScript

* Each thumbnail is a link to the large image. Without JavaScript (or if
  Bootstrap's script is missing) the link simply opens the image file.
* In the enlarged view: arrow keys move between images, `Esc` closes, focus
  stays inside the view while it is open and returns afterwards (Bootstrap
  modal). Swiping works on touch screens.
* Previous/next buttons and the close button have text labels for screen
  readers (i18n keys `galleryPrevious`, `galleryNext`, `galleryClose`).
  Each image in the view shows its caption and its position, e.g. "Waves · 3/6".
* IDs are derived from the page, the block and the section parameters, so
  several galleries can be used on one page.

### Notes

* The enlarged view is always dark (`data-bs-theme="dark"`), independent of
  the site's color mode, so images stand out.
* With `params.theme.style = "modern"` thumbnails get larger corners and a
  soft shadow, and the block gets more space around it.
* If the block content page cannot be resolved or has no images, nothing is
  rendered. An unknown `ratio` value gives a build warning and is ignored.

--- 

← Previous: [CTA](cta.md)
Next: [Stats](stats.md) →
