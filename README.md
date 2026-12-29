[![Insolence — a pair of arrows, overlapping color swatches, and a QR code that opens Pressmark](banner.svg)](https://insolencedev.github.io/pressmark/)

I build open-source tools that run in your browser. Your files stay on your device.

**[Search all 15 tools →](https://insolencedev.github.io/)** · [Directory source](https://github.com/InsolenceDev/insolencedev.github.io)

Open [Byteplot’s studio archive](https://insolencedev.github.io/byteplot/) and choose **Compare → Try a comparison**. Why did the folder grow by 528 MB even after someone deleted a 780 MB video?

Each project name links to its code. The link beside it opens a working example.

## Work

- **[Inklift](https://github.com/InsolenceDev/inklift)** reads printed English from images. [Extract text from a sailing flyer](https://insolencedev.github.io/inklift/).
- **[Leafbind](https://github.com/InsolenceDev/leafbind)** merges and rearranges PDFs. [Make a booklet from two field guides](https://insolencedev.github.io/leafbind/).
- **[Billfold](https://github.com/InsolenceDev/billfold)** creates PDF invoices with reusable drafts. [Edit a studio invoice](https://insolencedev.github.io/billfold/).
- **[Spendline](https://github.com/InsolenceDev/spendline)** groups bank CSV transactions by category. [Review May’s grocery spending](https://insolencedev.github.io/spendline/).
- **[Daybridge](https://github.com/InsolenceDev/daybridge)** finds shared working hours across time zones. [Plan a four-city meeting](https://insolencedev.github.io/daybridge/).

## Data & AI

- **[Queryquay](https://github.com/InsolenceDev/queryquay)** runs SQL on CSV and SQLite files. [Compare cargo across ten ports](https://insolencedev.github.io/queryquay/).
- **[Branchview](https://github.com/InsolenceDev/branchview)** searches JSON and exports individual branches. [Explore weather station readings](https://insolencedev.github.io/branchview/).
- **[Promptloom](https://github.com/InsolenceDev/promptloom)** builds prompts from files and counts tokens. [Trim a launch brief to fit a budget](https://insolencedev.github.io/promptloom/).
- **[Rowshift](https://github.com/InsolenceDev/rowshift)** compares CSV files by ID. [Find what went on backorder in April](https://insolencedev.github.io/rowshift/).
- **[Byteplot](https://github.com/InsolenceDev/byteplot)** maps disk usage. [Compare two folder scans](https://insolencedev.github.io/byteplot/) or [run the CLI](https://github.com/InsolenceDev/byteplot#command-line).

## Media

- **[Pixelhaul](https://github.com/InsolenceDev/pixelhaul)** resizes and compresses photos in batches. [Check the detail in a Zion Canyon photo](https://insolencedev.github.io/pixelhaul/).
- **[Cuecraft](https://github.com/InsolenceDev/cuecraft)** edits SRT and WebVTT subtitles. [Retime captions for a balloon flight](https://insolencedev.github.io/cuecraft/).
- **[Wavecut](https://github.com/InsolenceDev/wavecut)** trims audio and adds fades. [Export nine seconds of surf as a WAV](https://insolencedev.github.io/wavecut/).

## Design

- **[Chromatic Proof](https://github.com/InsolenceDev/chromatic-proof)** checks WCAG color contrast. [Fix a shade just below AA](https://insolencedev.github.io/chromatic-proof/#777777-on-FFFFFF/article).
- **[Pressmark](https://github.com/InsolenceDev/pressmark)** turns spreadsheets into QR labels. [Lay out ten labels on one sheet](https://insolencedev.github.io/pressmark/).

## How I adapted open-source projects

- **Queryquay** runs [SQLite in WebAssembly](https://github.com/sql-js/sql.js). I built a [CSV importer](https://github.com/InsolenceDev/queryquay/blob/main/src/core.js) that keeps leading zeros and long IDs intact. Opening another file starts a separate worker so a failed import leaves the previous database available.
- **Inklift** uses [Tesseract.js](https://github.com/naptha/tesseract.js) to read printed English. I added keyboard and pointer controls for cropping. Inklift scans the full image when you open it. Choose **Read crop** to scan just the selected area again.
- **Wavecut** writes stereo samples directly into the WAV. I adapted [Jam3’s encoder](https://github.com/Experience-Monks/audiobuffer-to-wav) to skip a temporary array that would take about 110 MiB for five minutes at 48 kHz.
- **Rowshift** runs my JavaScript port of Simon Willison’s [csv-diff](https://github.com/simonw/csv-diff) in a web worker. The worker sends results to the table 50 rows at a time.
- **Chromatic Proof** builds on Lea Verou’s [Contrast Ratio](https://github.com/siege-media/contrast-ratio). I added a search for nearby passing shades so you can preview a fix before copying the CSS.
- **Pressmark** uses [Project Nayuki’s QR encoder](https://github.com/nayuki/QR-Code-generator). I added batch printing on A4 and US Letter. The QR code in the banner opens the tool that made it.
