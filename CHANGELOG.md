# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


**Note on project history**

Felmdrav is a **new theme**, developed as a **successor to the now deprecated Tikva theme**.

While this changelog contains the historical change log of Tikva for reference,
Felmdrav should be considered a **fresh start** in terms of architecture, layout system, and supported Hugo versions.

The initial motivation for this rewrite was the migration from **Bootstrap 4 to Bootstrap 5**, which enabled a broader cleanup and redesign of the theme.
Key differences include:

* migration to **Bootstrap 5**
* adoption of Hugo’s **new template and directory structure**
* a redesigned, **block-based page composition system**
* removal of legacy dependencies and concepts from Tikva

For a detailed description of Felmdrav’s architecture and usage, please refer to the README.

All **future changes specific to Felmdrav** will continue to be documented in this file.

## Unreleased

### Added

- Subfooter: new option `params.theme.subfooter.align` (`start`, `center`, `end`) for the text alignment. Default is `start`, as before.

### Fixed

- Navbar style `modern`: the link of the current page was not recognizable; the other links are now more muted, as in `fixed-top`.
- Navbar, all styles: the current page is now also marked in dropdown menus, both the entry and its parent, even if the menu entries only have a `url`. Links to the current page get `aria-current="page"`.

## 0.5.0 - 2026-12-20

### Added

- Block fields `bg` (Bootstrap color name), `bg_gradient` and `bleed` for background bands from edge to edge, in the block's front matter, per section or as shortcode parameters. `bleed` lets `hero-full` and `cta` fill the whole width. Without them the output is unchanged. Docs in `docs/blocks/README.md`, examples on the home page of the exampleSite.
- Partial `helpers/render-block.html`: single place that renders a block, used by `home.sections` and the `block` shortcode.
- Block `hero-full`: `height: screen` (visible screen minus the navbar), `height: image` (as high as the image at full width, at most the screen; text below the image on phones and tablets in portrait format), `valign`, `overlay_style: gradient`, `eyebrow`, `title_size`, `scroll_hint` (arrow to the content below), `behind_navbar` (image starts behind the `modern` navbar) and `image.position`. With `bleed` the image is loaded for the full screen width. Without them the output is unchanged. i18n key `scrollDown` (en, de). Docs in `docs/blocks/hero-full.md`, example on the home page of the exampleSite.
- `params.navbar.height`: height of the navbar for the new `hero-full` options and for jumps to anchors with the navbar style `modern`.
- `params.theme.view_transitions` (default `false`): pages cross-fade, CSS only; the `modern` navbar stays in place.
- `params.theme.reveal` (default `false`) and block field `reveal` (`fade`, `fade-up`): blocks appear when scrolled into view. Everything stays visible without JavaScript, with reduced motion and in print.

### Changed

- Style `modern`: evenly distributed line breaks in `h1`–`h3` and `.lead` (`text-wrap: balance`).
- `#main` clips content that is wider than the page (`overflow-x: clip`), needed for the bands.

## 0.4.0 - 2026-12-19

### Added

