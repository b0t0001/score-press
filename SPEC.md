# Score Press requirements

## Purpose

Make black-and-white sheet music screenshots clearer on paper. Preserve the notation, especially thin staff lines, ledger lines, stems, beams, accidentals, rests and small dots. If stronger sharpening risks changing a mark, favor fidelity.

## Local operation

- Open [Score Press.html](<Score Press.html>) directly in a modern Windows browser. Microsoft Edge is the tested baseline.
- Keep the app in one self-contained HTML file. Require no installation, local server, network connection, account, subscription or paid service.
- Process images entirely on the device. Never transmit files or overwrite originals.
- Use conventional image processing. Avoid generative reconstruction because an invented or missing mark can change the music.

## Workflow

1. Accept one or more PNG, JPEG or WebP images through a file picker, drag and drop, or clipboard paste with Ctrl + V.
2. Show the page count and filenames in input order. Allow selecting a page, removing one page or clearing the batch.
3. Apply one set of controls to the entire batch. Update the selected preview when settings change. Provide a reset to defaults.
4. Let the user switch between original and enhanced views at fit-to-page, 100% and 200% zoom. Keep both views at the same displayed scale for comparison.
5. Show source and output pixel dimensions and the physical output size in inches at 300 pixels per inch (PPI).
6. Export the selected enhanced page as a lossless PNG or all enhanced pages as a ZIP of PNGs. The preview mode must never change which version gets exported.

## Processing

| Control | Available values | Default |
| --- | --- | --- |
| Enlargement per dimension | 1×, 2×, 4× | 2× |
| Sharpen edges | 0–100 | 45 |
| Whiten paper | 0–80 | 15 |
| Darken ink | 0–100 | 25 |

Preserve aspect ratio and page boundaries. Composite transparency over white and convert to grayscale. Retain intermediate gray tones so fine strokes survive enlargement. The current implementation uses thresholded unsharp masking, bicubic interpolation and adjustable black and white points.

Tag each PNG at 300 PPI. Calculate print dimensions by dividing each output dimension by 300. Printer scaling can change the final size. Upscaling cannot restore information absent from the source.

## Batch behavior and limits

- Process pages sequentially in a browser worker. Show progress and prevent conflicting edits during export.
- Append `-enhanced` to each source filename stem. Prefix ZIP entries with their page number so duplicate filenames remain distinct.
- Report unsupported files. Skip unreadable or oversized pages during batch export, identify failures and export successful pages when possible.
- Current output limits are 32 million pixels per page and 16,000 pixels per side. Suggest reducing enlargement or cropping when exceeded.
- Stop ZIP export above 65,000 output pages or 1.5 GB of combined PNG data. Suggest smaller batches. Available browser memory may impose lower limits.

## Acceptance checks

- [ ] Open the HTML file with networking disabled and complete a batch export.
- [ ] Load a 600 × 400 screenshot. Verify 1,200 × 800 pixels and 4 × 2.67 inches at the default settings. Verify 2,400 × 1,600 pixels at 4×.
- [ ] Compare a representative score at 100% and on paper. Check that staff lines remain continuous, adjacent marks stay distinct and augmentation dots and accidentals survive.
- [ ] Change settings, switch pages and reset. Confirm that settings apply across the batch.
- [ ] Export while viewing the original. Verify the PNG contains the enhanced image and reads approximately 300 PPI.
- [ ] Export two identically named images and one corrupt image. Verify two distinct ZIP entries in order and a visible error for the skipped file.

## Future scope

General-purpose image enhancement may be added later. Keep sheet music settings available if new image types are introduced. Multi-page PDF support is outside the current scope.
