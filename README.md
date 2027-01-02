[![Insolence — Open-source dev & AI tooling · 35 verified tools in Rust, TypeScript, Python and JavaScript](hero.svg)](https://insolencedev.github.io/)

I build open-source tools for auditing GitHub Actions workflows, catching SQL migration table locks, syncing cross-agent AI rules and MCP configs, inspecting binary hardening and entropy, guarding AI coding-agent hooks, keeping `.env` and system prompts in sync, animating interfaces with RK4 spring physics, running parallel Git hooks, testing MCP servers and AI clients, packing code into LLM context, profiling agent sessions, and catching API and bundle regressions. Every flagship below ships a zero-telemetry interactive browser studio alongside a local CLI or library guide.

**[Explore all 35 tools](https://insolencedev.github.io/)** · [Directory source](https://github.com/InsolenceDev/insolencedev.github.io)

<a href="https://insolencedev.github.io/">
  <picture>
    <source media="(max-width: 960px)" srcset="tools-mobile.svg">
    <img alt="35 tools by category. Developer tools 16, Work 8, Data and AI 5, Media 3, Design 3. Each icon represents one app." src="tools.svg" width="100%">
  </picture>
</a>

## Featured security, hooks & AI tools

**[actshield](https://github.com/InsolenceDev/actshield) · GitHub Actions security auditor, attack-path analyzer & safe auto-fixer (Rust)**<br>
Zero-external-crate Rust auditor (`~633 KiB` binary) checking 12 CI/CD supply-chain rules (`ACT001`–`ACT012`) across `.github/workflows/*.yml` and `action.yml`. On the bundled vulnerable fixture suite, it detects 18 findings (`24/100`, Grade F) and emits 11 deterministic YAML remediation patches (`59/100`, Grade D) while self-dogfooding clean (`100/100`, Grade A), with SARIF 2.1.0, a pre-commit hook, and `InsolenceDev/actshield@v0.1.0`. [Open the Attack-Surface Studio](https://insolencedev.github.io/actshield/) · [Animated demo](https://github.com/InsolenceDev/actshield/blob/main/docs/demo.gif) · [CLI quick start](https://github.com/InsolenceDev/actshield#quick-start) · [v0.1.0 binaries](https://github.com/InsolenceDev/actshield/releases/tag/v0.1.0)

**[miglock](https://github.com/InsolenceDev/miglock) · Multi-dialect SQL migration lock analyzer & zero-downtime rewriter (Rust)**<br>
Zero-external-crate Rust analyzer (`~383 KiB` binary) for **PostgreSQL**, **MySQL**, and **SQLite** migrations across 14 table-lock rules (`MIG001`–`MIG014`). Models per-statement locks (`ACCESS EXCLUSIVE`, `SHARE`, full table rewrites) — catching 10 blocking statements and 14 hazards in `001_unsafe_billing_pg.sql` and automatically rewriting them into a three-phase Expand → Validate & Backfill → Contract SQL plan, with SARIF 2.1.0 and a pre-commit hook. [Open the Lock-Impact Studio](https://insolencedev.github.io/miglock/) · [Animated demo](https://github.com/InsolenceDev/miglock/blob/main/docs/demo.gif) · [CLI quick start](https://github.com/InsolenceDev/miglock#quick-start) · [v0.1.0 binaries](https://github.com/InsolenceDev/miglock/releases/tag/v0.1.0)

**[rulesmith](https://github.com/InsolenceDev/rulesmith) · Cross-agent AI rules & MCP config drift auditor and JSON↔TOML compiler (TypeScript)**<br>
Zero-runtime-dependency TypeScript auditor and bi-directional sync CLI covering **6 instruction formats** (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/*.mdc`, Copilot, `.windsurfrules`, `GEMINI.md`) and **4 MCP config formats** (`.mcp.json`, `.cursor/mcp.json`, Claude Desktop, `.codex/config.toml`). Catches `RS001`–`RS005` rule drift, Cursor `globs:` feature loss, Codex TOML MCP drift, hardcoded `env` secrets, and `o200k` token bloat, with SARIF 2.1.0 and `InsolenceDev/rulesmith@v1`. [Open the Sync Studio](https://insolencedev.github.io/rulesmith/) · [Animated demo](https://github.com/InsolenceDev/rulesmith/blob/main/docs/demo.gif) · [CLI quick start](https://github.com/InsolenceDev/rulesmith#quick-start) · [v1.0.0 release](https://github.com/InsolenceDev/rulesmith/releases/tag/v1.0.0)

**[binshield](https://github.com/InsolenceDev/binshield) · Cross-platform binary hardening, Shannon entropy & release diff gate (Rust)**<br>
Zero-external-crate Rust analyzer (`~299 KiB` binary) inspecting **PE32/PE32+**, **ELF32/ELF64**, **Mach-O 64 / Universal Fat**, and **WebAssembly (`.wasm`)** for ASLR/DEP/CFG/PIE/RELRO/Canary/CodeSign mitigations, RWX sections, packed entropy (`>= 7.20` bits/byte), and leaked PDB/DWARF/SourceMap paths. `binshield diff` flags a `-76` point regression (`100 A → 24 F`, `.upx0` entropy `7.95`) with SARIF 2.1.0 and a client-side pure-JS drag-and-drop inspector. [Open the Binary Inspector](https://insolencedev.github.io/binshield/) · [Animated demo](https://github.com/InsolenceDev/binshield/blob/main/docs/demo.gif) · [CLI quick start](https://github.com/InsolenceDev/binshield#quick-start) · [v0.1.0 binaries](https://github.com/InsolenceDev/binshield/releases/tag/v0.1.0)

**[hookguard](https://github.com/InsolenceDev/hookguard) · Sub-millisecond safety hook engine for AI coding agents (Rust)**<br>
Zero-external-crate Rust firewall (`554 KiB` stripped binary) for **Claude Code**, **Codex CLI**, and **Cursor** `PreToolUse` / `PostToolUse` / `Stop` hooks. A token-aware shell and path parser evaluates 24 built-in rules across four security packs (`destructive-shell`, `secret-files`, `exfiltration`, `git-safety`), running the 22-case policy suite in ~2.5 ms (~112 us mean per event) with SARIF 2.1.0 CI output. [Open the Hook Policy Playground](https://insolencedev.github.io/hookguard/) · [Animated demo](https://github.com/InsolenceDev/hookguard/blob/main/docs/demo.gif) · [CLI quick start](https://github.com/InsolenceDev/hookguard#quick-start) · [v0.1.0 binaries](https://github.com/InsolenceDev/hookguard/releases/tag/v0.1.0)

**[envdrift](https://github.com/InsolenceDev/envdrift) · Static `.env`, Docker Compose & CI variable drift guard (Rust)**<br>
Zero-external-crate Rust guard (`540 KiB` binary) that scans TypeScript/JS, Python, Rust, Go, Docker Compose, and GitHub Actions against `.env.example` and `@type(...)` schemas. On `acme-stack`, it catches five undocumented variables, three schema errors, two dead keys, and a redacted secret leak in one pass, with a portable Git pre-commit hook and SARIF 2.1.0 GitHub Action. [Open the Drift Matrix](https://insolencedev.github.io/envdrift/) · [Animated demo](https://github.com/InsolenceDev/envdrift/blob/main/docs/demo.gif) · [CLI quick start](https://github.com/InsolenceDev/envdrift#quick-start) · [v0.1.0 binaries](https://github.com/InsolenceDev/envdrift/releases/tag/v0.1.0)

**[kinetic-hooks](https://github.com/InsolenceDev/kinetic-hooks) · RK4 spring physics & motion hooks library (TypeScript)**<br>
Zero-runtime-dependency library with 10 dual-API motion primitives — framework-agnostic DOM controllers (`kinetic-hooks/dom`, `7.89 KiB` gz) and React 18+ hooks (`kinetic-hooks/react`, `8.55 KiB` gz) backed by a pure substepped 4th-order Runge-Kutta core (`kinetic-hooks/core`, `3.45 KiB` gz): `useSpring`, `useMagnetic`, `useTilt3D`, `useSpotlight`, `useScrollProgress`, `useScrambleText`, `useStagger`, `useParallax`, `useInertiaDrag`, and `useReducedMotion`. [Open the Motion Lab](https://insolencedev.github.io/kinetic-hooks/) · [Animated demo](https://github.com/InsolenceDev/kinetic-hooks/blob/main/docs/demo.gif) · [React & Vanilla TS quick start](https://github.com/InsolenceDev/kinetic-hooks#quick-start) · [v1.0.0 release](https://github.com/InsolenceDev/kinetic-hooks/releases/tag/v1.0.0)

**[gitpulse](https://github.com/InsolenceDev/gitpulse) · Parallel staged-file Git hooks runner & CI gate (TypeScript)**<br>
Zero-runtime-dependency `pre-commit`, `commit-msg`, and `pre-push` orchestrator with backup-safe hook installation and built-in `GP001`–`GP006` guards for secret leaks, merge-conflict markers, oversized blobs, debug tokens, Conventional Commits, and glob-filtered tasks — shared identically between laptop hooks and [`InsolenceDev/gitpulse@v1`](https://github.com/InsolenceDev/gitpulse#github-action-insolencedevgitpulsev1) with SARIF 2.1.0 output. [Open the Pipeline Studio](https://insolencedev.github.io/gitpulse/) · [Animated demo](https://github.com/InsolenceDev/gitpulse/blob/main/docs/demo.gif) · [CLI quick start](https://github.com/InsolenceDev/gitpulse#quick-start) · [v1.0.0 release](https://github.com/InsolenceDev/gitpulse/releases/tag/v1.0.0)

**[promptdiff](https://github.com/InsolenceDev/promptdiff) · Semantic system-prompt diff & cache-prefix break analyzer (Python)**<br>
Zero-dependency Python 3.10+ analyzer for `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `SKILL.md`, and LLM system prompts. On the bundled PR fixture, a volatile sprint block at line 20 drops cache prefix retention to 23.4% (+$29.05/mo), introduces two contradictory directives, and renames `{{repo_root}}` — toggling bottom-reorder recovery lifts retention to 79.8%. Ships a pre-commit hook and `InsolenceDev/promptdiff@v0.1.0` Action. [Open the Prompt Diff Studio](https://insolencedev.github.io/promptdiff/) · [Animated demo](https://github.com/InsolenceDev/promptdiff/blob/main/docs/demo.gif) · [CLI reference](https://github.com/InsolenceDev/promptdiff#promptdiff-compare) · [v0.1.0 wheel](https://github.com/InsolenceDev/promptdiff/releases/tag/v0.1.0)

**[mcprobe](https://github.com/InsolenceDev/mcprobe) · Test MCP servers in CI (TypeScript)**<br>
The sample release candidate removes a tool, makes `approval_ticket` required, and narrows an enum: eight breaking changes in all. It also leaks three log lines onto stdout and adds 1,934 prompt tokens to every model turn. [Inspect the diff](https://insolencedev.github.io/mcprobe/) · [Run the failing check](https://github.com/InsolenceDev/mcprobe#try-a-live-failing-check-in-1-command) · [Gate PRs with `InsolenceDev/mcprobe@v1`](https://github.com/InsolenceDev/mcprobe#github-action-insolencedevmcprobev1)

**[ctxpack](https://github.com/InsolenceDev/ctxpack) · Pack a codebase for an LLM (Rust)**<br>
Skeleton mode keeps imports, types, signatures, and doc comments, cutting a sample payments repository from 6,009 to 2,512 tokens. Five secrets and two local paths are redacted before anything is printed. [Try the token budget](https://insolencedev.github.io/ctxpack/) · [Quick start](https://github.com/InsolenceDev/ctxpack#quick-start) · [v0.1.0 binaries](https://github.com/InsolenceDev/ctxpack/releases/tag/v0.1.0)

**[Traceflame](https://github.com/InsolenceDev/traceflame) · Profile AI coding-agent sessions (Python)**<br>
In an 18-turn Codex session, the prompt cache hit rate falls from 91.2% to 8.4% at turn 10, then the same pytest command fails three times in a row. The cleaner rerun costs 63% less. [Open the flamegraph](https://insolencedev.github.io/traceflame/) · [Quick start](https://github.com/InsolenceDev/traceflame#quick-start) · [v0.1.0 wheel](https://github.com/InsolenceDev/traceflame/releases/tag/v0.1.0)

**[Streamstub](https://github.com/InsolenceDev/streamstub) · Test an AI client offline**<br>
[Replay a rate limit](https://insolencedev.github.io/streamstub/) and step through the retry, chunk by chunk. Export the fixture and [run it against your client](https://github.com/InsolenceDev/streamstub#quick-start) on a local server.

**[Evaldelta](https://github.com/InsolenceDev/evaldelta) · Compare LLM evaluations**<br>
Both runs have 15 cases. The cheaper one replaces a case and fails three that used to pass. [Inspect the answers](https://insolencedev.github.io/evaldelta/) or [catch the regressions in CI](https://github.com/InsolenceDev/evaldelta#try-a-failing-run).

**[Schemashift](https://github.com/InsolenceDev/schemashift) · Review OpenAPI changes**<br>
Adding `refunded` to a response can break a client that only accepts three order states. [Find the source line](https://insolencedev.github.io/schemashift/) or [check your own specs](https://github.com/InsolenceDev/schemashift#try-it-locally).

**[Bundletrail](https://github.com/InsolenceDev/bundletrail) · Track JavaScript bundle size**<br>
One static import shrank the build by 17 bytes but added 53,693 bytes of JavaScript to the initial load. [Follow the import trail](https://insolencedev.github.io/bundletrail/) or [reproduce the change with esbuild](https://github.com/InsolenceDev/bundletrail#reproduce-the-regression).

Releases: [actshield v0.1.0](https://github.com/InsolenceDev/actshield/releases/tag/v0.1.0) · [miglock v0.1.0](https://github.com/InsolenceDev/miglock/releases/tag/v0.1.0) · [rulesmith v1.0.0](https://github.com/InsolenceDev/rulesmith/releases/tag/v1.0.0) · [binshield v0.1.0](https://github.com/InsolenceDev/binshield/releases/tag/v0.1.0) · [hookguard v0.1.0](https://github.com/InsolenceDev/hookguard/releases/tag/v0.1.0) · [envdrift v0.1.0](https://github.com/InsolenceDev/envdrift/releases/tag/v0.1.0) · [kinetic-hooks v1.0.0](https://github.com/InsolenceDev/kinetic-hooks/releases/tag/v1.0.0) · [gitpulse v1.0.0](https://github.com/InsolenceDev/gitpulse/releases/tag/v1.0.0) · [promptdiff v0.1.0](https://github.com/InsolenceDev/promptdiff/releases/tag/v0.1.0) · [mcprobe v1.0.0](https://github.com/InsolenceDev/mcprobe/releases/tag/v1.0.0) · [ctxpack v0.1.0](https://github.com/InsolenceDev/ctxpack/releases/tag/v0.1.0) · [Traceflame v0.1.0](https://github.com/InsolenceDev/traceflame/releases/tag/v0.1.0) · [Streamstub v1.0.0](https://github.com/InsolenceDev/streamstub/releases/tag/v1.0.0) · [Evaldelta v1.0.0](https://github.com/InsolenceDev/evaldelta/releases/tag/v1.0.0) · [Schemashift v1.0.0](https://github.com/InsolenceDev/schemashift/releases/tag/v1.0.0) · [Bundletrail v1.0.0](https://github.com/InsolenceDev/bundletrail/releases/tag/v1.0.0)

<details>
<summary><strong>541 tests in Node.js, TypeScript, Rust and Python and 29 Chrome CI suites passed</strong></summary>

Each link opens a green GitHub Actions run. The number beside each app counts its automated unit/integration tests: Node.js unless the language is named. The second column gives one example check from each Chrome CI suite; `actshield`, `binshield`, `ctxpack`, `envdrift`, `hookguard`, and `miglock` are Rust-only CI suites without Chrome, so their examples come from their Cargo/CLI tests.

| App (tests) | Example check |
| --- | --- |
| [actshield (19, Rust)](https://github.com/InsolenceDev/actshield/actions/runs/53231748076) | 12-rule workflow audit, safe auto-fix diff and self-dogfooding |
| [Billfold (8)](https://github.com/InsolenceDev/billfold/actions/runs/52600524423) | Page breaks in PDF invoices |
| [binshield (17, Rust)](https://github.com/InsolenceDev/binshield/actions/runs/53232111034) | PE/ELF/Mach-O/WASM hardening, entropy and release regression diff |
| [Branchview (8)](https://github.com/InsolenceDev/branchview/actions/runs/52603894584) | Saving a single JSON value |
| [Bundletrail (19)](https://github.com/InsolenceDev/bundletrail/actions/runs/52697576479) | Tracing a lazy import that became static |
| [Byteplot (15)](https://github.com/InsolenceDev/byteplot/actions/runs/52640712760) | Reopening a report offline |
| [Chromatic Proof (9)](https://github.com/InsolenceDev/chromatic-proof/actions/runs/52640690064) | CSS export after a color fix |
| [ctxpack (25, Rust)](https://github.com/InsolenceDev/ctxpack/actions/runs/52863079821) | Fitting a token budget by file priority |
| [Cuecraft (10)](https://github.com/InsolenceDev/cuecraft/actions/runs/52603967791) | SRT and WebVTT downloads |
| [Daybridge (11)](https://github.com/InsolenceDev/daybridge/actions/runs/52603928471) | Calendar times when clocks go back |
| [Draftpick (9)](https://github.com/InsolenceDev/draftpick/actions/runs/52635212130) | Merged text in the saved file |
| [envdrift (17, Rust)](https://github.com/InsolenceDev/envdrift/actions/runs/53224558692) | Polyglot `.env` drift, schema checks and secret redaction |
| [Evaldelta (30)](https://github.com/InsolenceDev/evaldelta/actions/runs/52698841935) | Highlighting a change from 14 to 30 days |
| [Folioshift (11)](https://github.com/InsolenceDev/folioshift/actions/runs/52636277638) | File contents after renaming |
| [gitpulse (10, TypeScript)](https://github.com/InsolenceDev/gitpulse/actions/runs/53223543139) | Parallel hook pipeline studio and axe-core checks |
| [hookguard (30, Rust)](https://github.com/InsolenceDev/hookguard/actions/runs/53223400993) | 22/22 `PreToolUse` policy regression suite and SARIF export |
| [Inklift (5)](https://github.com/InsolenceDev/inklift/actions/runs/52636295936) | Reading text from a crop |
| [Keepone (16)](https://github.com/InsolenceDev/keepone/actions/runs/52635268617) | Nested folders in the ZIP |
| [kinetic-hooks (20, TypeScript)](https://github.com/InsolenceDev/kinetic-hooks/actions/runs/53223515382) | Interactive RK4 Motion Lab and axe-core checks |
| [Leafbind (10)](https://github.com/InsolenceDev/leafbind/actions/runs/52640721776) | Text and page rotation in PDFs |
| [mcprobe (16, TypeScript)](https://github.com/InsolenceDev/mcprobe/actions/runs/52863069058) | SARIF 2.1.0 export from the inspector |
| [miglock (10, Rust)](https://github.com/InsolenceDev/miglock/actions/runs/53231785681) | Multi-dialect SQL lock detection and 3-phase zero-downtime rewrites |
| [Pixelhaul (10)](https://github.com/InsolenceDev/pixelhaul/actions/runs/52640737942) | Alpha after resizing |
| [Pressmark (12)](https://github.com/InsolenceDev/pressmark/actions/runs/52640690591) | Decoding 100 QR labels across ten sheets |
| [promptdiff (22, Python)](https://github.com/InsolenceDev/promptdiff/actions/runs/53223619410) | Zero-CDN Prompt Diff Studio headless Chrome DOM check |
| [Promptloom (7)](https://github.com/InsolenceDev/promptloom/actions/runs/52599335953) | File order in saved prompts |
| [Queryquay (8)](https://github.com/InsolenceDev/queryquay/actions/runs/52602764521) | 64-bit IDs in CSV exports |
| [Rowshift (21)](https://github.com/InsolenceDev/rowshift/actions/runs/52640706507) | Keeping the key when swapping files |
| [rulesmith (18, TypeScript)](https://github.com/InsolenceDev/rulesmith/actions/runs/53231814413) | Cross-agent Sync Studio, Codex TOML translation and axe-core checks |
| [Schemashift (38)](https://github.com/InsolenceDev/schemashift/actions/runs/52699511610) | Preserving 64-bit IDs in JSON reports |
| [Spendline (9)](https://github.com/InsolenceDev/spendline/actions/runs/52599275431) | Saving a single month as CSV |
| [Streamstub (22)](https://github.com/InsolenceDev/streamstub/actions/runs/52696072512) | Saving a retry fixture after HTTP 429 |
| [Traceflame (21, Python)](https://github.com/InsolenceDev/traceflame/actions/runs/52863100319) | The turn 10 cache bust in the rendered report |
| [Veilshot (10)](https://github.com/InsolenceDev/veilshot/actions/runs/52635298309) | Every pixel in a redacted PNG |
| [Wavecut (18)](https://github.com/InsolenceDev/wavecut/actions/runs/52640722964) | Fades and gain across 48,000 samples |

The [directory has its own test run](https://github.com/InsolenceDev/insolencedev.github.io/actions/runs/53233237493) with seven Node.js tests and Chrome checks for search, previews, offline packaging and accessibility across all 35 entries.

</details>

## Other projects

**[Veilshot](https://insolencedev.github.io/veilshot/) · Screenshot redaction**<br>
Cover the booking code on a train ticket and save the PNG. To catch gaps at the edges of a redaction, my [browser test](https://github.com/InsolenceDev/veilshot/blob/764daee3e86db4f87f4f492641f9359a1af3543b/scripts/browser.js#L156-L171) checks all 25,088 pixels in a separate 224 × 112 image.

**[Draftpick](https://insolencedev.github.io/draftpick/) · Text comparison**<br>
One draft says 6:30 and the other says 7:15. I [grouped each time into a single edit](https://github.com/InsolenceDev/draftpick/blob/040e65bff5afa1c48bc8a644a08a6ff87bf301ce/src/core.js#L32-L51) before comparing the drafts with [jsdiff](https://github.com/kpdecker/jsdiff). That keeps you from accidentally creating a third time, like 6:15.

**[Wavecut](https://insolencedev.github.io/wavecut/) · Audio editing**<br>
I adapted [Jam3’s WAV encoder](https://github.com/Experience-Monks/audiobuffer-to-wav) to write stereo samples directly into the output. For five minutes of audio at 48 kHz, that skips a temporary array of about 110 MiB. [See how the encoder handles all 65,536 signed 16-bit values](https://github.com/InsolenceDev/wavecut/blob/ec329256bc62243ea0845b4e1f51d2cc5fb15e40/test/audio.test.js#L153-L160).

## Languages in my projects

- **Rust** · [binshield parses PE32/PE32+ headers, mitigations and section flags](https://github.com/InsolenceDev/binshield/blob/7420363fbe7693f95f60e91f6257e8b890536b54/src/pe.rs#L36-L108) with zero external crates, [actshield builds AST-aware YAML auto-fix plans](https://github.com/InsolenceDev/actshield/blob/6af3be228036438cd1840788244649f2c867f75d/src/fix.rs#L56-L95), [hookguard evaluates parsed shell segments against built-in policy packs and allowlists](https://github.com/InsolenceDev/hookguard/blob/1d2ed3251ec4261679540da8c1ee0f2dc200b3bc/src/engine.rs#L30-L89), and [ctxpack fits a token budget in two passes](https://github.com/InsolenceDev/ctxpack/blob/5d9d5a532c9574fe40e6ef80f55d41fb30fbcbbc/src/budget.rs#L235-L278).
- **TypeScript** · [rulesmith parses dotted and quoted TOML keys without dependencies](https://github.com/InsolenceDev/rulesmith/blob/ff539b99d3dc7d98bea85a92e14c67456838df33/src/parsers/toml.ts#L48-L107), [kinetic-hooks integrates a substepped 4th-order Runge-Kutta spring oscillator](https://github.com/InsolenceDev/kinetic-hooks/blob/f139cea74052e6931950f6ea5cf99c00d36313ad/src/core/spring.ts#L129-L163), and [mcprobe treats a narrowed enum as a breaking change](https://github.com/InsolenceDev/mcprobe/blob/fbbc1bed832731b3150b589e071fd7aa499b94b1/src/core/schema.ts#L101-L118).
- **Python** · [promptdiff computes exact prompt-cache prefix divergence and preserved-token invariants](https://github.com/InsolenceDev/promptdiff/blob/9e612ee8411759d099562d8d59e03e0f30898224/src/promptdiff/diff.py#L46-L106), while [Traceflame flags a prompt cache bust](https://github.com/InsolenceDev/traceflame/blob/d6feb61d8393386394168df36cf21f4e4ec9091e/src/traceflame/analyze.py#L111-L133) when the hit rate drops at least 25 points below the previous warm turn.
- **JavaScript** · [Keepone compares files byte by byte](https://github.com/InsolenceDev/keepone/blob/834fb6542264435e9eaa33acc92fb5482aa72a47/src/core.js#L30-L43) in a web worker.
- **HTML** · [Veilshot’s labeled controls](https://github.com/InsolenceDev/veilshot/blob/764daee3e86db4f87f4f492641f9359a1af3543b/src/index.html#L96-L127) let you position redactions with a keyboard.
- **CSS** · [Pressmark’s print styles](https://github.com/InsolenceDev/pressmark/blob/920029110ae7ee49b191202718b7889048d5d5b6/src/style.css#L239-L244) put each sheet of QR labels on a separate page.
- **SQL** · [miglock splits blocking DDL into Expand, Validate and Contract SQL phases](https://github.com/InsolenceDev/miglock/blob/a027f091231abc507ff34823e894a7c9477ba085/src/rewrite.rs#L94-L120), while [Queryquay’s SQLite queries](https://github.com/InsolenceDev/queryquay/blob/f336e19b76c7ee03d427962feea932ae955ad3b5/src/core.js#L9-L38) join shipments with ports and calculate cargo shares.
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
- **Pressmark** uses [Project Nayuki’s QR encoder](https://github.com/nayuki/QR-Code-generator). I added batch printing on A4 and US Letter. The QR code in [the legacy banner](banner.svg) opens the tool that made it.

</details>

[Artwork and icon credits](NOTICE.md)
