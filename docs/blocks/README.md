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



## Content Blocks (Page Composition)

Felmdrav uses **content blocks** to build pages from reusable sections. A block is a combination of:

* **content** (data and text), stored as a dedicated content page under `content/blocks/…`
* **structure and styling** (layout markup), implemented as an element template under `layouts/_partials/elements/…`

This separation keeps block content easy to edit (front matter in content files) while the visual layout stays inside the theme.

In practice, blocks are used in two ways:

* as an ordered list of sections in front matter (commonly on the home page)
* inline inside Markdown files via a shortcode (for flexible mixing of blocks and regular text)


### Using Blocks on the Home Page

The home page usually defines blocks in the front matter as a list of sections.
Each section entry selects a block **type** and points to a block **content** page.

Example:

```
home:
  sections:
    - type: hero-split
      content: blocks/hero-a
    - type: features-hanging-icons
      columns: 3
      content: blocks/features-a
    - type: features-cards
      columns: 3
      content: blocks/features-cards-a
```

The order of entries defines the order on the page.

Each section entry consists of:

* **type**
  The block type. This decides which element template is used for rendering.

* **content**
  A path relative to the `content/` directory, pointing to the block content file.

* **optional parameters**
  Additional settings used by certain block types (for example `columns`).


### Using Blocks Inside Markdown Pages

To place blocks between regular Markdown content, use the generic `block` shortcode.
This allows free composition like:

* block
* normal Markdown text
* another block

Example:

```
{{< block type="features-cards" content="blocks/features-cards-a" columns="3" >}}
```

All shortcode parameters (except `type` and `content`) are treated as **section parameters** and made available to the block templates the same way as on the home page.


### Where Block Content Lives

Block content is stored as dedicated content pages, typically under:

* `content/blocks/…`

These block pages usually contain **front matter only** (no body content).
They provide the data the element template renders, such as titles, lists of items, images, links, tags, and similar configuration.

### Where Block Layout Is Defined

Block layout and styling is defined by **element templates** inside the theme:

* `layouts/_partials/elements/<type>.html`

The `type` value selects the element template. For example:

* `type: hero-split`: `layouts/_partials/elements/hero-split.html`
* `type: features-cards`:`layouts/_partials/elements/features-cards.html`

Element templates receive three values:

* **root**: the page that embeds the block (used for navigation helpers like `relref`)
* **section**: the section configuration (type, columns, and other section parameters)
* **block**: the resolved block content page from `content/blocks/…` (including page resources)

This design keeps responsibilities clean:

* **content authors** edit block data under `content/blocks/…`
* **theme/layout authors** implement and style block templates under `layouts/_partials/elements/…`


## Rounding and shadows

Blocks with a visible element (image, card, band, icon square, stats box,
steps list; not `faq`) accept two
optional fields, `rounded` and `shadow`. They can be set in the block's front
matter, per section in `home.sections` or as `block` shortcode parameters; the
section value wins. Without them, the defaults of the active style
(`params.theme.style`) apply.

| Field | Value | Bootstrap class |
|---|---|---|
| `rounded` | `false`, `0` or `none` | `rounded-0` (square) |
| | `1` … `5` | `rounded-1` … `rounded-5` |
| | `true` | the style's default rounding (or `rounded`) |
| | `pill`, `circle` | `rounded-pill`, `rounded-circle` |
| `shadow` | `false` or `none` | `shadow-none` |
| | `sm`, `lg` | `shadow-sm`, `shadow-lg` |
| | `true` | the style's default shadow (or `shadow`) |

```yaml
---
title: "Screenshots"
rounded: 2
shadow: "lg"
---
```

```md
{{< block type="hero-split" content="blocks/intro" rounded="0" shadow="none" >}}
```