- Block `hero-full`: full-width hero with background image (WebP and `srcset` via the image helpers), darkening overlay (`overlay` 0/25/50/75 as `bg-opacity-*`), text and buttons on top; fields `title`, `lead`, `buttons`, `image`, `overlay`, `align`, `height` (`sm`, `md`, `lg`, `full`), `heading`. Bootstrap classes only. Docs in `docs/blocks/hero-full.md`, example in the exampleSite.
- Block `cta`: call-to-action band with `title`, `text` (Markdown), `buttons`, `style` (Bootstrap background class, default `text-bg-primary`), `align`, `rounded`, `heading`. Bootstrap classes only. Docs in `docs/blocks/cta.md`, example in the exampleSite.
- Block `gallery`: grid of images (`items` with `src`, `alt`, `caption`; `columns` 1-6, default 3; optional `ratio` `1x1`/`4x3`/`16x9`/`21x9` or `none`; `heading`) with captions as `<figcaption>`. A click opens a Bootstrap modal with a carousel at the clicked image (arrow keys, swipe, `Esc`); without JavaScript each thumbnail links to the large image. Thumbnails always come in several widths (`srcset`), converted when `params.images.format` is set. Unique IDs per page and block, so several galleries work on one page. i18n keys `gallery`, `galleryOpen`, `galleryClose`, `galleryPrevious`, `galleryNext` (en, de); style keys `gallery.section` and `gallery.thumb` in `helpers/style.html`. Docs in `docs/blocks/gallery.md`, example in the exampleSite (`content/blocks/gallery-a`, small sample JPEGs, on the home page).
- Block `stats`: row of large numbers with labels and optional Bootstrap Icons (`items` with `value`, `label`, `icon`; `columns` 1-6, default number of items up to 4; `heading`; `rounded`/`shadow`). Docs in `docs/blocks/stats.md`, example in the exampleSite.
- Block `steps`: numbered steps as a Bootstrap numbered list group (`items` with `title`, `text` as Markdown, optional `image` and `alt`; `heading`; `rounded`/`shadow`). Docs in `docs/blocks/steps.md`, example in the exampleSite.
- Block `faq`: questions and answers as a Bootstrap accordion (`items` with `question`, `answer` as Markdown; `open_first`, `always_open`, `flush`, `heading`; questions use the next heading level). IDs unique per page and block, so several FAQ blocks work on one page. Docs in `docs/blocks/faq.md`, example in the exampleSite.
- Style keys `stats.section`, `stats.item`, `steps.section`, `steps.list`, `faq.section` in `helpers/style.html`.
- Style key `single.header` in `helpers/style.html`: space below the title of single pages; `classic` keeps `mb-3`, `modern` uses `mb-4`.
- Bootswatch variant `boot26` (`params.theme.bootstrap_theme = "boot26"`): neutral base with an indigo accent, rounder corners, softer shadows, larger type, lighter accent in dark mode, system fonts only (no web fonts). Selectable in the theme switcher of the exampleSite.
- exampleSite: Bootswatch variant `versa` is now selectable in the theme switcher.
- Navbar style `modern` (`params.navbar.style = "modern"`, partial `header_modern.html`): sticky, translucent bar with centered menu that follows color mode and Bootswatch variant; optional floating pill (`params.navbar.float`) and call-to-action button (`params.navbar.cta` with `text`, `url` or `ref`, `style`, `pill`; also per language). The text color is derived from the page background, so links stay readable in all Bootswatch variants. Default stays `fixed-top`.
- Local fonts: `[[params.fonts.local]]` entries (`family`, `src`, `weight`, `style`, `unicode_range`, `preload`) write `@font-face` rules for `woff2` files in `static/` or `assets/` (partial `fonts.html`).
- Style `modern`: tighter line height for block titles, light lead text, more space in `hero-split` and `cta`, smaller titles and padding in `features-cards` so that long words fit, and no horizontal overflow of `hero-split` on small screens.
- `helpers/image-data.html`: optional parameter `always` (default `false`, other call sites unchanged) to make `srcset` sizes without `params.images.format`, in the image's own format.
- Partial `helpers/buttons.html`: button row for blocks (same button fields as `hero-split`), used by `hero-full` and `cta`.
- Option `params.theme.style`: `"classic"` (default, unchanged look) or `"modern"` (rounder corners, soft shadows, more space between blocks, navbar with a light shadow, footer with a top border, linked cards lift on hover unless reduced motion is preferred). Built from Bootstrap utility classes only; Bootstrap's CSS variables are not changed, so radius and shadow sizes, buttons and form controls stay those of the Bootstrap/Bootswatch theme. The theme sets `data-fd-style` on `<html>`. Block, navbar and footer templates get their spacing, rounding and shadow classes from the new partial `helpers/style.html`; for `classic` it returns exactly the previous classes.
- Option `params.theme.color_mode` (`"light"`, `"dark"`, `"auto"`; default not set, pages unchanged): sets Bootstrap's `data-bs-theme` on `<html>`. `auto` follows `prefers-color-scheme` via a small script in the `<head>` before the stylesheets (partial `color_mode.html`, Bootstrap's color mode pattern, `localStorage` access in `try/catch`), so there is no flash.
- Option `params.navbar.color_mode_toggle` (default `false`): light/dark/auto dropdown in the navbar before the language switcher (partial `color_mode_toggle.html`, Bootstrap Icons, `aria-label`, `aria-pressed`). i18n keys `colorMode`, `colorModeLight`, `colorModeDark`, `colorModeAuto` (en, de). Settings are read in `helpers/color-mode.html`.
- Docs: which fixed colors stay the same in dark mode, and how the Bootswatch variants look in dark mode.
- Block fields `rounded` (`false`/`0`, `1`-`5`, `true`, `pill`, `circle`) and `shadow` (`false`, `sm`, `true`, `lg`) for `hero-split`, `hero-centered`, `hero-full`, `cta`, `features-cards`, `featured-posts`, `gallery`, `features-icons` and `features-hanging-icons`: replace the style's `rounded-*`/`shadow-*` classes of the block's image, card, band or icon. Settable in the block's front matter, per section or as `block` shortcode parameters. New partial `helpers/decor.html`. Without them, output is unchanged. `cta`'s existing `rounded: true/false` keeps working.
- Option `params.theme.css_vars`: map of CSS variables written into the `<head>` (only if set), e.g. `"--bs-border-radius" = "1rem"`.
- Partial `header.html`: picks the navbar variant (was part of `baseof.html`), so sites can override the whole header in one place.
- exampleSite: panel at the bottom of every page to switch Bootswatch theme and navbar variant live (header with image, fixed top, modern bar, modern floating); it replaces the theme picker in the navbar and slides in on the first page of a visit. The choice applies to all pages and can be shared as a link (`?navbar=modern&theme=boot26`). The light/dark toggle and the call-to-action button are enabled, and jQuery is no longer used.

