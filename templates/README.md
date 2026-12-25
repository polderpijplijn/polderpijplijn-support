# Grim Reader Templates

A template changes the look of the Grim Reader app: colors, background images and the shape of the panels. On iPhone and iPad it can also choose the font of the EPUB reader. A template does not change the page colors of your books; you set those in the reader itself.

Templates are `.grimtemplate` files: a standard zip archive with a different extension. A regular `.zip` works too.

## Making a template

1. Download [`example.json`](example.json) and rename it to `template.json`.
2. Open it in a plain text editor. Change `id`, `name`, `description` and `author`, then the colors.
3. Want a background image? Put the image next to `template.json` and enter its file name, for example `"image_background": "background.jpg"`.
4. Zip `template.json` together with the images. On a Mac: select the files, right-click and choose **Compress**. On Windows: right-click and choose **Compress to** or **Send to → Compressed (zipped) folder**.
5. Optionally rename `.zip` to `.grimtemplate`.
6. Import the file in the app.

To change your template later, edit the files, zip them again and import again. A template with the same `id` replaces the previous version.

## Installing a template

Go to **Settings → Appearance and templates**. On iPhone and iPad, choose **Import template**. On Android, open **Manage templates** first. The template is selected immediately.

On iPhone and iPad you can also open a `.grimtemplate` file from Files, Mail or AirDrop with Grim Reader. If nothing happens, import it from Settings: the app then tells you what is wrong.

To switch or delete templates, open **Reading template** (iPhone and iPad) or **Manage templates** (Android). On iPhone and iPad, swipe left on a template and tap **Delete**. The built-in templates cannot be deleted.

## File structure

```
mytemplate.grimtemplate      ← zip archive
├── template.json            ← required, with exactly this name
├── background.jpg           ← optional
└── bookcard.jpg             ← optional
```

Images can have any name and must be in the same folder as `template.json`. That folder may be the root of the zip or a subfolder.

## template.json reference

Fields marked "required" must be present, even if they have no effect. If one is missing, iPhone and iPad refuse the template.

### Identity

| Field | Required | Description |
|---|---|---|
| `id` | yes | Unique identifier. Use only lowercase letters, digits and hyphens. Do not use `standard` or `modern`: those are built-in names, and iPhone and iPad refuse them |
| `name` | yes | Name shown in the app |
| `description` | yes | Short description |
| `author` | yes | Your name |

### Colors

Write every color as `"#RRGGBB"`.

| Field | Required | iPhone and iPad | Android |
|---|---|---|---|
| `color_accent` | yes | Buttons and links in the whole app | Buttons and links in the whole app |
| `color_background` | yes | Background of the Start screen | Background of the whole app |
| `color_primary` | yes | Section titles on the Start screen | No effect |
| `color_text` | yes | No effect | Text |
| `color_muted` | yes | No effect | Captions and secondary text |
| `color_secondary` | yes | No effect | No effect |

### Fonts

| Field | Required | Description |
|---|---|---|
| `font_body` | yes | Font of the EPUB reader on iPhone and iPad: `book`, `georgia`, `palatino`, `iowan`, `charter`, `system` or `opendyslexic`. See [`fonts.md`](fonts.md) |
| `font_heading` | yes | No effect; use `"system"` |
| `font_mono` | yes | No effect; use `"system"` |

### Images

All images are optional. Leave the field out or use `null` if you have none.

| Field | Recommended size | Description |
|---|---|---|
| `image_background` | JPG, at least 1290 × 2800 px, up to 3 MB | Background of the Start screen, instead of `color_background`. On Android also behind some other screens |
| `image_book_card_bg` | JPG, at least 1290 × 900 px, up to 1 MB | Behind the cover and title on the book page. iPhone and iPad only |
| `image_header`, `image_footer` | – | No effect |

Keep the main subject centered: the edges are cropped on some screens.

### Shape

| Field | Required | Recommended | Description |
|---|---|---|---|
| `corner_radius` | yes | 8 – 20 | Rounding of the panels |
| `shadow_radius` | yes | 0 – 10 | Shadow of the panels |
| `card_opacity` | no | 0.5 – 1.0 | Opacity of the panels; 1.0 is the default. Lower values let the background show through. On iPhone and iPad, 1.0 is fully opaque; on Android the panels always stay partly see-through |

## Good to know

- **Light and dark.** A template has one set of colors for both. On iPhone and iPad, text and panels do follow light or dark mode, so check your template in both.
- **Readable colors.** Choose an accent color that stands out on both white and black. Yellow and gold are hard to read on white.
- **Classic layout.** On iPhone and iPad, your own template uses the layout of the built-in **Classic** template, not that of **Modern**.

## If importing fails

| Message | What to do |
|---|---|
| No template.json found in the package | Check the file name. Some editors save it as `template.json.txt` |
| template.json is invalid or incomplete | Check for a missing comma or quote, and that all required fields are present |
| The template id is reserved by the app | Choose an `id` other than `standard` or `modern` |
