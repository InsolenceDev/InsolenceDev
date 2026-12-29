[![Insolence — a pair of arrows, overlapping color swatches, and a QR code that opens Pressmark](banner.svg)](https://insolencedev.github.io/pressmark/)

I build browser tools from open-source projects. All three demos process your data locally. The QR code above opens the same tool that made it.

### [Rowshift](https://github.com/InsolenceDev/rowshift) · Compare CSV files

I ported Simon Willison’s [csv-diff](https://github.com/simonw/csv-diff) to JavaScript. A web worker matches rows by ID and sends the table 50 results at a time.

[Compare March and April inventory](https://insolencedev.github.io/rowshift/) and open `TR-1046` to see stock fall from 60 to 0 and the item go on backorder.

### [Chromatic Proof](https://github.com/InsolenceDev/chromatic-proof) · Check color contrast

I adapted Lea Verou’s [Contrast Ratio](https://github.com/siege-media/contrast-ratio) to preview colors on real layouts and suggest nearby shades that meet WCAG targets.

[Open a pair just below AA](https://insolencedev.github.io/chromatic-proof/#777777-on-FFFFFF/article) and select `#767676` to bring the contrast from 4.47:1 to 4.54:1.

### [Pressmark](https://github.com/InsolenceDev/pressmark) · Print QR labels

I built a label editor around [Project Nayuki’s QR encoder](https://github.com/nayuki/QR-Code-generator). It turns spreadsheet rows into printable sheets for A4 or US Letter.

[Open the editor](https://insolencedev.github.io/pressmark/) and choose **Batch → Try example** to preview ten labels on one sheet.
