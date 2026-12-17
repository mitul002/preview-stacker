# Preview Stacker

A single-page web app that joins numbered artboard exports into one tall preview image.

It replaces the manual routine of exporting each artboard, placing the exports on a separate preview artboard and exporting again.

## Features

- Choose a folder and the images are detected and stacked automatically
- Natural serial order (1, 2.1, 3, 4 …) or your own custom order
- Switch between variants (2.1, 2.2, 2.3) with the ‹ › buttons on the preview
- Drag file names to reorder them, and tick or untick images
- Zoom and pan the preview with mouse, buttons or keyboard
- Download as PNG (default) or JPG
- Images are processed in your browser and are not uploaded
- No installation or build step

## Getting started

1. Download `index.html`.
2. Open it in a desktop browser such as Chrome or Edge.
3. Click **Choose folder** and select the folder with your exported artboards. You can also use **Choose images** to pick files one by one.
4. Check the preview, then click the **Download** button.

## File naming

Each file name must **end with its serial number**. Anything before the number is treated as the product code.

| File name | Product code | Serial |
|---|---|---|
| `ABC123 1.jpg` | ABC123 | 1 |
| `ABC123 2.1.jpg` | ABC123 | 2.1 |
| `ABC123 2.2.jpg` | ABC123 | 2.2 |
| `ABC123 3.png` | ABC123 | 3 |

- Supported types: JPG, JPEG, PNG and WebP.
- Files with “preview” in the name are ignored, so old exports are not stacked again.
- Files without a number at the end are ignored.
- Images in subfolders are ignored.
- If the folder holds several product codes, a **Product** menu lets you choose one.

## Variants

Serials with the same main number, such as 2.1, 2.2 and 2.3, are variants of one section. With **One variant at a time** ticked, only one is included, and the ‹ › buttons switch between them. The buttons do not appear in the downloaded image.

Untick the setting to stack all variants.

## Ordering

- **Drag** a file name in the list to move it.
- With a file name selected, press **Alt + ↑** or **Alt + ↓**.
- Or type the serials in the **Order** box, for example `1, 2.2, 3, 4, 5, 6`. Only the listed serials are included. Leave it empty for automatic order.

Changing the Order box, the variant setting or the product resets manual reordering.

## Settings

| Setting | Default | What it does |
|---|---|---|
| Add product code to file name | Off | Off gives `Preview.png`; on gives `ABC123 Preview.png` |
| Width in px | 0 | 0 uses the first image’s width. Other images are scaled to match |
| Gap in px | 0 | Space between images |
| Gap colour | White | Colour of the gap |
| File type | PNG | PNG or JPG |
| JPG quality | 100% | Applies to JPG only (50–100) |

Settings are remembered in your browser. The product choice and manual reordering are not.

## Shortcuts

| Action | Control |
|---|---|
| Zoom at the pointer | Ctrl or Alt + scroll |
| Move around | Scroll, or drag the preview |
| Zoom in / out | `+` / `−` |
| Fit whole preview | `0` |
| Fit width | `W` |
| Actual size | `1` |

## Troubleshooting

| Problem | What to try |
|---|---|
| “No numbered … images found” | Check that each file name ends with a serial number |
| An image is missing | Check that it is ticked, and listed in the Order box if you use it |
| “The preview is too large” | Enter a smaller value in **Width in px** |
| “One image could not be opened” | Export that image again and reselect the folder |
| The PNG file is very large | Switch **File type** to JPG or reduce the width |

## Publishing with GitHub Pages

1. Open the repository’s **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Select **main** and **/ (root)**, then save.

## Technical notes

Plain HTML, CSS and JavaScript in one file, using the Canvas API. The font (Barlow) loads from Google Fonts, with a system font as fallback when offline.
