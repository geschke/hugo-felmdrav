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


## Block: `hero-split`

Two-column hero block with text and optional buttons on one side and an optional image on the other (right by default). With a smaller `heading` it also works as an image-and-text row further down a page.

![Hero Split Example](images/screenshot_hero_split.png)


### Usage

* Home page: `type: hero-split`, `content: blocks/<name>`
* Markdown: `{{< block type="hero-split" content="blocks/<name>" >}}`

### Block Content (`content/blocks/<name>/index.md`)

The hero block is configured via front matter only.

**Fields:**

* **title**
  Main heading of the hero block (page title). Rendered as `<h1>`. *(optional)*

* **lead**
  Short descriptive text displayed below the title. Rendered as a Bootstrap `lead` paragraph. *(optional)*

* **buttons**
  Optional list of call-to-action buttons.

  Each button defines:

  * `text` – button label
  * `ref` or `url` – internal reference or external link
  * `style` – Bootstrap button style (default: `primary`)

* **image**
  Optional image shown in the right column.

  Fields:

  * `src` – image filename, relative path, or URL
  * `alt` – alternative text used for accessibility and SEO *(optional)*

  `src` is looked up as a page resource of the block content page, then in the
  site's `assets/` folder, otherwise used as a regular path or URL
  (see [Image Processing](../images.md#where-images-are-looked-up)).

* **heading**
  HTML element for the title: `h1` (default, large display heading) or `h2` … `h6`.
  Use `h2`/`h3` when the block is placed further down a page, e.g. via the
  `block` shortcode. *(optional)*

* **position**
  `end` (default): image on the right. `start`: image on the left (from the `lg`
  breakpoint on; on small screens the image always comes after the text). *(optional)*

* **tags**
  List of short labels shown as badges below the title. *(optional)*

* **Markdown content**
  The body of the block's `index.md` (below the front matter) is rendered below
  the lead, so longer text, lists or links are possible. *(optional)*

`heading` and `position` can also be given per section on the home page or as
parameters of the `block` shortcode; these override the block's own values:

```md
{{< block type="hero-split" content="blocks/ruin" position="start" >}}
```

### Rounding and Shadow

`rounded` and `shadow` set the corners and the shadow of the image, in the
block's front matter, per section or as `block` shortcode parameters
(e.g. `rounded="0"`, `shadow="lg"`). Without them the style's defaults apply.
Values: see [Rounding and shadows](README.md#rounding-and-shadows).

### Example

```
---
title: "Welcome to Felmdrav"
lead: "A minimal, block-based Hugo theme."
buttons:
  - text: "Get started"
    ref: "posts"
    style: "primary"
  - text: "GitHub"
    url: "https://github.com/geschke/hugo-felmdrav"
    style: "outline-secondary"
image:
  src: "hero.png"
  alt: "Abstract hero image"
---
```

### Notes

* If no image is defined, the layout collapses to text-only.
* If the block content page cannot be resolved, nothing is rendered.

--- 

← Previous: [Featured Posts](featured-posts.md)
Next: [Hero Centered](hero-centered.md) →