The actual radius and shadow sizes are Bootstrap's, as defined by the
Bootstrap or Bootswatch theme. To change them site-wide, set Bootstrap's
variables with `params.theme.css_vars` (see
[Configuration](../configuration.md)), e.g. `"--bs-border-radius-xl" = "1rem"`.
Unknown values give a build warning and are ignored. Templates get these
classes from the partial `helpers/decor.html`.


## Backgrounds and full width

Every block type can be placed on a colored band from edge to edge. This gives
long pages a rhythm. The fields can be set in the block's front matter, per
section in `home.sections` or as `block` shortcode parameters; the section
value wins. Without them nothing changes.

| Field | Value | Result |
|---|---|---|
| `bg` | `body`, `body-secondary`, `body-tertiary` | quiet band, `bg-<name>` |
| | `primary-subtle`, `secondary-subtle`, `success-subtle`, `info-subtle`, `warning-subtle`, `danger-subtle` | tinted band, `bg-<name>` |
| | `primary`, `secondary`, `dark`, `light` | strong band with matching text color, `text-bg-<name>` |
| `bg_gradient` | `true` | adds Bootstrap's `bg-gradient` |
| `bleed` | `true` | `hero-full` and `cta`: the block itself fills the whole width, without rounding and shadow |

```yaml
home:
  sections:
    - type: features-cards
      content: blocks/features-cards-a
      bg: body-tertiary
    - type: cta
      content: blocks/cta-a
      bleed: true
```

```md
{{< block type="stats" content="blocks/stats-a" bg="dark" >}}
```

* A band always goes from edge to edge, the block inside keeps the normal page
  width. `bleed` is not needed for that and has no effect on other block types.
* The band brings its own spacing (`py-5`), the block's outer margins are dropped.
* On pages with a sidebar (or an uneven `grid`) the band stays in its column.
* On `primary`, `secondary` and `dark` the block uses Bootstrap's dark colors
  (`data-bs-theme="dark"`), on `light` the light ones, so muted text and boxes
  fit the band in both color modes.
* `stats` boxes in the style `modern` are `body-tertiary` themselves and
  disappear on a band of the same color.
* Unknown values give a build warning and are ignored.

All blocks are rendered by the partial `helpers/render-block.html`.


## Fade-in on scroll

With `params.theme.reveal = true`, any block can appear when it is scrolled
into view: `reveal: fade` or `reveal: fade-up` (moves up slightly), in the
block's front matter, per section or as a shortcode parameter.

```yaml
    - type: stats
      content: blocks/stats-a
      reveal: fade-up
```

The effect runs once and is short. Blocks visible when the page opens are not
animated. Without JavaScript, with reduced motion and when printing, all blocks
are visible right away. Use it sparingly.


## Blocks Reference

* **[`featured-posts`](featured-posts.md)**
  Displays highlighted articles with manual items and automatic content selection.

* **[`hero-split`](hero-split.md)**
  Two-column hero block with text and optional image.

* **[`hero-centered`](hero-centered.md)**
  Centered hero block with optional buttons and image.

* **[`features-icons`](features-icons.md)**
  Icon-based feature grid.

* **[`features-hanging-icons`](features-hanging-icons.md)**
  Feature list with hanging icons.

* **[`features-cards`](features-cards.md)**
  Card-based feature grid with optional images and links.

* **[`hero-full`](hero-full.md)**
  Full-width hero with background image, overlay and text on top.

* **[`cta`](cta.md)**
  Call-to-action band with title, text and buttons.

* **[`gallery`](gallery.md)**
  Image grid with captions; a click opens an enlarged view (modal with carousel).

* **[`stats`](stats.md)**
  Row of large numbers with labels and optional icons.

* **[`steps`](steps.md)**
  Numbered steps with Markdown text and optional images.

* **[`faq`](faq.md)**
  Questions and answers as an accordion.


--- 



Next: [Featured Posts](featured-posts.md) →


--- 

Main Docs: 

← Previous: [Footer & Subfooter](../footer-and-subfooter.md)
Next: [Content Lists](../content-lists.md) →


