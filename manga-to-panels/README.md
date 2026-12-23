# Manga to panels

Convert manga PDFs, comic archives, or images into a book sized for your e-reader. The app detects panels, lets you adjust the crops and reading order, and exports one crop per screen by default. It was built for the Xteink X4 running CrossPoint, but it supports other screen sizes and formats.

A **source page** is one page from the original book. A **crop** is a rectangle on that page. A **screen** is what you see after one page turn on the reader. A screen can show one crop, several stacked crops, or part of a wide crop.

## Quick start

1. Download [manga-to-panels.html](./manga-to-panels.html) and open it in a current desktop browser. No installation, build, or server is required.
2. Under **Source files**, open a PDF, a CBZ or ZIP of images, or a batch of PNG, JPEG, or WebP pages. Image pages are sorted by filename; use numbered names to control the order.
3. Choose a **Screen size** preset or enter **Custom** dimensions in pixels. **Panel order** defaults to right-to-left manga reading order; switch to left-to-right when needed.
4. Browse the source pages and check the crop outlines and previews. Fix any missed or incorrectly split panels before exporting.
5. If you hold the reader sideways, choose **Turn reader 90° left** or **Turn reader 90° right** under **Reader orientation**. The preview shows how it will look in your hands; the export keeps the reader's native pixel dimensions.
6. Choose **Export as** and click **Download** for the selected format. For a Xteink running CrossPoint, choose **XTCH** for four-level grayscale or **XTC** for 1-bit monochrome.

## Editing crops

- **Auto-detect** replaces the current page's crops and leaves uncertain panels together. If it misses a divider, choose **Try more splits** to rerun detection on that page with looser rules. Both buttons replace existing crops; undo if the result is worse. **Whole page** makes one crop, and **Clear** removes all crops from that page.
- With **Edit crops** off, drag on the source page to add a crop. **Lock manual crops to screen ratio** constrains manual drawing and resizing to the selected reading orientation's aspect ratio.
- With **Edit crops** on, drag a crop to move it or drag a corner to resize it. Use the arrows above the selected thumbnail to change its reading order.
- To merge crops on the same page, turn on **Edit crops**, select a crop, and choose **Start merge**. Click crops on the page or in the thumbnails to add or remove them, then choose **Merge** with at least two selected. The new rectangle covers all selected crops and the space between them, and takes the earliest selected crop's place in the reading order.
- With focus on the source page or the selected thumbnail in edit mode, use the **arrow keys** to move the crop by one source pixel, **Shift + arrow keys** to move it by ten, or **Delete** to remove it.
- Press **Ctrl+Z** (or **Cmd+Z** on Mac) to undo crop edits on the current source page, including merges. Edits and undo history are kept while the book is open, but are not saved across reloads.

## Choosing how panels appear on the reader

### Show the whole page first

Enable **Add whole-page overview before panels** to add a screen of the full source page before that page's panel screens. The overview is included in the screen preview and all export formats. A page that already exports as one full-page screen does not get a duplicate.

### Combine short panels

Enable **Combine panels that fit** to stack nearby, consecutive crops from the same source page on one screen. The app first tries to stack them without shrinking the first crop. If that doesn't fit, it only considers stacks covering 55–135% of the average crop area on that page. This setting does not merge or reorder the original crops.

### Split wide panels into overlapping views

Enable **Split large, wide panels** if a panel is too small to read when fitted across the reader. The crop must span more than **55% of the source page's width**, not its area, and splitting must make the image at least **20% larger** at the chosen screen size and orientation. The two views overlap by at least **10% of the crop's width** and appear right-first for manga, or left-first for left-to-right books. Split crops are not stacked with other crops.

The app can widen the overlap to keep a speech bubble or boxed caption together. If neither side contains the full detected text block, it adds a **Text close-up** between them without removing either side view. It can also spot light lettering on mostly dark panels. This is based on shapes and contrast, not OCR, so it can miss lettering drawn into the art.

To try it with [example2.pdf](./example2.pdf), enable **Split large, wide panels** with the upright Xteink X4 preset. On source page 5, the black caption panel appears as **Right → Text close-up → Left**. On page 8, the three wide crops produce six screens.

When any of these options is enabled, thumbnails show the screens in export order. Turn on **Edit crops** to see and adjust the original crops, then turn it off to review the exported layout.

## Export formats

| Format | Use it for |
| --- | --- |
| **XTC** | CrossPoint or another firmware that supports XTC. |
| **XTCH** | CrossPoint or another firmware that supports XTCH 2-bit grayscale. |
| **EPUB** | An image-based book for EPUB readers. The reader may add margins or resize images. |
| **CBZ** | A comic archive with one PNG per reading screen. |
| **PDF** | An image-based PDF with one reading screen per page. |

EPUB, CBZ, and PDF use grayscale by default. Enable **Keep original colors** to export in color. XTCH is 2-bit grayscale with four levels and generally preserves shading better than XTC. XTC is 1-bit black and white: it keeps near-white paper and near-black ink solid and avoids dithering high-contrast edges like lettering. It still uses dots to represent gray shading, so a dark gray area can show white dots. The preview and thumbnails reflect the selected format and color setting.

## Privacy and limitations

Your source files and exports stay in the browser; the app does not upload them. An internet connection is needed when the browser loads PDF.js, JSZip, or pdf-lib from jsDelivr for PDF input, archive support, or PDF output.

Panel detection relies on visible gaps and borders. Neighboring crops can overlap to keep a speech bubble whole, and borderless, slanted, or overlapping panels can still need manual cropping. A screen-size preset controls the output resolution, not format compatibility; check which formats your reader's firmware can open.

## License

The original Manga to Panels app code and this README are licensed under [Creative Commons Attribution–NonCommercial–ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

This license does not apply to third-party libraries, the sample manga PDFs, or manga imported or exported using the app. Those materials remain subject to their own terms and rights.
