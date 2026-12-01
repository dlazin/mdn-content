---
title: EPUB container.xml file
short-title: container.xml
slug: Related/EPUB/Reference/Structure/container.xml
page-type: guide
sidebar: epub
---

Every EPUB archive must include a `container.xml` file inside its root [`META-INF`](/en-US/docs/Related/EPUB/Reference/Structure/META-INF) directory. It tells reading systems where to find the book's [package file](/en-US/docs/Related/EPUB/Reference/Package).

Like other files in `META-INF`, `container.xml` must not be encrypted or listed in the [manifest](/en-US/docs/Related/EPUB/Reference/Package/Manifest).

## Structure

`container.xml` has the same structure in almost all EPUBs, changing only the value of `full-path`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<container xmlns="urn:oasis:names:tc:opendocument:xmlns:container" version="1.0">
  <rootfiles>
    <rootfile full-path="EPUB/package.opf" media-type="application/oebps-package+xml" />
  </rootfiles>
</container>
```

## Elements and attributes

All standard elements in `container.xml` belong to the `urn:oasis:names:tc:opendocument:xmlns:container` namespace:

- `<container>`
  - : Required root element. Must declare `xmlns="urn:oasis:names:tc:opendocument:xmlns:container"` and `version="1.0"`.
- `<rootfiles>`
  - : Required first child of `<container>` that wraps one or more `<rootfile>` elements.
- `<rootfile>`
  - : Empty element identifying a [package file](/en-US/docs/Related/EPUB/Reference/Package) in the archive. Although multiple `<rootfile>` elements are allowed for multi-rendition books (where each package file conforms to the same version of EPUB), nearly all EPUBs have only one, and reading systems are only required to use the first `<rootfile>` as the default rendition. Requires two attributes:
    - `full-path`
      - : Path to the package file relative to the root of the EPUB archive (not relative to `META-INF`), such as `EPUB/package.opf`, `OEBPS/content.opf`, or `OPS/package.opf`. See [Relative paths across an EPUB](/en-US/docs/Related/EPUB/Reference/Structure/Content#relative_paths_across_an_epub).
    - `media-type`
      - : Must be `application/oebps-package+xml`.

## Specifications

- [EPUB 3.3: Container file (`container.xml`)](https://www.w3.org/TR/epub-33/#sec-container-metainf-container.xml)
- [EPUB Reading Systems 3.3: Container file (`container.xml`)](https://www.w3.org/TR/epub-rs-33/#sec-container-metainf-container.xml)
