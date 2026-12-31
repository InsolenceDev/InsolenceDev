[![Insolence — a pair of arrows, overlapping color swatches, and a QR code that opens Pressmark](banner.svg)](https://insolencedev.github.io/pressmark/)

I build open-source tools for testing AI clients and MCP servers, packing code into LLM context, profiling coding-agent sessions and catching API and bundle regressions. Each of the seven tools below has a browser demo and a command-line guide.

**[Explore all 26 tools](https://insolencedev.github.io/)** · [Directory source](https://github.com/InsolenceDev/insolencedev.github.io)

<a href="https://insolencedev.github.io/">
  <picture>
    <source media="(max-width: 960px)" srcset="tools-mobile.svg">
    <img alt="26 tools by category. Developer tools 7, Work 8, Data and AI 5, Media 3, Design 3. Each icon represents one app." src="tools.svg" width="100%">
  </picture>
</a>

## Developer and AI tools

**[mcprobe](https://github.com/InsolenceDev/mcprobe) · Test MCP servers in CI**<br>
The sample release candidate removes a tool, makes `approval_ticket` required and narrows an enum: eight breaking changes in all. It also leaks three log lines onto stdout and adds 1,934 prompt tokens to every model turn. [Inspect the diff](https://insolencedev.github.io/mcprobe/), [run the failing check](https://github.com/InsolenceDev/mcprobe#try-a-live-failing-check-in-1-command) or [gate pull requests with `InsolenceDev/mcprobe@v1`](https://github.com/InsolenceDev/mcprobe#github-action-insolencedevmcprobev1).

**[ctxpack](https://github.com/InsolenceDev/ctxpack) · Pack a codebase for an LLM**<br>
Skeleton mode keeps imports, types, signatures and doc comments, cutting a sample payments repository from 6,009 to 2,512 tokens. Five secrets and two local paths are redacted before anything is printed. [Try the token budget](https://insolencedev.github.io/ctxpack/) or [download the zero-dependency binary](https://github.com/InsolenceDev/ctxpack/releases/tag/v0.1.0) for Linux, macOS or Windows.

**[Traceflame](https://github.com/InsolenceDev/traceflame) · Profile AI coding-agent sessions**<br>
In an 18-turn Codex session, the prompt cache hit rate falls from 91.2% to 8.4% at turn 10, then the same pytest command fails three times in a row. The cleaner rerun costs 63% less. [Open the flamegraph](https://insolencedev.github.io/traceflame/) or [install the wheel](https://github.com/InsolenceDev/traceflame/releases/tag/v0.1.0) and point it at your own Codex or Claude Code logs.

**[Streamstub](https://github.com/InsolenceDev/streamstub) · Test an AI client offline**<br>
[Replay a rate limit](https://insolencedev.github.io/streamstub/) and step through the retry, chunk by chunk. Export the fixture and [run it against your client](https://github.com/InsolenceDev/streamstub#quick-start) on a local server.

**[Evaldelta](https://github.com/InsolenceDev/evaldelta) · Compare LLM evaluations**<br>
Both runs have 15 cases. The cheaper one replaces a case and fails three that used to pass. [Inspect the answers](https://insolencedev.github.io/evaldelta/) or [catch the regressions in CI](https://github.com/InsolenceDev/evaldelta#try-a-failing-run).

**[Schemashift](https://github.com/InsolenceDev/schemashift) · Review OpenAPI changes**<br>
Adding `refunded` to a response can break a client that only accepts three order states. [Find the source line](https://insolencedev.github.io/schemashift/) or [check your own specs](https://github.com/InsolenceDev/schemashift#try-it-locally).

**[Bundletrail](https://github.com/InsolenceDev/bundletrail) · Track JavaScript bundle size**<br>
One static import shrank the build by 17 bytes but added 53,693 bytes of JavaScript to the initial load. [Follow the import trail](https://insolencedev.github.io/bundletrail/) or [reproduce the change with esbuild](https://github.com/InsolenceDev/bundletrail#reproduce-the-regression).

Releases: [mcprobe v1.0.0](https://github.com/InsolenceDev/mcprobe/releases/tag/v1.0.0) · [ctxpack v0.1.0](https://github.com/InsolenceDev/ctxpack/releases/tag/v0.1.0) · [Traceflame v0.1.0](https://github.com/InsolenceDev/traceflame/releases/tag/v0.1.0) · [Streamstub v1.0.0](https://github.com/InsolenceDev/streamstub/releases/tag/v1.0.0) · [Evaldelta v1.0.0](https://github.com/InsolenceDev/evaldelta/releases/tag/v1.0.0) · [Schemashift v1.0.0](https://github.com/InsolenceDev/schemashift/releases/tag/v1.0.0) · [Bundletrail v1.0.0](https://github.com/InsolenceDev/bundletrail/releases/tag/v1.0.0)

<details>
<summary><strong>378 tests in Node.js, Rust and Python and 25 Chrome suites passed</strong></summary>

Each link opens a GitHub Actions run. The number beside each app counts its tests: Node.js unless the language is named. The second column gives one example from each Chrome suite. ctxpack has no Chrome suite, so its example comes from the Rust tests.

| App (tests) | Example check |
| --- | --- |
| [Billfold (8)](https://github.com/InsolenceDev/billfold/actions/runs/52600524423) | Page breaks in PDF invoices |
| [Branchview (8)](https://github.com/InsolenceDev/branchview/actions/runs/52603894584) | Saving a single JSON value |
| [Bundletrail (19)](https://github.com/InsolenceDev/bundletrail/actions/runs/52697576479) | Tracing a lazy import that became static |
| [Byteplot (15)](https://github.com/InsolenceDev/byteplot/actions/runs/52640712760) | Reopening a report offline |
| [Chromatic Proof (9)](https://github.com/InsolenceDev/chromatic-proof/actions/runs/52640690064) | CSS export after a color fix |
| [ctxpack (25, Rust)](https://github.com/InsolenceDev/ctxpack/actions/runs/52863079821) | Fitting a token budget by file priority |
| [Cuecraft (10)](https://github.com/InsolenceDev/cuecraft/actions/runs/52603967791) | SRT and WebVTT downloads |
| [Daybridge (11)](https://github.com/InsolenceDev/daybridge/actions/runs/52603928471) | Calendar times when clocks go back |
| [Draftpick (9)](https://github.com/InsolenceDev/draftpick/actions/runs/52635212130) | Merged text in the saved file |
| [Evaldelta (30)](https://github.com/InsolenceDev/evaldelta/actions/runs/52698841935) | Highlighting a change from 14 to 30 days |
| [Folioshift (11)](https://github.com/InsolenceDev/folioshift/actions/runs/52636277638) | File contents after renaming |
| [Inklift (5)](https://github.com/InsolenceDev/inklift/actions/runs/52636295936) | Reading text from a crop |
| [Keepone (16)](https://github.com/InsolenceDev/keepone/actions/runs/52635268617) | Nested folders in the ZIP |
| [Leafbind (10)](https://github.com/InsolenceDev/leafbind/actions/runs/52640721776) | Text and page rotation in PDFs |
| [mcprobe (16, TypeScript)](https://github.com/InsolenceDev/mcprobe/actions/runs/52863069058) | SARIF 2.1.0 export from the inspector |
| [Pixelhaul (10)](https://github.com/InsolenceDev/pixelhaul/actions/runs/52640737942) | Alpha after resizing |
| [Pressmark (12)](https://github.com/InsolenceDev/pressmark/actions/runs/52640690591) | Decoding 100 QR labels across ten sheets |
| [Promptloom (7)](https://github.com/InsolenceDev/promptloom/actions/runs/52599335953) | File order in saved prompts |
| [Queryquay (8)](https://github.com/InsolenceDev/queryquay/actions/runs/52602764521) | 64-bit IDs in CSV exports |
| [Rowshift (21)](https://github.com/InsolenceDev/rowshift/actions/runs/52640706507) | Keeping the key when swapping files |
| [Schemashift (38)](https://github.com/InsolenceDev/schemashift/actions/runs/52699511610) | Preserving 64-bit IDs in JSON reports |
| [Spendline (9)](https://github.com/InsolenceDev/spendline/actions/runs/52599275431) | Saving a single month as CSV |
| [Streamstub (22)](https://github.com/InsolenceDev/streamstub/actions/runs/52696072512) | Saving a retry fixture after HTTP 429 |
| [Traceflame (21, Python)](https://github.com/InsolenceDev/traceflame/actions/runs/52863100319) | The turn 10 cache bust in the rendered report |
| [Veilshot (10)](https://github.com/InsolenceDev/veilshot/actions/runs/52635298309) | Every pixel in a redacted PNG |
| [Wavecut (18)](https://github.com/InsolenceDev/wavecut/actions/runs/52640722964) | Fades and gain across 48,000 samples |

The [directory has its own test run](https://github.com/InsolenceDev/insolencedev.github.io/actions/runs/52866185575) with seven Node.js tests and Chrome checks for search, previews and accessibility.

</details>

## Other projects

**[Veilshot](https://insolencedev.github.io/veilshot/) · Screenshot redaction**<br>
Cover the booking code on a train ticket and save the PNG. To catch gaps at the edges of a redaction, my [browser test](https://github.com/InsolenceDev/veilshot/blob/764daee3e86db4f87f4f492641f9359a1af3543b/scripts/browser.js#L156-L171) checks all 25,088 pixels in a separate 224 × 112 image.

**[Draftpick](https://insolencedev.github.io/draftpick/) · Text comparison**<br>
One draft says 6:30 and the other says 7:15. I [grouped each time into a single edit](https://github.com/InsolenceDev/draftpick/blob/040e65bff5afa1c48bc8a644a08a6ff87bf301ce/src/core.js#L32-L51) before comparing the drafts with [jsdiff](https://github.com/kpdecker/jsdiff). That keeps you from accidentally creating a third time, like 6:15.

**[Wavecut](https://insolencedev.github.io/wavecut/) · Audio editing**<br>
I adapted [Jam3’s WAV encoder](https://github.com/Experience-Monks/audiobuffer-to-wav) to write stereo samples directly into the output. For five minutes of audio at 48 kHz, that skips a temporary array of about 110 MiB. [See how the encoder handles all 65,536 signed 16-bit values](https://github.com/InsolenceDev/wavecut/blob/ec329256bc62243ea0845b4e1f51d2cc5fb15e40/test/audio.test.js#L153-L160).

## Languages in my projects

- **TypeScript** · [mcprobe treats a narrowed enum as a breaking change](https://github.com/InsolenceDev/mcprobe/blob/fbbc1bed832731b3150b589e071fd7aa499b94b1/src/core/schema.ts#L101-L118) and compares enum values as normalized JSON, so reordered object keys don’t count as a removal.
- **Rust** · [ctxpack fits a token budget in two passes](https://github.com/InsolenceDev/ctxpack/blob/5d9d5a532c9574fe40e6ef80f55d41fb30fbcbbc/src/budget.rs#L235-L278). It turns the lowest-priority files into skeletons first and drops files only when that isn’t enough.
- **Python** · [Traceflame flags a prompt cache bust](https://github.com/InsolenceDev/traceflame/blob/d6feb61d8393386394168df36cf21f4e4ec9091e/src/traceflame/analyze.py#L111-L133) when the hit rate drops at least 25 points below the previous warm turn, then prices the cached tokens that were lost.
- **JavaScript** · [Keepone compares files byte by byte](https://github.com/InsolenceDev/keepone/blob/834fb6542264435e9eaa33acc92fb5482aa72a47/src/core.js#L30-L43) in a web worker.
- **HTML** · [Veilshot’s labeled controls](https://github.com/InsolenceDev/veilshot/blob/764daee3e86db4f87f4f492641f9359a1af3543b/src/index.html#L96-L127) let you position redactions with a keyboard.
- **CSS** · [Pressmark’s print styles](https://github.com/InsolenceDev/pressmark/blob/920029110ae7ee49b191202718b7889048d5d5b6/src/style.css#L239-L244) put each sheet of QR labels on a separate page.
- **SQL** · [Queryquay’s SQLite queries](https://github.com/InsolenceDev/queryquay/blob/f336e19b76c7ee03d427962feea932ae955ad3b5/src/core.js#L9-L38) join shipments with ports and calculate cargo shares.
- **Python for testing** · [Rowshift’s comparison script](https://github.com/InsolenceDev/rowshift/blob/d8b93ed259e1a12138fcc077a8ff38c72850d7b4/scripts/parity.py#L26-L53) checks my JavaScript port against [csv-diff](https://github.com/simonw/csv-diff) on 500 generated cases.

<details>
<summary><strong>19 more tools for work, data, media and design</strong></summary>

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
