← [Main README](../README.md) ·
[Configuration](configuration.md) ·
[Layout & Sidebars](layout-and-sidebars.md) ·
[Footer & Subfooter](footer-and-subfooter.md) ·
[Content Blocks](blocks/README.md) ·
[Content Lists](content-lists.md) ·
[Typography](typography.md) ·
[Image Processing](images.md) ·
[Analytics](analytics.md) ·
[Menus & Taxonomies](menus-and-taxonomies.md) ·
[Migration](migration-from-tikva.md)


## Typography

Felmdrav allows fine-grained font configuration for different parts of the site.
All typography-related options are grouped under the `[params.fonts]` section.

Fonts can be defined independently for the following areas:

* header title
* header subtitle
* navigation bar
* body text
* headlines (h1–h6)

System fonts, [local font files](#local-fonts) and Google Fonts are supported.

### Header Title

* `header_title`
  Font family used for the site title in the header.
  Any valid CSS `font-family` value can be used.

* `header_title_googlefont`
  Set to `true` if the selected font is a Google Font.
  If enabled, the font will be loaded automatically.

* `header_title_variant`
  Font weight or variant (for example `regular`, `600`, `800`).
  Availability depends on the selected font.


### Header Subtitle

* `header_subtitle`
  Font family used for the subtitle.

* `header_subtitle_googlefont`
  Enable Google Font loading for the subtitle font.

* `header_subtitle_variant`
  Font weight or variant for the subtitle.


### Navigation Bar

* `navbar`
  Font family used for navigation items.

* `navbar_googlefont`
  Enable Google Font loading for the navigation font.

* `navbar_variant`
  Font weight or variant for the navigation font.

* `navbar_size`
  Font size for navigation items.

### Body Text

* `body`
  Font family used for main content text.

* `body_googlefont`
  Enable Google Font loading for the body font.

* `body_variant`
  Font weight or variant for body text.

* `body_size`
  Font size for body text.

### Headlines (h1–h6)

* `headline`
  Font family used for headlines.

* `headline_googlefont`
  Enable Google Font loading for the headline font.

* `headline_variant`
  Font weight or variant for headlines.

* `headline_base_size`
  Base font size used to calculate the sizes of h1–h6.
  The actual sizes are derived using the same scaling factors as the CSS
  framework.
  Set this value to `0` to use the theme default.

### Local Fonts

Font files can be delivered by the site itself, without requests to Google or
any other server. Put the `woff2` files into `static/` or `assets/`, add one
`[[params.fonts.local]]` entry per file and use the family name in the options
above:

```toml
[params.fonts]
headline = '"Cinzel Decorative", serif'
headline_googlefont = false

[[params.fonts.local]]
family = "Cinzel Decorative"
src = "fonts/cinzel-decorative/cinzel-decorative-latin-700-normal.woff2"
weight = 700
preload = true
```

* `family`, `src`
  Family name and path of the file below `static/` or `assets/`. Required.
* `weight`
  Font weight, or a range for variable fonts (`"100 900"`). Default `400`.
* `style`
  `normal` (default) or `italic`.
* `unicode_range`
  For files that contain only some of the characters (e.g. separate files for
  Latin and extended Latin). The browser then loads only the files it needs.
* `preload`
  `true` loads the file early. Use it only for the one file that is visible
  first. Default `false`.

Until a font is loaded, the browser shows the next font of the list
(`font-display: swap`). Only `woff2` is supported; other files are ignored with
a build warning. Keep the font's license file next to the font files.

--- 

← Previous: [Content Lists](content-lists.md)
Next: [Image Processing](images.md) →
