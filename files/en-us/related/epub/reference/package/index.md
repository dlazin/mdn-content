---
title: EPUB package file
short-title: Package
slug: Related/EPUB/Reference/Package
page-type: guide
sidebar: epub
---

The package file (also called the package document or OPF (Open Packaging Format) file, usually named `package.opf` or `content.opf`) is the [XML](/en-US/docs/Web/XML/Guides/XML_introduction) file that acts as the central index of an EPUB. It uses the media type `application/oebps-package+xml` and groups three required sections inside a root `<package>` element: [metadata](/en-US/docs/Related/EPUB/Reference/Package/Metadata), [manifest](/en-US/docs/Related/EPUB/Reference/Package/Manifest), and [spine](/en-US/docs/Related/EPUB/Reference/Package/Spine).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<package xmlns="http://www.idpf.org/2007/opf"
         xmlns:dc="http://purl.org/dc/elements/1.1/"
         version="3.0"
         unique-identifier="pub-id"
         xml:lang="en">
  <metadata>
    <dc:identifier id="pub-id">urn:uuid:a1b2c3d4-e5f6-7890-abcd-ef1234567890</dc:identifier>
    <dc:title>Moby-Dick</dc:title>
    <dc:language>en</dc:language>
    <dc:creator>Herman Melville</dc:creator>
    <meta property="dcterms:modified">2023-05-25T12:00:00Z</meta>
  </metadata>

  <manifest>
    <item id="nav" href="nav.xhtml" media-type="application/xhtml+xml" properties="nav" />
    <item id="css" href="styles/main.css" media-type="text/css" />
    <item id="ch1" href="text/chapter-1.xhtml" media-type="application/xhtml+xml" />
    <item id="ch2" href="text/chapter-2.xhtml" media-type="application/xhtml+xml" />
  </manifest>

  <spine>
    <itemref idref="ch1" />
    <itemref idref="ch2" />
  </spine>
</package>
```

Reading systems locate the package file via `<rootfile>` in [`META-INF/container.xml`](/en-US/docs/Related/EPUB/Reference/Structure/container.xml), and relative URLs inside the package file resolve from the folder containing the package file (see [Relative paths across an EPUB](/en-US/docs/Related/EPUB/Reference/Structure/Content#relative_paths_across_an_epub)).

## Root `<package>` attributes

Every package file has a root `<package>` element in the `http://www.idpf.org/2007/opf` XML namespace. Because the metadata section uses Dublin Core (`dc:`) elements, `<package>` (or `<metadata>`) also declares `xmlns:dc="http://purl.org/dc/elements/1.1/"`.

- `xmlns`
  - : Required. Must be `http://www.idpf.org/2007/opf`.
- `version`
  - : Required. Must be `3.0` for all EPUB 3 books, including EPUB 3.2, EPUB 3.3, and EPUB 3.4 (never `3.2`, `3.3`, or `3.4`).
- `unique-identifier`
  - : Required. Matches the `id` attribute of the primary [`<dc:identifier>`](/en-US/docs/Related/EPUB/Reference/Package/Metadata) element inside the metadata. This attribute holds the XML `id` (such as `pub-id`), not the ISBN or UUID string itself.
- `xml:lang`
  - : Optional. A [BCP 47](https://www.rfc-editor.org/info/bcp47) language tag (such as `en`, `fr`, or `ja`) for text strings inside the package file itself, such as `<dc:title>` and `<dc:description>`. This is separate from [`<dc:language>`](/en-US/docs/Related/EPUB/Reference/Package/Metadata), which is required in the metadata to declare the language of the book's content.
- `dir`
  - : Optional. Base text direction (`ltr`, `rtl`, or `auto`; defaults to `auto`) for metadata strings in the package file. Note that EPUB 3.4 marks `dir` in the package file as under-implemented because many reading systems do not apply it in library views.
- `prefix`
  - : Optional. Declares custom vocabulary prefixes for `property`, `properties`, and `rel` attributes as space-separated `prefix: url` pairs:

    ```xml
    <package xmlns="http://www.idpf.org/2007/opf"
             version="3.0"
             unique-identifier="pub-id"
             prefix="foaf: http://xmlns.com/foaf/spec/">
      <!-- metadata, manifest, and spine -->
    </package>
    ```

    EPUB 3.4 reserves `a11y:`, `dcterms:`, `marc:`, `media:`, `onix:`, `rendition:`, and `schema:` automatically in package files, so you do not have to declare them in `prefix` (and should not override their URLs); the legacy `xsd:` prefix is deprecated in EPUB 3.4. However, EPUB 3.4 cautions that older validators and tools may reject undeclared prefixes—especially newer ones like `a11y:`—so declaring them explicitly in `prefix` improves compatibility.
- `id`
  - : Optional XML identifier for the `<package>` element.

## Child elements

Child elements of `<package>` must appear in the following order. Placing `<spine>` before `<manifest>`, or `<manifest>` before `<metadata>`, fails validation.

1. [`<metadata>`](/en-US/docs/Related/EPUB/Reference/Package/Metadata): Required (once). Contains Dublin Core metadata (`<dc:identifier>`, `<dc:title>`, `<dc:language>`, `<dc:creator>`, and others), `<meta>` properties, and `<link>` records.
2. [`<manifest>`](/en-US/docs/Related/EPUB/Reference/Package/Manifest): Required (once). Lists every publication resource using `<item>` elements with `id`, `href`, `media-type`, and optional `properties` (such as `nav` and `cover-image`).
3. [`<spine>`](/en-US/docs/Related/EPUB/Reference/Package/Spine): Required (once). Lists `<itemref>` elements pointing to manifest item IDs in the book's default reading order.
4. `<guide>`: Optional (at most once, outdated). An EPUB 2 list of structural `<reference>` links, replaced in EPUB 3 by [landmarks](/en-US/docs/Related/EPUB/Reference/Navigation/Landmarks). EPUB 3 reading systems ignore `<guide>`.
5. `<bindings>`: Optional (at most once, deprecated). A deprecated EPUB 3.0 element for scripted media handlers. Do not use it in new books.
6. `<collection>`: Optional (zero or more, outdated). Groups related resources into subcollections such as multi-file indexes or previews. EPUB 3.4 classifies `<collection>` as an outdated feature due to minimal reading-system adoption and advises against using it in new books.

## Specifications

- [EPUB 3.4: Package document](https://www.w3.org/TR/epub/#sec-package-doc)
- [EPUB 3.4: The `package` element](https://www.w3.org/TR/epub/#sec-package-elem)
- [EPUB 3.4: Shared attributes](https://www.w3.org/TR/epub/#sec-shared-attrs)
- [EPUB 3.4: Package vocabulary association](https://www.w3.org/TR/epub/#sec-vocab-assoc)
