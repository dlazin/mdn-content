---
title: EPUB package spine
short-title: Spine
slug: Related/EPUB/Reference/Package/Spine
page-type: guide
sidebar: epub
---

The `<spine>` element is the third child of `<package>` in an EPUB [package file](/en-US/docs/Related/EPUB/Reference/Package), placed after the [metadata](/en-US/docs/Related/EPUB/Reference/Package/Metadata) and [manifest](/en-US/docs/Related/EPUB/Reference/Package/Manifest). It sets the book's default reading order using an ordered list of `<itemref>` elements that point to content documents in the manifest.

While the [manifest](/en-US/docs/Related/EPUB/Reference/Package/Manifest) lists every file in the EPUB in any order, the spine lists only the viewable content documents (XHTML or SVG) in the sequence a reader encounters them when turning pages from start to finish.

## Spine vs. navigation

Because both list parts of the book in order, it is easy to confuse the spine with the [navigation document](/en-US/docs/Related/EPUB/Reference/Navigation):

- The spine tells the reading system which file to open first and which file comes next when the reader turns past the end of a chapter. Every content document reachable by links or navigation—including a cover page, copyright page, dedication, or standalone notes file—must appear in the spine.
- The navigation document provides the reader-facing [table of contents](/en-US/docs/Related/EPUB/Reference/Navigation/TOC). One XHTML file in the spine can contain multiple subheadings linked separately in the table of contents, and minor frontmatter files in the spine (such as a half-title or copyright page) can be omitted from the table of contents.

## Attributes

`<spine>` accepts three optional attributes:

- `id`
  - : An XML identifier for the `<spine>` element.
- `page-progression-direction`
  - : Sets the global direction in which pages advance across the book:
    - `ltr`: Left-to-right (used for English and most left-to-right scripts).
    - `rtl`: Right-to-left (used for Arabic, Hebrew, and vertically typeset Japanese or Chinese books).
    - `default`: Default when omitted; lets the reading system choose page progression automatically.
- `toc`
  - : Outdated EPUB 2 attribute referencing the manifest `id` of an NCX (Navigation Control file for XML) file (`application/x-dtbncx+xml`). Optional in EPUB 3 and used only for backward compatibility with older EPUB 2 devices.

## `<itemref>` element

The spine contains one or more self-closing `<itemref>` elements:

```xml
<itemref idref="chapter-1" />
```

Each `<itemref>` element accepts the following attributes:

- `idref`
  - : Required. Matches the `id` of an item in the [manifest](/en-US/docs/Related/EPUB/Reference/Package/Manifest). Each manifest `id` can be referenced at most once in the spine.

    The referenced item must be an EPUB content document (`application/xhtml+xml` or `image/svg+xml`, or another format with a manifest `fallback` chain resolving to one). Stylesheets, fonts, and raster images cannot be placed directly in the spine without fallbacks; to show a JPEG cover at the start of the book, wrap it in an XHTML or SVG cover document and reference that document in the spine.
- `linear`
  - : Optional (`yes` or `no`; defaults to `yes`). At least one item in the spine must be linear.
    - `yes`: Part of the normal page-turning sequence.
    - `no`: Marks supplementary material—such as an answer key or standalone endnotes file—meant to be opened from a hyperlink rather than during sequential page turns. You must provide links (in content or navigation) to every `linear="no"` document, and placing `linear="no"` items at the end of the spine is recommended because some reading systems ignore `linear="no"` and include them in normal page turns.
- `properties`
  - : Optional. Space-separated spine property tokens controlling layout and spread placement for an item. Use `page-spread-left`, `page-spread-right`, or `rendition:page-spread-center` to position pre-paginated (fixed-layout) documents in synthetic two-page spreads, or `rendition:layout-pre-paginated` and `rendition:layout-reflowable` to override the publication's global layout on a specific item. In EPUB 3.4, spread placement properties apply only to pre-paginated documents, not reflowable chapters.
- `id`
  - : Optional XML identifier for the `<itemref>` element.

## Examples

### Minimal spine

This example sequences four XHTML content documents from the manifest while omitting the navigation document and stylesheet from the reading order:

```xml
<manifest>
  <item id="nav" href="nav.xhtml" media-type="application/xhtml+xml" properties="nav" />
  <item id="css" href="styles/main.css" media-type="text/css" />
  <item id="cover-page" href="text/cover.xhtml" media-type="application/xhtml+xml" />
  <item id="frontmatter" href="text/frontmatter.xhtml" media-type="application/xhtml+xml" />
  <item id="ch1" href="text/chapter-1.xhtml" media-type="application/xhtml+xml" />
  <item id="ch2" href="text/chapter-2.xhtml" media-type="application/xhtml+xml" />
</manifest>
<spine>
  <itemref idref="cover-page" />
  <itemref idref="frontmatter" />
  <itemref idref="ch1" />
  <itemref idref="ch2" />
</spine>
```

### Spine with page progression, a pre-paginated spread, and non-linear endnotes

This example sets left-to-right page progression, overrides two full-bleed map pages to form a pre-paginated two-page spread inside a reflowable book, and marks standalone endnotes as `linear="no"`:

```xml
<spine page-progression-direction="ltr">
  <itemref idref="cover-page" />
  <itemref idref="title-page" />
  <itemref idref="copyright" />
  <itemref idref="map-left" properties="rendition:layout-pre-paginated page-spread-left" />
  <itemref idref="map-right" properties="rendition:layout-pre-paginated page-spread-right" />
  <itemref idref="ch1" />
  <itemref idref="ch2" />
  <itemref idref="endnotes" linear="no" />
</spine>
```

## Specifications

- [EPUB 3.4: The `spine` element](https://www.w3.org/TR/epub/#sec-spine-elem)
- [EPUB 3.4: The `itemref` element](https://www.w3.org/TR/epub/#sec-itemref-elem)
- [EPUB 3.4: Spine properties vocabulary](https://www.w3.org/TR/epub/#app-itemref-properties-vocab)
