[![Insolence — a pair of arrows, overlapping color swatches, and a QR code that opens Pressmark](banner.svg)](https://insolencedev.github.io/pressmark/)

I build open-source browser tools for files you might hesitate to upload, like bank statements, screenshots and rough drafts. Try a built-in example or use your own files. They stay on your device.

**[Explore all 19 tools](https://insolencedev.github.io/)** · [Directory source](https://github.com/InsolenceDev/insolencedev.github.io)

<a href="https://insolencedev.github.io/">
  <picture>
    <source media="(max-width: 960px)" srcset="tools-mobile.svg">
    <img alt="19 tools by category. Work 8, Data and AI 5, Media 3, Design 3. Each icon represents one app." src="tools.svg" width="100%">
  </picture>
</a>

<details>
<summary><strong>207 Node.js tests and 19 Chrome suites passed</strong></summary>

Each link opens a GitHub Actions run. The number beside each app counts its Node.js tests. The second column gives one example from each Chrome suite.

| App (tests) | Checked in Chrome |
| --- | --- |
| [Billfold (8)](https://github.com/InsolenceDev/billfold/actions/runs/52600524423) | Page breaks in PDF invoices |
| [Branchview (8)](https://github.com/InsolenceDev/branchview/actions/runs/52603894584) | Saving a single JSON value |
| [Byteplot (15)](https://github.com/InsolenceDev/byteplot/actions/runs/52640712760) | Reopening a report offline |
| [Chromatic Proof (9)](https://github.com/InsolenceDev/chromatic-proof/actions/runs/52640690064) | CSS export after a color fix |
| [Cuecraft (10)](https://github.com/InsolenceDev/cuecraft/actions/runs/52603967791) | SRT and WebVTT downloads |
| [Daybridge (11)](https://github.com/InsolenceDev/daybridge/actions/runs/52603928471) | Calendar times when clocks go back |
| [Draftpick (9)](https://github.com/InsolenceDev/draftpick/actions/runs/52635212130) | Merged text in the saved file |
| [Folioshift (11)](https://github.com/InsolenceDev/folioshift/actions/runs/52636277638) | File contents after renaming |
| [Inklift (5)](https://github.com/InsolenceDev/inklift/actions/runs/52636295936) | Reading text from a crop |
| [Keepone (16)](https://github.com/InsolenceDev/keepone/actions/runs/52635268617) | Nested folders in the ZIP |
| [Leafbind (10)](https://github.com/InsolenceDev/leafbind/actions/runs/52640721776) | Text and page rotation in PDFs |
| [Pixelhaul (10)](https://github.com/InsolenceDev/pixelhaul/actions/runs/52640737942) | Alpha after resizing |
| [Pressmark (12)](https://github.com/InsolenceDev/pressmark/actions/runs/52640690591) | Decoding 100 QR labels across ten sheets |
| [Promptloom (7)](https://github.com/InsolenceDev/promptloom/actions/runs/52599335953) | File order in saved prompts |
| [Queryquay (8)](https://github.com/InsolenceDev/queryquay/actions/runs/52602764521) | 64-bit IDs in CSV exports |
| [Rowshift (21)](https://github.com/InsolenceDev/rowshift/actions/runs/52640706507) | Keeping the key when swapping files |
| [Spendline (9)](https://github.com/InsolenceDev/spendline/actions/runs/52599275431) | Saving a single month as CSV |
| [Veilshot (10)](https://github.com/InsolenceDev/veilshot/actions/runs/52635298309) | Every pixel in a redacted PNG |
| [Wavecut (18)](https://github.com/InsolenceDev/wavecut/actions/runs/52640722964) | Fades and gain across 48,000 samples |

</details>

## Selected projects

**[Veilshot](https://insolencedev.github.io/veilshot/) · Screenshot redaction**<br>
Cover the booking code on a train ticket and save the PNG. To catch gaps at the edges of a redaction, my [browser test](https://github.com/InsolenceDev/veilshot/blob/764daee3e86db4f87f4f492641f9359a1af3543b/scripts/browser.js#L156-L171) checks all 25,088 pixels in a separate 224 × 112 image.

**[Draftpick](https://insolencedev.github.io/draftpick/) · Text comparison**<br>
One draft says 6:30 and the other says 7:15. I [grouped each time into a single edit](https://github.com/InsolenceDev/draftpick/blob/040e65bff5afa1c48bc8a644a08a6ff87bf301ce/src/core.js#L32-L51) before comparing the drafts with [jsdiff](https://github.com/kpdecker/jsdiff). That keeps you from accidentally creating a third time, like 6:15.

**[Wavecut](https://insolencedev.github.io/wavecut/) · Audio editing**<br>
I adapted [Jam3’s WAV encoder](https://github.com/Experience-Monks/audiobuffer-to-wav) to write stereo samples directly into the output. For five minutes of audio at 48 kHz, that skips a temporary array of about 110 MiB. [See how the encoder handles all 65,536 signed 16-bit values](https://github.com/InsolenceDev/wavecut/blob/ec329256bc62243ea0845b4e1f51d2cc5fb15e40/test/audio.test.js#L153-L160).

## Languages in my projects

- **JavaScript** · [Keepone compares files byte by byte](https://github.com/InsolenceDev/keepone/blob/834fb6542264435e9eaa33acc92fb5482aa72a47/src/core.js#L30-L43) in a web worker.
- **HTML** · [Veilshot’s labeled controls](https://github.com/InsolenceDev/veilshot/blob/764daee3e86db4f87f4f492641f9359a1af3543b/src/index.html#L96-L127) let you position redactions with a keyboard.
- **CSS** · [Pressmark’s print styles](https://github.com/InsolenceDev/pressmark/blob/920029110ae7ee49b191202718b7889048d5d5b6/src/style.css#L239-L244) put each sheet of QR labels on a separate page.
- **SQL** · [Queryquay’s SQLite queries](https://github.com/InsolenceDev/queryquay/blob/f336e19b76c7ee03d427962feea932ae955ad3b5/src/core.js#L9-L38) join shipments with ports and calculate cargo shares.
- **Python for testing** · [Rowshift’s comparison script](https://github.com/InsolenceDev/rowshift/blob/d8b93ed259e1a12138fcc077a8ff38c72850d7b4/scripts/parity.py#L26-L53) checks my JavaScript port against [csv-diff](https://github.com/simonw/csv-diff) on 500 generated cases.

<details>
<summary><strong>All 19 repositories and live examples</strong></summary>

Each project name links to its code. The link beside it opens a working example.

### Work

- **[Keepone](https://github.com/InsolenceDev/keepone)** finds exact duplicates. [Reduce twelve files to seven](https://insolencedev.github.io/keepone/).
- **[Folioshift](https://github.com/InsolenceDev/folioshift)** renames files in batches. [Number six coastal prints](https://insolencedev.github.io/folioshift/).
- **[Draftpick](https://github.com/InsolenceDev/draftpick)** merges individual edits. [Keep the original meeting time](https://insolencedev.github.io/draftpick/).
- **[Inklift](https://github.com/InsolenceDev/inklift)** reads printed English from images. [Extract text from a sailing flyer](https://insolencedev.github.io/inklift/).
- **[Leafbind](https://github.com/InsolenceDev/leafbind)** merges and rearranges PDFs. [Make a booklet from two field guides](https://insolencedev.github.io/leafbind/).
- **[Billfold](https://github.com/InsolenceDev/billfold)** creates PDF invoices with reusable drafts. [Edit a studio invoice](https://insolencedev.github.io/billfold/).
- **[Spendline](https://github.com/InsolenceDev/spendline)** groups bank CSV transactions by category. [Review May’s grocery spending](https://insolencedev.github.io/spendline/).
- **[Daybridge](https://github.com/InsolenceDev/daybridge)** finds shared working hours across time zones. [Plan a four-city meeting](https://insolencedev.github.io/daybridge/).

### Data & AI

- **[Queryquay](https://github.com/InsolenceDev/queryquay)** runs SQL on CSV and SQLite files. [Compare cargo across ten ports](https://insolencedev.github.io/queryquay/).
- **[Branchview](https://github.com/InsolenceDev/branchview)** searches JSON and exports individual branches. [Explore weather station readings](https://insolencedev.github.io/branchview/).
- **[Promptloom](https://github.com/InsolenceDev/promptloom)** builds prompts from files and counts tokens. [Trim a launch brief to fit a budget](https://insolencedev.github.io/promptloom/).
- **[Rowshift](https://github.com/InsolenceDev/rowshift)** compares CSV files by ID. [Find what went on backorder in April](https://insolencedev.github.io/rowshift/).
- **[Byteplot](https://github.com/InsolenceDev/byteplot)** maps disk usage. [Compare two folder scans](https://insolencedev.github.io/byteplot/) or [run the CLI](https://github.com/InsolenceDev/byteplot#command-line).

### Media

- **[Pixelhaul](https://github.com/InsolenceDev/pixelhaul)** resizes and compresses photos in batches. [Check the detail in a Zion Canyon photo](https://insolencedev.github.io/pixelhaul/).
- **[Cuecraft](https://github.com/InsolenceDev/cuecraft)** edits SRT and WebVTT subtitles. [Retime captions for a balloon flight](https://insolencedev.github.io/cuecraft/).
- **[Wavecut](https://github.com/InsolenceDev/wavecut)** trims audio and adds fades. [Export nine seconds of surf as a WAV](https://insolencedev.github.io/wavecut/).

### Design

- **[Veilshot](https://github.com/InsolenceDev/veilshot)** covers private details in screenshots. [Redact a train ticket](https://insolencedev.github.io/veilshot/).
- **[Chromatic Proof](https://github.com/InsolenceDev/chromatic-proof)** checks WCAG color contrast. [Fix a shade just below AA](https://insolencedev.github.io/chromatic-proof/#777777-on-FFFFFF/article).
- **[Pressmark](https://github.com/InsolenceDev/pressmark)** turns spreadsheets into QR labels. [Lay out ten labels on one sheet](https://insolencedev.github.io/pressmark/).

</details>

<details>
<summary><strong>More open-source projects I built on</strong></summary>

- **Queryquay** runs [SQLite in WebAssembly](https://github.com/sql-js/sql.js). I built a [CSV importer](https://github.com/InsolenceDev/queryquay/blob/f336e19b76c7ee03d427962feea932ae955ad3b5/src/core.js) that keeps leading zeros and long IDs intact. Opening another file starts a separate worker so a failed import leaves the previous database available.
- **Inklift** uses [Tesseract.js](https://github.com/naptha/tesseract.js) to read printed English. I added keyboard and pointer controls for cropping. Inklift scans the full image when you open it. Choose **Read crop** to scan just the selected area again.
- **Rowshift** runs my JavaScript port of Simon Willison’s [csv-diff](https://github.com/simonw/csv-diff) in a web worker. The worker sends results to the table 50 rows at a time.
- **Chromatic Proof** builds on Lea Verou’s [Contrast Ratio](https://github.com/siege-media/contrast-ratio). I added a search for nearby passing shades so you can preview a fix before copying the CSS.
- **Pressmark** uses [Project Nayuki’s QR encoder](https://github.com/nayuki/QR-Code-generator). I added batch printing on A4 and US Letter. The QR code in the banner opens the tool that made it.

</details>

[Artwork and icon credits](NOTICE.md)
