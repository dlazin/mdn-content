---
title: EPUB encryption.xml file
short-title: encryption.xml
slug: Related/EPUB/Reference/Structure/encryption.xml
page-type: guide
sidebar: epub
---

The optional `encryption.xml` file in [`META-INF`](/en-US/docs/Related/EPUB/Reference/Structure/META-INF) lists any encrypted or obfuscated files in an EPUB archive and describes how to decode them. Most EPUBs omit `encryption.xml` unless they use [font obfuscation](#font_obfuscation) or [Digital Rights Management (DRM)](#digital_rights_management).

`encryption.xml` is required if any resource in the container is encrypted or obfuscated.

## Elements and attributes

`encryption.xml` combines a container `<encryption>` wrapper with elements from [XML Encryption](https://www.w3.org/TR/xmlenc-core1/), [XML Signature](https://www.w3.org/TR/xmldsig-core1/), and an EPUB compression namespace.

The following example declares an obfuscated font:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<encryption xmlns="urn:oasis:names:tc:opendocument:xmlns:container"
            xmlns:enc="http://www.w3.org/2001/04/xmlenc#">
  <enc:EncryptedData>
    <enc:EncryptionMethod Algorithm="http://www.idpf.org/2008/embedding" />
    <enc:CipherData>
      <enc:CipherReference URI="EPUB/fonts/font.otf" />
    </enc:CipherData>
  </enc:EncryptedData>
</encryption>
```

The example uses the following elements:

- `<encryption>`
  - : Required root element in the `urn:oasis:names:tc:opendocument:xmlns:container` namespace. Contains one or more `<EncryptedData>` elements and zero or more `<EncryptedKey>` elements in any order. (`<EncryptedKey>` is used only for DRM, not font obfuscation.)

- `<EncryptedData>`
  - : Describes one encrypted or obfuscated file in the archive. For font obfuscation, each `<EncryptedData>` contains one `<EncryptionMethod>` element and one `<CipherData>` element.

- `<EncryptionMethod Algorithm="..." />`
  - : Identifies the EPUB font obfuscation algorithm (`http://www.idpf.org/2008/embedding`) or another encryption cipher (such as `http://www.w3.org/2001/04/xmlenc#kw-aes128`).

- `<CipherData>` and `<CipherReference URI="..." />`
  - : Gives the path to the encrypted or obfuscated file relative to the archive root (see [Relative paths across an EPUB](/en-US/docs/Related/EPUB/Reference/Structure/Content#relative_paths_across_an_epub)).

## Font obfuscation

> [!WARNING]
> EPUB 3.4 classifies font obfuscation as an outdated feature. Because it relies on SHA-1—which NIST advises phasing out by the end of 2030—the W3C does not intend to support font obfuscation in new EPUB publications past 2030 (though reading systems will continue supporting deobfuscation for existing books). Prefer WOFF2 compression, embedded licensing metadata, or glyph subsetting where permitted.

Some font foundries permit embedding a font in an EPUB only if the font file is tied to the book so it cannot be unzipped and installed elsewhere. Although obfuscation is not cryptographic encryption, EPUB uses `encryption.xml` to tell reading systems which [embedded fonts](/en-US/docs/Related/EPUB/Reference/Content/Fonts) are obfuscated.

To obfuscate a font:

1. Strip all XML whitespace characters (`U+0020`, `U+0009`, `U+000D`, and `U+000A`) from the book's primary [`<dc:identifier>`](/en-US/docs/Related/EPUB/Reference/Package/Metadata) (referenced by `unique-identifier` on `<package>`) and compute the 20-byte SHA-1 digest of its UTF-8 bytes. This obfuscation key must not be included in `encryption.xml`.

2. Before compressing the font into the ZIP archive, XOR the first 1040 bytes of the raw font file (or the entire file if shorter than 1040 bytes) against the repeating 20-byte SHA-1 key, leaving the rest of the file unchanged. (Because obfuscation only XORs the file header rather than encrypting the full stream, obfuscated fonts can still be Deflate-compressed in the ZIP archive.)

3. Identify the font file in an `<EncryptedData>` element in `encryption.xml` with `Algorithm="http://www.idpf.org/2008/embedding"` and a `URI` relative to the container root. Only font [core media types](/en-US/docs/Related/EPUB/Reference/Content/Core_media_types) may use this algorithm.

The obfuscated font must also be declared in the [manifest](/en-US/docs/Related/EPUB/Reference/Package/Manifest).

Font obfuscation has two important limits:

- It only deters casual extraction from an unzipped EPUB; because the key comes from the public `<dc:identifier>` in the package file, the font is not cryptographically secure.

- Reading systems are not required to support font deobfuscation. Systems that ignore obfuscated fonts will fall back to the next typeface in your CSS `font-family` stack.

## Digital Rights Management

Password-protected ZIP encryption is not permitted in [OCF](/en-US/docs/Related/EPUB/Reference/Structure/OCF). Instead, OCF encrypts individual files, leaving the archive's directory tree, filenames, [`mimetype`](/en-US/docs/Related/EPUB/Reference/Structure/mimetype), [`META-INF`](/en-US/docs/Related/EPUB/Reference/Structure/META-INF) directory, and [package file](/en-US/docs/Related/EPUB/Reference/Package) unencrypted. Reading systems can then inspect metadata and decrypt chapters on demand.

EPUB 3.4 standardizes only the `encryption.xml` container syntax, not a specific DRM system. Retailers and library platforms apply their own DRM profiles in `encryption.xml` during distribution. Because reading systems are not required to decrypt encrypted resources, a DRM-encrypted EPUB opens only in reading apps that support that ecosystem's DRM.

Before encryption, text files should be Deflate-compressed. Inside [`<EncryptionProperties>`](https://www.w3.org/TR/xmlenc-core1/#sec-EncryptionProperties), their initial size should be recorded with `<Compression Method="8" OriginalLength="..." />`. Already-compressed audio and video files should not be recompressed. Encrypted files should then be stored uncompressed.

If files are digitally signed in `META-INF/signatures.xml` as well as encrypted, signed entries can use the [XML Signature Decryption Transform](https://www.w3.org/TR/xmlenc-decrypt/) so validators can tell whether a file was signed before or after encryption.

## Specifications

- [EPUB 3.4: Encryption file (`encryption.xml`)](https://www.w3.org/TR/epub/#sec-container-metainf-encryption.xml)
- [EPUB 3.4: Font obfuscation](https://www.w3.org/TR/epub/#sec-font-obfuscation)
- [EPUB Reading Systems 3.4: Font obfuscation](https://www.w3.org/TR/epub-rs/#sec-container-fobfus)
- [XML Encryption Syntax and Processing Version 1.1](https://www.w3.org/TR/xmlenc-core1/)
- [XML Signature Syntax and Processing Version 1.1](https://www.w3.org/TR/xmldsig-core1/)
- [XML Signature Decryption Transform](https://www.w3.org/TR/xmlenc-decrypt/)
