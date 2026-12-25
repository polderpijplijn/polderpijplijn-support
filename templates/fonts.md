# Fonts in Grim Reader templates

A template can set one font: the font of the EPUB reader on iPhone and iPad, through `font_body`. Use one of these exact values, in lowercase:

| Value | Font in the EPUB reader |
|---|---|
| `"book"` | The book's own font |
| `"georgia"` | Georgia |
| `"palatino"` | Palatino |
| `"iowan"` | Iowan Old Style |
| `"charter"` | Charter |
| `"system"` | The iOS system font (sans-serif) |
| `"opendyslexic"` | OpenDyslexic, bundled with the app (SIL Open Font License 1.1) |

Any other value is ignored: the reader keeps the font it already had. That includes PostScript names such as `Avenir-Book`.

The font is set when you select the template. You can still choose another font in the reader afterwards.

`font_heading` and `font_mono` currently have no effect, but iPhone and iPad require them. Use `"system"` for both. On Android, templates do not change fonts.
