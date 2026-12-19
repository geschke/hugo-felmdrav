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



## Where images are looked up

Image references in content blocks (`image`, `image.src`, `featured.image.src`)
and in Markdown (`![alt](path)`) are resolved in this order:

1. **Page resource** of the block or page bundle, e.g. `hero.png` next to
   `index.md`.
2. **Global resource in `assets/`**, e.g. `img/screenshots/title.png` for
   `assets/img/screenshots/title.png` (a leading slash is ignored). Only images
   that are actually used get published, and they can be processed by Hugo.
3. **The value as given**: a path to a file in `static/` or an external URL.

Query strings and fragments (e.g. `?width=320`, `#center`) are ignored for the
lookup. With `extended_rendering = true`, images from `assets/` support the same
processing options as page resources.

The lookup is implemented in the partial `helpers/image-url.html`, which custom
blocks can reuse:

```go-html-template
{{ $url := partial "helpers/image-url.html" (dict "page" $block "src" $src) }}
```


## Web formats and responsive images

Large PNG screenshots or photos can be delivered in a smaller web format
without touching the content. Configure under `[params.images]`:

```toml
[params.images]
format = "webp"                    # default "": images are delivered as they are
quality = 85                       # 1-100, default: Hugo's (75)
srcset_widths = [640, 960, 1280]   # default
```

* `format`
  Target format for raster images found as **page resource** or in **`assets/`**
  (JPEG, PNG, WebP, TIFF, BMP). `"webp"` is recommended and works with the
  standard (non-extended) Hugo edition. Images in `static/`, external URLs,
  SVG and GIF stay unchanged, and so do files Hugo cannot read (e.g. a JPEG
  named `.png`). Only the converted files are published, not the original.
* `quality`
  Encoder quality. Lower values give smaller files; with screenshots and
  textures, values below about 80 can blur fine detail.
* `srcset_widths`
  Widths for responsive images. Each width below the original's gets its own
  file, the original size is always added, nothing is upscaled.

Where it applies:

| Place | Output |
|---|---|
| `hero-split`, `hero-centered`, Markdown images | `<img>` with `srcset`, `sizes`, `width`, `height` |
| `features-cards` (CSS background), `featured-posts` | one converted image at the original size |
| `gallery` | thumbnails and enlarged view with `srcset`, `sizes`, `width`, `height` |
| `extended_rendering = true` | the processed image (resize, filters, …) is converted as the last step |

The partial `helpers/image-data.html` returns `src`, `srcset`, `width` and
`height` for custom templates:

```go-html-template
{{ $img := partial "helpers/image-data.html" (dict "page" $block "src" $src) }}
<img src="{{ $img.src }}"{{ with $img.srcset }} srcset="{{ . }}" sizes="100vw"{{ end }} alt="">
```

With `"always" true` the partial makes the `srcset` sizes even without
`params.images.format`, in the image's own format (the original-size entry is
then the original file). The `gallery` block uses this for its thumbnails.

`helpers/image-url.html` accepts an optional `width` and then returns a single
converted image of that width (for CSS backgrounds).


## Markdown images

Plain Markdown images always get the class `img-fluid`, so they never grow wider
than their container.


## Image Processing

Felmdrav can optionally use image processing features from the upstream project
*hugo-theme-bootstrap* (HBS). This allows extended rendering behavior for images
embedded in Markdown content.

Image processing settings are configured under:

```toml
[params.images]
extended_rendering = false
```

* `extended_rendering`
  Enables extended image rendering.
  The backward-compatible default is `false`. Set to `true` to activate the
  extended rendering functions.

If enabled, images may be rendered with additional processing behavior as
documented by HBS. See the upstream documentation for details:

[https://hbs.razonyang.com/v1/en/docs/image-processing/](https://hbs.razonyang.com/v1/en/docs/image-processing/)


## Post Options

Post-related options are configured under:

```toml
[params.post]
image_title_as_caption = false
```

* `image_title_as_caption`
  If enabled, the image title is used as the caption.

Markdown example:

```md
![Image Caption](/image.jpg "This is my image title as caption")
```

When `image_title_as_caption` is set to `true`, the theme uses the image title
string (`"..."`) as the rendered caption.

* `table_class`
  Bootstrap classes for Markdown tables, e.g. `"table table-sm"` or
  `"table table-striped"`. Default: empty, tables are rendered as by Hugo.
  If set, each table is also wrapped in `.table-responsive`, so wide tables
  scroll horizontally on small screens.

```toml
[params.post]
table_class = "table table-sm"
```

--- 

← Previous: [Typography](typography.md)
Next: [Analytics](analytics.md) →