### Changed

- Post titles in lists use the heading color of the Bootstrap/Bootswatch theme (class `text-reset`) instead of `link-body-emphasis`: dark gray instead of black with default Bootstrap, and no fade on hover.
- exampleSite: the page "Components" no longer sets its own navbar style; use the panel instead.

### Fixed

- The documented font options `body`, `navbar` and `headline` in `params.fonts` (with `*_size`, `headline_base_size`, `*_googlefont`, `*_variant`) had no effect since the move to Bootstrap 5. They work again. Sites that still have old values there will see them applied. The exampleSite no longer sets `headline`, so it looks as before.
- Dark Bootswatch variants (darkly, cyborg, slate, solar, superhero, vapor, quartz) in light mode: post titles in lists and the numbers of the `stats` block were black on dark; they now use the heading and text color of the variant. Footer, subfooter, sidebars and `stats` items (style `modern`) had light text on light gray; they now get a shade of the page background (class `fd-surface`). Backgrounds set in the configuration and all other variants are unchanged.

## 0.3.0 - 2026-12-19

### Added

- Language switcher for multilingual sites (`language_switcher.html`), shown in the right navbar slot as a Bootstrap dropdown (globe icon and current language, list of all languages, current one marked). Links to the translated page or that language's home page. Can be disabled with `params.navbar.language_switcher = false`; single-language sites are unchanged.
- `<link rel="alternate" hreflang="…">` tags in the head for translated pages.
- Option `params.theme.bootswatch_remote_fonts = false` to strip Google Fonts `@import`s from Bootswatch variants (privacy). Default keeps the previous behavior.
- i18n key `languageSwitcher` (en, de).
- Images in content blocks and Markdown can come from the site's `assets/` folder (global resources), in addition to page resources and `static/`. Lookup order: page resource, `assets/`, value as given. Only used images are published; with `extended_rendering = true` they support the same processing options as page resources. The lookup lives in the reusable partial `helpers/image-url.html` and replaces five duplicated code paths in the block templates.
- Option `params.language_redirect = true`: on multilingual sites the page at `/` picks the home page by browser language (small JavaScript, links and delayed redirect without JavaScript, `hreflang` incl. `x-default`). Default keeps Hugo's standard redirect (`layouts/alias.html` reproduces it exactly).
- Option `params.post.table_class` (render hook `_markup/render-table.html`): Bootstrap classes for Markdown tables, wrapped in `.table-responsive`. Default empty, tables look as before.
- Block `hero-split`: optional fields `heading` (`h1` default, or `h2`–`h6` for use further down a page), `position` (`end` default, `start` puts the image on the left) and `tags` (badges below the title). `heading` and `position` can also be set per section or `block` shortcode call. The Markdown content of the block bundle is rendered below the lead.
- Option `params.images.format` (e.g. `"webp"`), with `quality` and `srcset_widths`: raster images from page resources and `assets/` (JPEG, PNG, WebP, TIFF, BMP) are converted for the web. `<img>` tags in `hero-split`, `hero-centered` and Markdown get `srcset`, `sizes`, `width` and `height` (default widths 640, 960, 1280 plus the original, never upscaled). CSS backgrounds (`features-cards`) and featured posts get one converted image. Extended rendering converts its result as the last step. The original file is no longer published. New partial `helpers/image-data.html`; `helpers/image-url.html` uses it and accepts an optional `width`. Default empty, images are delivered as before.
- Empty hook partials `hooks/home-content-bottom.html` and `hooks/single-content-bottom.html`, included at the bottom of the home page and single pages; override them in a site to add content there.

