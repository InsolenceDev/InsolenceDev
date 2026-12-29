[![Insolence — a pair of arrows, overlapping color swatches, and a QR code that opens Pressmark](banner.svg)](https://insolencedev.github.io/pressmark/)

I build open-source tools that run in your browser. Each opens with an example, and your own files stay on your device. The QR code above opens the tool that made it.

## Files and media

**[Byteplot](https://github.com/InsolenceDev/byteplot) · Find what grew in a folder**<br>
[Open the studio archive](https://insolencedev.github.io/byteplot/) and choose **Compare → Try a comparison**. The folder grew by 528 MB despite losing a 780 MB video. You can also [scan from the terminal](https://github.com/InsolenceDev/byteplot#command-line) and save an interactive report that opens offline.

**[Leafbind](https://github.com/InsolenceDev/leafbind) · Merge and rearrange PDF pages**<br>
[Open two illustrated field guides](https://insolencedev.github.io/leafbind/), select pages **2** and **6**, then choose **Export PDF → Selected pages → Download PDF**. The two-page booklet keeps the text selectable and the drawings sharp.

**[Pixelhaul](https://github.com/InsolenceDev/pixelhaul) · Resize and compress photos in batches**<br>
[Drag the divider across Zion Canyon](https://insolencedev.github.io/pixelhaul/) to compare the original with the 1280 × 848 image you’ll download. Add your own photos to export the whole batch as a ZIP.

**[Wavecut](https://github.com/InsolenceDev/wavecut) · Trim audio and add fades**<br>
[Listen to the surf](https://insolencedev.github.io/wavecut/) with **Play selection**. Choose **Export WAV** to save the nine-second cut with both fades. I adapted [Jam3’s WAV encoder](https://github.com/Experience-Monks/audiobuffer-to-wav) to write left and right samples directly into the WAV, skipping a temporary array.

## Data and design

**[Rowshift](https://github.com/InsolenceDev/rowshift) · Compare CSV files by ID**<br>
[Compare March and April inventory](https://insolencedev.github.io/rowshift/) and open `TR-1046` to see stock fall from 60 to 0. I ported Simon Willison’s [csv-diff](https://github.com/simonw/csv-diff) to JavaScript and moved the comparison into a web worker.

**[Chromatic Proof](https://github.com/InsolenceDev/chromatic-proof) · Check color contrast**<br>
[Open a pair just below WCAG AA](https://insolencedev.github.io/chromatic-proof/#777777-on-FFFFFF/article) and select `#767676` to raise contrast from 4.47:1 to 4.54:1. I adapted Lea Verou’s [Contrast Ratio](https://github.com/siege-media/contrast-ratio) to suggest nearby shades on a live layout.

**[Pressmark](https://github.com/InsolenceDev/pressmark) · Print QR labels from a spreadsheet**<br>
[Open the label editor](https://insolencedev.github.io/pressmark/) and choose **Batch → Try example** to preview ten labels on one sheet. I built the A4 and US Letter layouts around [Project Nayuki’s QR encoder](https://github.com/nayuki/QR-Code-generator).
