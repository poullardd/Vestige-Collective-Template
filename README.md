# Vestige Collective Template Generator

A browser-based generator for Vestige Collective branded materials. Fill in your details once, edit text right on the page, then print or save as PDF.

**Vestige Collective, LLC** · Southern Pines, NC · [vestige-collective.com](https://www.vestige-collective.com)
*Structured. Strategic. Calm.*

## Templates

| Template | Size | Notes |
| --- | --- | --- |
| Letterhead | 8.5 × 11 in | Date fills in automatically |
| One-page flyer | 8.5 × 11 in | Service or offer handout |
| Tri-fold brochure | 11 × 8.5 in, 2 sides | Print double-sided, flip on short edge |
| Newsletter | 8.5 × 11 in | Image spots, copyright, audience and unsubscribe footer |
| Slide deck | 16:9 (13.333 × 7.5 in) | Add, move, duplicate and delete slides; present full screen |
| Mailer postcard | 6 × 4 in, 2 sides | Front and back with address area |
| Business cards | 10 per sheet | Avery 8371 / 5371 layout |

## How to use

1. Open `index.html` in a web browser (or the GitHub Pages link).
2. Choose a template on the left.
3. Fill in **Contact details** once. They appear on every template.
4. Click any text on the page to edit it. Press Enter to add a paragraph or bullet.
5. Click a dashed box to add a photo (newsletter and slides).
6. Pick colors under **Colors**, or click **Back to brand colors**.
7. Click **Print or save as PDF**. In the print window, set Margins to **None** and turn on **Background graphics**.

## Saving your work

Your details, colors, edits and photos are saved in the browser you use. To move them to another computer or browser, or to keep a copy, use **Download backup** and **Load backup**.

Clearing your browser data erases saved work, so download a backup from time to time.

## Publishing with GitHub Pages

1. Make sure the file is named `index.html` in the root of the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute or two, the generator is live at the link GitHub shows.

If the repository is public, anyone with the link can open the generator. Your saved work stays in your own browser and is never uploaded.

## Changing a layout

Each layout is a `<template>` block in `index.html`:

- `data-f="name"` fills from Contact details
- `data-e="key"` marks text that can be edited and saved
- `data-img="key"` marks a photo spot

To add a new layout, copy an existing `<template>`, give it a new id, and add it to `TEMPLATES` in the script near the bottom of the file.

## Brand colors

| Name | Hex |
| --- | --- |
| Evergreen | `#1F3D36` |
| Gold | `#C6A86D` |
| Gold (text) | `#7A5F2A` |
| Pearl | `#F4F1EC` |
| Oatmilk | `#E6DFD0` |
| Plum | `#5A3D4F` |
| Mushroom | `#C8BFB4` |

Fonts: Cormorant Garamond (headings) and Palatino (body).

---

© Vestige Collective, LLC. All rights reserved.