### Changed

- Minimum Hugo version is now 0.158.0 (`.Language.Label`, `.Language.Locale` and `.Site.Language.Locale`). The extended edition is no longer required (`module.hugoVersion.extended = false`); WebP output works with the standard edition.
- More space above headings in page content (`.content > h2` … `h6`), so headings no longer stick to the paragraph above.
- The theme no longer loads jQuery and `js/functions.js` in the head. jQuery is still shipped in `static/js/` and included by the exampleSite (used by its theme switcher box); sites that rely on jQuery need to include it themselves.
- exampleSite: `locale` instead of the deprecated `languageCode`; `security.allowContent` allows `text/html` and `text/markdown`.
- GitHub Actions for the demo site upgraded to v5.
- Line endings normalized to LF (`.gitattributes`, `.editorconfig`).

### Fixed

- `<html lang>` uses `.Site.Language.Locale` instead of the deprecated `.Site.LanguageCode`.
- Links to the home page (navbar brand, header) use `.Site.Home.RelPermalink` instead of `.Site.BaseURL`, so multilingual sites link to the home page of the current language.
- Favicon, header image, brand image, background image and the Bootstrap JS use `relURL` instead of concatenating `.Site.BaseURL`.
- Markdown images in the default (non-extended) rendering get `img-fluid`, so large images no longer overflow the page.
- Nested header parameters (`header`, `header.type`, `header.colors`, `header.backdrop`, `header.text_shadow`) default to empty maps, so a minimal configuration builds.

### Removed

- Unused legacy Bootswatch files in `static/css/bootswatch/` (Tikva leftovers). The theme only uses the variants in `assets/css/bootswatch/`. Sites that linked one of the old files directly need to switch to `params.theme.bootstrap_theme`.
- `static/js/functions.js` (obsolete JavaScript functions).

## 0.1.0 - 2025-12-xx - Initial Felmdrav release (Tikva-based rewrite)

### Changed

- Remove Font Awesome, replaced by Bootstrap Icons
- Migration to new Hugo template structure
- Use Hugo Pipes

---

**The versions below belong to Tikva**, the predecessor of Felmdrav, and have their own numbering.

## 0.4.0 - 2023-02-16

### Changed / New

