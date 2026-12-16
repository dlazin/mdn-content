---
title: EPUB core media types
short-title: Core media types
slug: Related/EPUB/Reference/Content/Core_media_types
page-type: guide
sidebar: epub
---

Core media types are the standard [MIME media types](/en-US/docs/Web/HTTP/Guides/MIME_types) that EPUB 3 reading systems support without requiring fallback formats. When you use a core media type inside a content document—such as a JPEG image, an MP3 audio clip, a CSS stylesheet, or a WOFF2 font—you can declare it in the [manifest](/en-US/docs/Related/EPUB/Reference/Package/Manifest) and reference it directly.

Resources outside the core media types list are either [foreign resources](#foreign_resources_and_fallbacks) (which require a fallback to a core media type) or [exempt resources](#exempt_resources) (such as video files, which are not guaranteed reading-system support and do not require fallbacks).

## Core media types reference

The table lists all core media types defined in EPUB 3.4 and the EPUB 3 version in which each type became core. Where multiple MIME types are listed, consult the [IANA Media Types registry](https://www.iana.org/assignments/media-types/media-types.xhtml) for current recommendations.

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Resource type</th>
      <th><code>media-type</code></th>
      <th>In EPUB 3 since</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Content documents</td>
      <td>
        <a href="/en-US/docs/Related/EPUB/Reference/Content/XHTML">XHTML</a>
        content documents
      </td>
      <td><code>application/xhtml+xml</code></td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Images</td>
      <td>GIF images</td>
      <td><code>image/gif</code></td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Images</td>
      <td>JPEG images</td>
      <td><code>image/jpeg</code></td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Images</td>
      <td>PNG images</td>
      <td><code>image/png</code></td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Images</td>
      <td>
        <a href="/en-US/docs/Related/EPUB/Reference/Content/SVG">SVG</a>
        documents and images
      </td>
      <td><code>image/svg+xml</code></td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Images</td>
      <td>WebP images</td>
      <td><code>image/webp</code></td>
      <td>3.3</td>
    </tr>
    <tr>
      <td>Images</td>
      <td>AVIF images</td>
      <td><code>image/avif</code></td>
      <td>3.4</td>
    </tr>
    <tr>
      <td>Images</td>
      <td>JPEG XL images</td>
      <td><code>image/jxl</code></td>
      <td>3.4</td>
    </tr>
    <tr>
      <td>Audio</td>
      <td>MP3 audio</td>
      <td><code>audio/mpeg</code></td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Audio</td>
      <td>AAC LC audio in MP4 container</td>
      <td>
        <code>audio/mp4</code>, <code>audio/mp4; codecs=aac</code>
      </td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Audio</td>
      <td>Opus audio in Ogg container</td>
      <td><code>audio/ogg; codecs=opus</code></td>
      <td>3.3</td>
    </tr>
    <tr>
      <td>Audio</td>
      <td>Opus audio in MP4 container</td>
      <td><code>audio/mp4; codecs=opus</code></td>
      <td>3.4</td>
    </tr>
    <tr>
      <td>Stylesheets</td>
      <td>
        <a href="/en-US/docs/Related/EPUB/Reference/Content/CSS">CSS</a>
        stylesheets
      </td>
      <td><code>text/css</code></td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Fonts</td>
      <td>
        <a href="/en-US/docs/Related/EPUB/Reference/Content/Fonts"
          >TrueType fonts</a
        >
        (<code>.ttf</code>)
      </td>
      <td>
        <code>font/ttf</code>, <code>application/font-sfnt</code>,
        <code>application/x-font-ttf</code>
      </td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Fonts</td>
      <td>
        <a href="/en-US/docs/Related/EPUB/Reference/Content/Fonts"
          >OpenType fonts</a
        >
        (<code>.otf</code>)
      </td>
      <td>
        <code>font/otf</code>, <code>application/font-sfnt</code>,
        <code>application/vnd.ms-opentype</code>
      </td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Fonts</td>
      <td>
        <a href="/en-US/docs/Related/EPUB/Reference/Content/Fonts"
          >WOFF fonts</a
        >
        (<code>.woff</code>)
      </td>
      <td><code>font/woff</code>, <code>application/font-woff</code></td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Fonts</td>
      <td>
        <a href="/en-US/docs/Related/EPUB/Reference/Content/Fonts"
          >WOFF2 fonts</a
        >
        (<code>.woff2</code>)
      </td>
      <td><code>font/woff2</code></td>
      <td>3.2</td>
    </tr>
    <tr>
      <td>Scripts</td>
      <td>
        <a href="/en-US/docs/Related/EPUB/Reference/Content/Scripting"
          >JavaScript</a
        >
      </td>
      <td>
        <code>text/javascript</code>, <code>application/javascript</code>,
        <code>application/ecmascript</code>
      </td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Synchronized audio</td>
      <td>
        <a href="/en-US/docs/Related/EPUB/Reference/Content/Audio"
          >SMIL Media Overlay</a
        >
        documents
      </td>
      <td><code>application/smil+xml</code></td>
      <td>3.0</td>
    </tr>
    <tr>
      <td>Navigation</td>
      <td>EPUB 2 NCX table of contents (outdated)</td>
      <td><code>application/x-dtbncx+xml</code></td>
      <td>3.0</td>
    </tr>
  </tbody>
</table>

Support for core media types still depends on device capabilities: audio-only reading systems do not render images or fonts, and speakerless e-ink devices cannot play audio clips.

> [!WARNING]
> Core media types added after EPUB 3.0—including WebP (`image/webp`), AVIF (`image/avif`), JPEG XL (`image/jxl`), and Opus (`audio/ogg; codecs=opus` and `audio/mp4; codecs=opus`)—have narrower support in older reading systems and retail pipelines. Avoid using WebP, AVIF, or JPEG XL for `properties="cover-image"`, as older e-readers and retailer ingestion systems often reject covers other than JPEG or PNG. Likewise, avoid using Opus (or the parameterized `audio/mp4; codecs=aac` form added in EPUB 3.4) in commercial retail EPUBs unless you know your target reading systems and distributor validators run EPUB 3.3/3.4 and EPUBCheck 5 or later, as older validators and pipelines may reject `; codecs=` parameters or fail to play Opus audio.

## Content documents vs. spine items

Not every core media type can be placed directly in the [spine](/en-US/docs/Related/EPUB/Reference/Package/Spine):

- Inside XHTML or SVG content documents, you can embed or link any core media type (for example, `<img src="../images/cover.jpg" alt="Cover" />` or `<link rel="stylesheet" href="../styles/main.css" />`) without fallbacks.
- Directly in the spine, only `application/xhtml+xml` and `image/svg+xml` work without fallbacks. Placing any other core media type—such as a raw JPEG image—in the spine treats it as a foreign content document and requires a manifest `fallback` chain ending at an XHTML or SVG document. To show a raster image as its own page, wrap it in an XHTML or SVG document instead.

## Foreign resources and fallbacks

Any resource whose MIME type is neither a core media type nor an [exempt resource](#exempt_resources)—such as a TIFF image (`image/tiff`) or a FLAC audio clip (`audio/flac`)—is a foreign resource and must fall back to a core media type.

### HTML intrinsic fallbacks (recommended)

Where HTML provides native fallback elements, use them instead of manifest fallbacks so the reading system's browser engine can pick a supported format automatically:

- For images, use [`<picture>`](/en-US/docs/Web/HTML/Reference/Elements/picture) with `type` on [`<source>`](/en-US/docs/Web/HTML/Reference/Elements/source) and a core image format on the fallback `<img>` element, declaring both files in the manifest:

  ```xml
  <picture>
    <source srcset="../images/chart.tiff" type="image/tiff" />
    <img src="../images/chart.png" alt="Annual whalebone production chart" />
  </picture>
  ```

- For audio, list child `<source>` elements inside [`<audio>`](/en-US/docs/Web/HTML/Reference/Elements/audio) ending with an audio core media type:

  ```xml
  <audio controls="controls">
    <source src="../audio/pronunciation.flac" type="audio/flac" />
    <source src="../audio/pronunciation.mp3" type="audio/mpeg" />
  </audio>
  ```

  Text inside `<audio>...</audio>` does not count as an EPUB fallback for foreign audio codecs, because reading systems recognize `<audio>` even when a codec is unsupported.

### Manifest fallback chains

When a foreign document appears in the [spine](/en-US/docs/Related/EPUB/Reference/Package/Spine), set `fallback` on its `<item>` in the [manifest](/en-US/docs/Related/EPUB/Reference/Package/Manifest) to the `id` of another item that resolves to an XHTML or SVG content document:

```xml
<manifest>
  <item
    id="diagram-pdf"
    href="docs/diagram.pdf"
    media-type="application/pdf"
    fallback="diagram-xhtml" />
  <item id="diagram-xhtml" href="text/diagram.xhtml" media-type="application/xhtml+xml" />
  <!-- other manifest items -->
</manifest>
```

EPUB 3.4 classifies manifest fallbacks for embedded content inside chapters as an outdated feature, and EPUB Reading Systems 3.4 no longer requires reading systems to process them.

> [!WARNING]
> Although spine manifest `fallback` chains pass EPUB validation, reading-system support for them is inconsistent and their use is strongly discouraged. Prefer core media types or HTML fallbacks (`<picture>`, `<audio>`, `<object>`) whenever possible.

## Exempt resources

EPUB 3 exempts these categories of non-core resources from fallback requirements, even though reading systems are not guaranteed to support them:

- [Video](/en-US/docs/Related/EPUB/Reference/Content/Video) files referenced from [`<video>`](/en-US/docs/Web/HTML/Reference/Elements/video) or its `<source>` children (`video/mp4` and `video/webm` are the most widely supported choices).
- Timed text tracks (such as WebVTT `text/vtt`) referenced from `<track>` inside `<audio>` or `<video>`.
- Non-core [font](/en-US/docs/Related/EPUB/Reference/Content/Fonts) formats, because CSS `font-family` stacks fall back to system fonts.
- Any resource HTML allows `<script>` elements to reference, as well as unrendered script modules (such as WebAssembly) and data files (such as JSON or CSV) loaded by scripts.
- Non-core targets of HTML `<link>` elements that are neither placed in the spine nor embedded with elements like `<img>` or `<object>`.

## Specifications

- [EPUB 3.4: Core media types](https://www.w3.org/TR/epub/#sec-core-media-types)
- [EPUB 3.4: Publication resources](https://www.w3.org/TR/epub/#sec-publication-resources)
- [EPUB 3.4: Foreign resources](https://www.w3.org/TR/epub/#sec-foreign-resources)
- [EPUB 3.4: Exempt resources](https://www.w3.org/TR/epub/#sec-exempt-resources)
- [EPUB 3.4: Resource fallbacks](https://www.w3.org/TR/epub/#sec-resource-fallbacks)
