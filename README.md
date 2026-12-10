<div align="center">

<h1>🌀 Tokenmill</h1>

**Lossless compression of the input payload you are about to send**

Rewrites tool output, shell output, file contents, logs, JSON and tables through a tournament of 63 lossless codecs — byte-exact or data-exact, verified before it is applied, never silently lossy. An OpenCode plugin keeps system-prompt prefixes cache-stable, and a read-only session-store importer builds redacted corpora for the codec benchmark.

[![Go](https://img.shields.io/badge/Go-1.26-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-pure--Go-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://gitlab.com/cznic/sqlite)
[![tiktoken](https://img.shields.io/badge/tiktoken-o200k__base-000000?style=for-the-badge&logo=openai&logoColor=white)](https://github.com/openai/tiktoken)
[![TypeScript](https://img.shields.io/badge/TypeScript-7.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Bun](https://img.shields.io/badge/Bun-1.3-FBF0DF?style=for-the-badge&logo=bun&logoColor=black)](https://bun.sh/)
[![CI](https://img.shields.io/github/actions/workflow/status/4q4r/tokenmill/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/4q4r/tokenmill/actions/workflows/ci.yml)

[![Last commit](https://img.shields.io/github/last-commit/4q4r/tokenmill?style=flat-square&logo=github&logoColor=white)](https://github.com/4q4r/tokenmill/commits/main)
[![Repo size](https://img.shields.io/github/repo-size/4q4r/tokenmill?style=flat-square&logo=github&logoColor=white)](https://github.com/4q4r/tokenmill)
[![Platform](https://img.shields.io/badge/Platform-linux%20any%20arch-4C1?style=flat-square&logo=linux&logoColor=white)](https://github.com/4q4r/tokenmill)
[![License](https://img.shields.io/badge/License-MIT-3DA639?style=flat-square&logo=opensourceinitiative&logoColor=white)](LICENSE)

[Architecture](#-system-architecture) · [Techniques](#-lossless-techniques) · [Benchmarks](#-measured-performance) · [Security](#-security) · [Quick Start](#-quick-start)

</div>

---

## 📑 Table of Contents

- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [Core Modules](#-core-modules)
- [Lossless Techniques](#-lossless-techniques)
- [Measured Performance](#-measured-performance)
- [Security](#-security)
- [Configuration](#-configuration)
- [Quick Start](#-quick-start)
- [Testing](#-testing)
- [License](#-license)

---

## 🗺️ System Architecture

```mermaid
flowchart TB
    subgraph Source["Input payload — the side that is compressed"]
        Tool["Tool result\nshell output, file, log"]
        Struct["JSON, tables, stack traces"]
    end

    subgraph Compress["rewrite path (Go CLI)"]
        T["Tournament\ndetect → estimate → encode → verify"] --> Gate{"verified savings\nclear both gates?"}
        Gate -- yes --> Out["Rewritten payload\nbyte-exact or data-exact"]
        Gate -- no --> Pass["Original bytes\nunchanged"]
    end

    subgraph Cache["prefix-cache path (OpenCode plugin)"]
        Sys["System content"] --> Stabilize["Move leading standalone\nmetadata after stable blocks"]
    end

    subgraph Bench["benchmark data (offline, not a pipeline stage)"]
        OC[(OpenCode SQLite)] --> Imp["corpus importer\nread-only + redaction"]
        CL[(Claude JSONL)] --> Imp
        CX[(Codex JSONL)] --> Imp
        Imp --> Corpus["corpus.jsonl\n0600, redacted"]
        Corpus -.->|dataset| Rating["cmd/rating\nbenchmark harness"]
    end

    Tool --> T
    Struct --> T
    Out --> Model["Next model request"]
    Pass --> Model
    Stabilize --> Model
    Out --> Stats["tracking.db\ntokens saved"] --> Gain["tokenmill gain"]
```

Request flow.

The rewrite path, for a payload you are about to send:

1. The tournament estimates every candidate codec on the payload and keeps the
   most promising ones.
2. Each candidate encodes and verifies its own output — byte-exact for plain
   text, data-exact for canonical JSON.
3. A codec is applied only when the verified savings clear both gates
   (`minSavingsTokens` and `minSavingsPercent`); otherwise the original text
   is sent unchanged.
4. Applied rewrites are recorded in `tracking.db`, which `tokenmill gain`
   reports.

The prefix-cache path, in the OpenCode plugin:

1. `experimental.chat.system.transform` inspects the system blocks of the
   outgoing request.
2. Leading blocks and leading lines that consist only of narrowly recognized
   metadata (ISO dates, timestamps, UUIDs, request/trace IDs) move behind the
   stable content, so the prefix the provider cached does not shift.
3. Fenced blocks, indented lines and prose are left byte-for-byte unchanged.
   The hook fails open, and the plugin disables itself when the `tokenmill`
   binary is not on `PATH`.

The corpus path, which runs offline and separately:

1. Discovery resolves a session store through a per-source path allowlist and
   snapshots it (content hash, inode, companions).
2. Records are read inside a read-only transaction on that snapshot; a source
   that changes mid-read fails the import closed.
3. Credential-shaped fields are redacted recursively before they can reach the
   writer; values that survive redaction are journaled instead of published.
4. The writer publishes all-or-nothing with a single no-clobber link from an
   anonymous `0600` temporary.
5. The output is benchmark data. No `tokenmill` command reads it, and the
   rewrite path does not import `internal/corpus`.

---

## 📂 Project Structure

```text
tokenmill/
├── cmd/
│   ├── tokenmill/                CLI: init, config, rewrite, gain, stats
│   └── rating/                   benchmark harness over synthetic + real-domain data
├── internal/
│   ├── corpus/                   session-store importer for benchmark data (read-only, redacted, atomic)
│   ├── codec/                    lossless codec implementations + registry
│   ├── tournament/               per-payload codec selection (detect/estimate/verify)
│   ├── technique/                canonical technique IDs and aliases
│   ├── tokenizer/                tiktoken o200k_base counting with memo cache
│   ├── cache/                    provider-neutral prefix-cache metadata
│   ├── replay/                   canonical replay record schema
│   ├── dedup/                    SHA-256 cross-call dedup store
│   ├── packer/                   cross-call dictionary packer
│   ├── dictionary/               path/URL/substring dictionaries
│   ├── detector/                 code-block and content detection gates
│   ├── terminal/                 ANSI strip + carriage-return render
│   ├── table/                    box-drawing/fixed-width table → TSV
│   ├── rle/                      exact RLE and block factoring
│   ├── stacktrace/               stack-trace dictionary codec
│   ├── stats/                    tracking.db (savings history)
│   └── config/                   single-source configuration
├── plugin/
│   ├── tokenmill.ts              OpenCode plugin: stable prefix stabilization
│   ├── tokenmill.test.ts         plugin test suite (Bun)
│   └── tui/tokenmill-stats.tsx   OpenCode TUI savings widget (SolidJS)
├── testdata/                     source-format fixtures (chat archives)
├── scripts/
│   └── rating/                   datasets and scoring used by the benchmark harness
└── .opencode/tokenmill.jsonc     example project configuration
```

---

## 🧩 Core Modules

| Module | Purpose |
| :-- | :-- |
| `corpus` | Read-only importer for OpenCode/Claude/Codex session stores — streamed per session so peak memory tracks the largest session, not the store — with redaction, quarantine and all-or-nothing atomic publication. It exists to build benchmark corpora offline; no CLI command and no rewrite path reads its output |
| `codec` + `tournament` | 63 lossless codecs and the per-payload selection tournament with verification gates; applies to the input payload, never to the model response |
| `tokenizer` | Accurate `o200k_base` token counting, savings math, memoized counter |
| `cache` | Provider-neutral prompt-cache metadata: model-family detection, breakpoint planning (Anthropic-style explicit markers; implicit for OpenAI/Google), stable prefixes |
| `plugin/tokenmill.ts` | OpenCode plugin: moves leading standalone metadata behind the stable system content so provider prompt caches stay warm. It runs no codec |
| `stats` | SQLite tracking of every rewrite: tokens in/out, saved, percentage |
| `config` | One configuration source (`tokenmill.jsonc`) mirrored across CLI and plugin |

---

## 🗜️ Lossless Techniques

Every technique verifies its own output before it is applied: byte-exact for
plain text, data-exact for canonical JSON forms. A codec that cannot prove
losslessness, or cannot clear the tournament gates, leaves the payload
unchanged. The pool targets the machine-shaped parts of an input payload —
terminal output, tables, JSON, stack traces, paths, URLs.

| Technique | Codec ID | Default | What it does |
| :-- | :-- | :--: | :-- |
| ansi | `ansi-strip` | ✅ | Removes ANSI escape sequences (colors, cursor moves) from terminal output |
| cr | `cr-render` | ✅ | Collapses `\r` progress bars to what a human actually saw on screen |
| rle | `exact-rle` | ✅ | Run-length encodes repeated characters (min run 3) |
| block | `block-factor` | ✅ | Folds repeated 2–20 character blocks (rules, indentation runs) |
| path-dict | `path-dict` | ✅ | Replaces repeated file paths/URLs with short codes + embedded dictionary |
| json-compact | `json-compact` | ✅ | Strips insignificant JSON whitespace |
| jton | `jton-zen` | ✅ | Homogeneous JSON arrays (≥10 rows) → columnar `key;value` notation |
| table-tsv | `table-tsv` | ✅ | Box-drawing/fixed-width tables (≥5 rows) → TSV; cells verified |
| stacktrace | `stacktrace-dict` | ✅ | Dictionary-codes repeated stack-trace frames and paths |
| jcs | `jcs` | ✅ | Canonical JSON: sorted keys, compact form (data-exact) |
| json-number | `json-number` | ✅ | Canonical number formatting (data-exact) |
| dedup | `dedup-sha256` | ✅ | Cross-call dedup: repeats become `§ref:HASH8§`; first occurrence never mutated |
| markdown-whitespace | `markdown-whitespace` | ❌ | Collapses markdown whitespace runs |
| opaque-dict | `opaque-dict` | ❌ | Dictionary for base64/UUID/URL opaque runs |
| block-pack | `block-pack` | ❌ | Exact repeated-block packer; carries its own dictionary and reuses cached blocks across calls |
| csv-canonical | `csv-canonical` | ❌ | Canonical CSV quoting and separators |
| symbol-table | `symbol-table` | ❌ | Repeated word-like tokens → abbreviation table |
| text-norm | `text-norm` | ✅ | Strips invisible Unicode (zero-width, soft hyphens, BOM, bidi/tag/control characters), maps NBSP and exotic spaces to plain space, composes NFC — the copy-paste junk that inflates tokens and destabilizes tokenization |
| html-entity | `html-entity` | ✅ | Decodes HTML entities (`&amp;` `&lt;` `&#39;`…) into the characters a reader actually sees |
| base64-compact | `base64-compact` | ✅ | Removes line-wrapping whitespace inside decodable base64 payloads (byte-lossless by spec); undecodable runs are never touched |
| url-decode | `url-decode` | ✅ | Decodes `%XX` percent-encoding runs (multi-byte UTF-8 aware) into the characters they represent; malformed escapes stay literal |
| unicode-unescape | `unicode-unescape` | ✅ | Unfolds `\uXXXX` JSON escape runs into the characters they encode (surrogate pairs included) — per RFC 8259 both forms are the identical string, but escaped Cyrillic/CJK costs up to 3.6× more tokens |
| uuid-compact | `uuid-compact` | ✅ | Strips presentation dashes from canonical UUIDs (byte-exact re-dash round-trip) |
| uuid-remap | `uuid-remap` | ✅ | Session-scoped remapper: repeat UUID sightings collapse to `§uid:N§` markers (canonical-first, byte-exact expand); bounded at 10k entries |
| smart-punct | `smart-punct` | ✅ | Normalizes typographic quote and ellipsis artifacts to ASCII; Cyrillic guillemets and the em dash are preserved as grammar |
| mojibake-fix | `mojibake-fix` | ✅ | Repairs UTF-8-read-as-Windows-1252 sequences (`â€™` → `'`) with an explicit bounded table |
| idn-decode | `idn-decode` | ✅ | Unfolds `xn--` Punycode labels (RFC 3492) into their Unicode domain form |
| ipv6-norm | `ipv6-norm` | ✅ | Canonicalizes IPv6 addresses per RFC 5952 (lowercase, no leading zeros, maximal `::`) |
| csv-unquote | `csv-unquote` | ✅ | Re-emits over-quoted CSV with minimal RFC 4180 quoting; field values byte-identical |
| sql-minify | `sql-minify` | ✅ | Collapses code whitespace via a string/comment/dollar-quote-aware lexer; literals and comments untouched |
| iso-norm | `iso-norm` | ✅ | Canonicalizes explicit-zone RFC 3339 timestamps to one UTC form (same instant) |
| epoch-to-iso | `epoch-to-iso` | ✅ | Converts standalone epoch numbers (2010–2033 window) to readable UTC ISO timestamps |
| md-link-ref | `md-link-ref` | ✅ | Repeated inline markdown links become reference definitions with byte-exact unfold |
| xml-cdata | `xml-cdata` | ✅ | Unwraps `<![CDATA[…]]>` sections into the text they carry |
| header-norm | `header-norm` | ✅ | Canonicalizes known HTTP header names (case-insensitive per HTTP/1.1) and trims value whitespace |
| nfkc-fold | `nfkc-fold` | ✅ | Folds compatibility code points via NFKC: fullwidth ＡＢＣ → ABC, ligatures ﬁ → fi, circled ① → 1; CJK typography preserved |
| trailing-ws | `trailing-ws` | ✅ | Strips single trailing spaces/tabs per line; Markdown hard breaks (2+ spaces) preserved |
| blank-run | `blank-run` | ✅ | Collapses runs of blank lines into one blank line |
| color-compact | `color-compact` | ✅ | Collapses hex colors with repeating pairs (#AABBCC → #abc) — CSS renders both identically |
| xml-minify | `xml-minify` | ✅ | Collapses newline indentation between XML tags; inline text spaces never matched |
| range-fold | `range-fold` | ✅ | Consecutive integer runs (`100, 101, 102, 103` → `100..103[, ]`) with byte-exact unfold |
| hex-compact | `hex-compact` | ✅ | Joins whitespace-separated hex tokens and lowercases them (`de AD be EF` → `deadbeef`) — identical digits, fewer tokens |
| url-canonical | `url-canonical` | ✅ | Lowercases scheme/host, strips default ports, resolves dot-segments, removes tracking params, sorts query |
| ts-canonical | `ts-canonical` | ✅ | Extends iso-norm: AM/PM → 24h, `(GMT+3)` → `+03:00`, basic ISO → extended, RFC 2822 → ISO |
| thousand-sep | `thousand-sep` | ✅ | Strips comma/space/thin-space separators from numbers |
| quoted-printable | `quoted-printable` | ✅ | Decodes `=XX` MIME escape sequences and soft line breaks (byte-exact) |
| base-norm | `base-norm` | ✅ | Base64url alphabet to standard base64; lowercase base32 to uppercase (same payload) |
| semver-norm | `semver-norm` | ✅ | Strips leading zeros from v-prefixed semver components (`v01.02.03` → `v1.2.3`) |
| prefix-fold | `prefix-fold` | ✅ | Folds runs of log lines sharing one identical prefix (timestamp/level) into an explicit envelope line; byte-exact decode restores the original |
| diff-log-fold | `diff-log-fold` | ❌ | Folds exact adjacent line/block repeats in logs |
| crlf-to-lf | `crlf-to-lf` | ✅ | Normalizes CRLF and lone CR line endings to LF |
| edge-blanks | `edge-blanks` | ✅ | Strips leading and trailing blank lines |
| unicode-lsep | `unicode-lsep` | ✅ | Maps U+2028/U+2029 line separators to plain newlines |
| variation-sel | `variation-sel` | ✅ | Removes invisible emoji variation selectors (U+FE0E/U+FE0F) |
| html-comments | `html-comments` | ✅ | Removes HTML comments, which render invisible in markdown |
| setext-to-atx | `setext-to-atx` | ✅ | Converts setext `===`/`---` headings to shorter ATX `#`/`##` |
| list-markers | `list-markers` | ✅ | Standardizes `*` bullets to `-` at line starts |
| horiz-rules | `horiz-rules` | ✅ | Removes standalone horizontal-rule lines (`---`, `***`, `___`) |
| toc-strip | `toc-strip` | ✅ | Removes a table-of-contents heading and its anchor-link lines |
| badge-strip | `badge-strip` | ✅ | Strips shields.io badge images and their links from markdown |
| frontmatter-strip | `frontmatter-strip` | ✅ | Removes a leading YAML frontmatter block |
| empty-headings | `empty-headings` | ✅ | Drops a heading immediately followed by another heading (zero content between) |
| doubled-words | `doubled-words` | ✅ | Collapses immediately repeated words per line (`the the` → `the`) |

---

## 📊 Measured Performance

Measured 2026-08-29 against a real **4.67 GB OpenCode store** (48,779 records
imported; 4,079-message random sample, 19.5 M tokens, `o200k_base`):

| Scenario | Applied to | Saved tokens | Delta |
| :-- | --: | --: | --: |
| path-dict alone | 25.1 % | ~323 k | **1.7 %** |
| tournament, all codecs | <0.1 % | — | 1.4 % (text-only sample) |
| tournament, default gates | 0 % | 0 | 0 % |

- **Provenance.** The store was imported into a corpus **for this benchmark,
  to enrich the dataset**. That import is offline data preparation: it is not
  a stage of the rewrite path, and no `tokenmill` command reads
  `corpus.jsonl`.
- **What the sample measures.** The sampled transcript content is prose-heavy
  (~97 % assistant prose): it is the assistant/output side. The shipped path
  rewrites machine-shaped **input** payloads — tool results, shell output,
  file contents, logs, JSON, tables — so the near-zero default-gate savings
  on this sample do not measure the target.
- **Prefix-cache proxy: 100.00 %** both with and without the rewrite over a
  120-step growing conversation — rewriting is per-message and stateless, so
  the provider prompt cache keeps hitting.
- **The OpenCode plugin does not compress anything.** Its only transform moves
  narrowly recognized leading standalone metadata lines and blocks behind the
  stable system content; fenced blocks, indented lines and prose stay
  byte-for-byte identical, and the hook fails open.
- Losslessness held everywhere: the only verify failures were 1.2 % of tables
  under `table-tsv`, which passed through uncompressed.
- The same code paths are exercised by the test suite below.

---

## 🔒 Security

These guarantees belong to the corpus importer, which runs offline. The rewrite
path keeps no corpus; its only state is the savings history in `tracking.db`.

- **All-or-nothing publication** — output is written to an anonymous
  `O_TMPFILE` at mode `0600` and appears atomically via a no-clobber,
  descriptor-relative `linkat`; any failure (flush, sync, identity check,
  cleanup) unlinks the output instead of leaving a partial corpus.
- **Descriptor-anchored traversal** — sources are opened with component-wise
  `openat`/`O_NOFOLLOW` via `golang.org/x/sys/unix` (portable across all
  Linux architectures); hashes and reads are pinned to held descriptors, so
  path races cannot swap files mid-read.
- **Fail-closed source integrity** — database + WAL/SHM companions are
  snapshotted before and after every read; any change returns
  `E_SOURCE_CHANGED` and publishes nothing.
- **Recursive redaction** — credential-shaped fields (keys, tokens, cookies,
  authorization headers, nested and double-serialized JSON) are removed
  before publication; values that survive redaction are skipped into the
  journal, never published.
- **Bounded quarantine journal** — rejected entries are capped by count and
  bytes (4096 entries / 16 MiB by default); exhausting the budget fails the
  import closed. Journal raw bytes stay in memory only.
- **Tolerant, never silent** — skipped entries are journaled with stable
  codes (`E_INPUT_JSON`, `E_SECRET_IN_CORPUS`) and are observable through
  `Writer.Quarantined()`.
- **No new dependencies** — pure-Go SQLite (`modernc.org/sqlite`), no CGO.
  When no explicit database path is supplied, the OpenCode source resolves it
  by running `opencode db path` (a single subprocess, no shell).

---

## ⚙️ Configuration

Tokenmill reads one configuration file, `tokenmill.jsonc` (mirrored in
`.opencode/tokenmill.jsonc`):

```jsonc
{
  "enabled": true,
  "minSavingsPercent": 10,     // tournament gate: minimum savings percent
  "minSavingsTokens": 32,      // tournament gate: minimum saved tokens
  "freshnessTurns": 20,        // dedup reference freshness
  "techniques": {
    "ansiStripping": true,
    "pathDict": { "enabled": true, "maxCodes": 5, "minCount": 3 },
    "jton": { "enabled": true, "minRows": 10 },
    "crossCallPack": false     // session-wide dictionary (opt-in)
  }
}
```

The two `minSavings*` gates apply to the rewrite path. The plugin has no
thresholds of its own; `TOKENMILL_ENABLED` turns it off. Defaults live in
`internal/config/config.go` — one source of truth, no fallback chains.

---

## 🚀 Quick Start

### 1. Build

```bash
go build ./cmd/tokenmill
```

### 2. Rewrite an input payload

The tournament takes the payload you are about to send and prints the rewritten
form when the verified savings clear the gates, or the original text otherwise:

```bash
tokenmill rewrite --raw "$(some-tool-output)"
```

### 3. See cumulative savings

```bash
tokenmill gain            # summary + daily/weekly/monthly history
tokenmill gain --history  # per-command records
```

### 4. Use with OpenCode

```bash
tokenmill init -g --opencode
```

This installs `plugin/tokenmill.ts` into your global OpenCode plugin directory
and patches `opencode.json`; the TUI widget from
`plugin/tui/tokenmill-stats.tsx` is installed alongside it.

### 5. Optional — build a benchmark corpus

The importer is offline data preparation for the benchmark. It is not required
for rewriting, and no `tokenmill` command reads the file it writes.

```go
source := corpus.NewOpenCodeSource() // resolves via `opencode db path`
artifacts, _ := source.Discover(ctx, corpus.Options{OutputPath: "corpus.jsonl"})
writer, _ := corpus.NewWriter(corpus.Options{OutputPath: "corpus.jsonl"})
for _, a := range artifacts {
    _ = source.Read(ctx, a, writer)
}
_ = writer.Close() // atomic publish or nothing
```

---

## ✅ Testing

Go (race suite; the corpus package is Linux-only by build constraint):

```bash
test -z "$(gofmt -l internal cmd scripts)"
go test -race ./...
go build ./...
go vet ./...
golangci-lint run ./...
```

OpenCode plugin (Bun):

```bash
bun install --frozen-lockfile
bun test plugin/tokenmill.test.ts
```

Container and dependency scanning are covered locally by Trivy
(`trivy fs --scanners vuln,secret,misconfig .`); CI runs the Go and plugin
suites on every push (`.github/workflows/ci.yml`).

---

## 📄 License

[MIT](LICENSE)