- Include image render hook from [hugo-theme-bootstrap](https://github.com/razonyang/hugo-theme-bootstrap) by Razon Yang. This fixes https://github.com/geschke/hugo-tikva/issues/10 in a backward compatible way. The new behavior can be enabled by the new config option `extendedRendering` in the `[params.images]` section. Please note the comments in the config.toml file of the `exampleSite` folder.

## 0.3.2 - 2022-07-01

### Changed

- Move to Google Analytics v4 (gtag.js) internal template

## 0.3.1 - 2020-12-20

### Changed

- Fix: Remove navigation bar code if main menu doesn't exist

## 0.3.0 - 2020-12-20

### Changed

- Header image handling backported from Azbalac WordPress theme, now the header image loads with picture element, removed JavaScript code to load header image
- Cleanup of JavaScript code due to header image settings
- width and height options in the section `[params.theme.header]` are not used anymore, you can just delete them

### Added

- New option to move title and subtitle above the header image (if it is placed on the header image) on small displays. Previously this was done automatically, now the behavior can be customized. See option `moveTitle` in the `[params.theme.header]` section in config.toml of `exampleSite` folder.

## 0.2.8 - 2020-06-10

### Changed

- Fix: https://github.com/geschke/hugo-tikva/issues/6 (Switch to UMD version of popper.js)

## 0.2.7 - 2020-05-31

### Changed

- Fix: https://github.com/gohugoio/hugoThemes/issues/858 (Broken Themes on the Hugo Showcase)

## 0.2.6 - 2020-02-20

### Changed

- Bootswatch and modified themes update
- jQuery, Bootstrap, popper.js update

## 0.2.5 - 2019-08-28

### Changed

- Fix due to https://github.com/gohugoio/hugoThemes/issues/682 (Demos with empty homepage and/or wrong posts list) - hopefully
- Section content hints added to README.md

### Added

- Example content in sidebar, footer and subfooter will be shown as default when the section content folders are missing. The example content comes from the config.toml file, so just delete these lines or deactivate the section concerned.

## 0.2.4 - 2019-07-26

### Changed

- Moved from .URL to .RelPermalink in the navigation template due to Page's deprecation warning

## 0.2.3 - 2019-02-13

### Changed

- Migrated to new Bootstrap version 4.3.0. Unfortunately Bootswatch was still at version 4.2.1, but compilation worked with only one issue, which could be fixed. So it seems to be usable.

## 0.2.2 - 2018-12-17

### Added

- New (placeholder) partial to add CSS or JavaScript files in the head section. If you want to integrate additional CSS or JavaScript files, you can use the static files folder. To include some files, place a file "head_includes.html" into your site's folder "layouts/partials/" and add the necessary HTML code. An example is included in the `exampleSite` folder (see [head_includes.html](https://github.com/geschke/hugo-tikva/blob/master/exampleSite/layouts/partials/head_includes.html) ).

## 0.2.1 - 2018-12-17

### Changed

- Update to new Yandex.Metrica code snippet
- Show start and end HTML comments of Yandex.Metrica and Matomo snippet (again)

## 0.2 - 2018-11-22

### Added

- This CHANGELOG file and version numbering
- New partial "subfooter_item.html". The behavior of subfooter is now similar to footer and sidebar. As default, only the .Content of the subfooter file(s) will be displayed.

### Changed

- Handling of footer, subfooter and sidebar folders. The concept of getting footer, subfooter and sidebar content from regular markdown files makes content generation comfortable, but has the disadvantage that Hugo creates all folders which are placed in the main `content` folder. To prevent this, page bundles can be declared as *headless*, i.e. the bundle will not be published. See https://gohugo.io/content-management/page-bundles/#headless-bundle . To make clear the difference to the previous version a backward incompatible modification has been added. The folders `footer`, `subfooter` and `sidebar` have to be created in the folder `content/sections/`. If you have already used these folders, just create a new directory with the name `sections` into your content directory and move `footer`, `subfooter` and `sidebar` into this new folder.  To make the folders *headless*, add a file `index.md` into these directories with the following content:
```
---
headless: true
---
```
You'll find an example in the `exampleSite` project.

- min_version in theme.toml bumped to 0.48

## 0.1 - 2018-11-21

- First release
