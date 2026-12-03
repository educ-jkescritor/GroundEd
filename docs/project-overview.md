# GroundEd — Project Overview

> What GroundEd does, how it works technically (pipeline, retrieval, scoring, evaluation), how to run it,
> how development works, and where the open problems are. The other docs go deeper; links are at the end.
>
> *State described here: release **v1.1.0** on `main` (15 Nov 2026), pipeline version `0.7.0`.*

---

## 1. Summary

**GroundEd is a grounded curriculum-review system.** Input: a course module / lab manual / syllabus (PDF).
Output: a list of technologies, functions and practices in it that are **end-of-life, removed or deprecated**,
each backed by two citations:

1. **Module evidence** — page number, verbatim snippet, and a bounding box for highlighting on the PDF page.
2. **Source evidence** — a lifecycle record (endoflife.date) or a verbatim quote from an official document
   (php.net, MDN, MySQL Reference, vendor statements), plus retrieved supporting passages.

Every verified finding gets a **deterministic 0–100 priority score** computed by rules in code. A faculty member
then marks each finding **Update**, **Keep intentionally** or **Dismiss**, and can export a PDF / Markdown report.

The design principle is **"no source, no claim"**:

> **Code finds, checks, retrieves and scores the evidence. The LLM only drafts optional rewrite text. The faculty decides.**

What makes this different from "ask an LLM if my syllabus is outdated":

| Typical LLM approach | GroundEd |
|---|---|
| The model decides what is outdated | A curated, sourced **knowledge base** decides; the model is not in the decision path |
| Dates and facts can be hallucinated | Facts come only from endoflife.date or a verbatim quote that code verifies against a saved document |
| Quotes can be invented | Every module snippet must be found on its page (normalised substring match) or it is dropped |
| Scores vary run to run | Scores are a pure function of the evidence; same PDF + same knowledge version → identical output |
| Hard to audit | Every report carries a provenance stamp (file hash + version hashes of registry, rules, library, pipeline) |

Context: built for **HackGlobal 2026**, track **Grounded Knowledge & RAG** (tags `v1.0.0` = submission,
`v1.1.0` = post-submission release). It replaced an earlier prototype, *ModSync*, where the LLM chose the scores:
the same item scored 85 on one run and 43 on the next, and 53% of items were rated High. GroundEd is the redesign
that fixes this — see [design-brief.md §3](design-brief.md#3-lessons-from-the-modsync-prototype-what-not-to-repeat).

| | |
|---|---|
| **Live demo** | <https://45-77-246-35.sslip.io> (Vultr; may be off between events) |
| **Scope** | Web development: PHP, MySQL, HTML, JavaScript, frameworks, servers, browsers, OSes. Out of scope → `unverified`, never invented |
| **Repo** | <https://github.com/educ-jkescritor/GroundEd> |

**Quick test:** open the demo → **Analyze** → pick *Legacy PHP lab manual* (many findings) and
*Modern PHP lab manual* (PHP 8 + PDO; must return **0 findings** — the false-alarm check).

---

## 2. System architecture

```text
             ┌──────────────── React + Vite + TS (PDF.js viewer, report workspace, export) ────────────────┐
             │                                                                                            │
Caddy (HTTPS) ── /api/* ──► FastAPI (main.py: HTTP only)                                                  │
                              │                                                                           │
                              ▼                                                                           │
                       pipeline.analyze()  ──► provenance cache (SQLite) ──► hit? return stored analysis   │
                              │ miss                                                                      │
   pdf.py ─► ocr.py ─► detect.py ─► registry.py / eol.py ─► library.py (FTS5) ─► signals.py ─► score.py   │
                              │                                                                           │
                              ▼                                                                           │
                    Analysis (Pydantic, models.py) ─► SQLite (WAL) ─► JSON ─────────────────────────────────┘
                              │
      user clicks "Generate draft" ─► llm.py (Gemini, temp 0, JSON schema) ─► labelled "AI suggestion"
```

Hard boundaries in the code:

- `main.py` only handles HTTP; all logic is in the pipeline modules.
- **All LLM calls live in `llm.py`**, and nothing in the analysis path calls it.
- **All subject knowledge is data** (`registry/*.yaml`, `rules/*.yaml`, `library/sources.yaml`), not code.
  Adding a technology = YAML + a source, no Python.

Diagrams: [architecture.md](architecture.md) (incl. sequence diagram) · [architecture.png](architecture.png).

---

## 3. The pipeline in detail

Entry point: `backend/app/pipeline.py::analyze(pdf_path, filename, kind, today)`.

### 3.0 Cache key (reproducibility)

Before doing any work, the pipeline builds a key:

```
sha256( file_sha256 | registry_version | rules_version | library_version | PIPELINE_VERSION | detector | analysis_date )
```

Each `*_version` is a content hash (e.g. `library_version` hashes every snapshot document's `content_sha256` plus
the endoflife.date snapshots). A hit returns the stored analysis. Any change to the file, knowledge base, rules,
code version or date produces a new key — so a difference between two reports is always explainable.

### 3.1 PDF reading — `pdf.py`

- PyMuPDF extracts per-page text and word boxes. Page numbers are 1-based.
- **Header/footer removal:** a line (digits normalised to `#`, so "Page 3" == "Page 4") that appears on
  ≥ max(3, n/2) pages is stripped from `Page.text`, so running headers don't inflate frequency. `raw_text` is kept
  for bounding-box lookup.
- Limits & errors: password-protected, > 300 pages, corrupt, or image-only (< 20 chars/page on average, when OCR is
  off) → a `PdfError` with a human-readable message.
- `find_snippet_bbox()` uses `page.search_for(snippet)` and returns the union rectangle for the UI highlight.

### 3.2 OCR of code screenshots — `ocr.py`

Many modules show code as screenshots. RapidOCR (ONNX Runtime, CPU, no LLM) reads them, with rules in
`rules/images.yaml`:

1. **Candidate filtering:** drop icons (long side < 150 px, area < 15k px), tiny on-page images, slide backgrounds
   (same image digest on ≥ 50% of pages **and** covering ≥ 40% of the page), and pages that already have ≥ 400
   chars of text.
2. **Deterministic budget:** read the first `max_images = 30` unique images **in page order**. The budget is a
   count, never a time limit, so the same PDF always reads the same images.
3. Downscale to ≤ 1600 px, OCR, keep fragments with confidence ≥ 0.80, then **merge fragments into visual lines**
   (vertical overlap ≥ 50% of the smaller height → same line, joined left to right). Filtering first, then merging,
   means one misread symbol doesn't discard a whole line.
4. NFKC-normalise, strip line numbers / leading junk, map pixel boxes → page coordinates for highlighting.
5. Results are cached per image digest + engine version and purged with reports (module content is private).

Mentions found via OCR carry `from_ocr: true`.

### 3.3 Detection — `detect.py`

Pure regex matching against registry entries:

- Each entry has `patterns` (regex) and optional `context` regexes. Example: `<% %>` is only flagged as a PHP ASP-tag
  on pages that also match `<\?php|\bphp\b`, because `<% %>` is normal in EJS/JSP.
- Product entries capture the version with a named group, e.g. `\bPHP[ \t]*v?(?P<v>\d+(?:\.\d+){0,2})(?![\w])`.
  `[ \t]` (not `\s`) keeps name and version on the same line; `(?![\w])` stops "MySQL 3rd Edition" → MySQL 3.
- **History filter** (`rules/mentions.yaml`): lines like "PHP 5 (July 13, 2004)", "added in PHP 5.1.0", or a page
  titled "History" are not taught content → skipped.
- One mention per (entry, page, written version). Page text is searched first, then OCR text.
- **Grounding check:** `normalise(snippet) in normalise(page_text)` where `normalise` = NFKC + straight quotes +
  collapsed whitespace + lowercase. A snippet that fails is dropped — zero fabricated quotes by construction.

### 3.4 Facts — two tracks

**Track A — versioned products** (`registry/products.yaml`, `eol.py`): ~37 products (PHP, Python, Node, MySQL,
Laravel, Angular, Bootstrap, jQuery, Windows, Ubuntu, IE, WordPress, …). The written version is resolved to an
endoflife.date release by `eol.resolve_version()`:

```
"5.6" → 5.6       "5.6.40" → 5.6 (drop patch)      "5" → newest 5.x release
"7" → "7-sp1"     jQuery "1.12.4" → "1"            "PHP 6" → None (never released → ignored)
"Laravel 5.4" → None (never mapped to a different minor line)
```

Release data is read from a **committed snapshot** (`library/snapshot/eol/*.json`) by default
(`EOL_SOURCE=snapshot`), so results are offline-reproducible; `live` mode calls the v1 API with a disk cache and
falls back to the snapshot.

**Track B — document-backed facts** (`registry/php.yaml`, `mysql.yaml`, `html.yaml`, `javascript.yaml`,
`plugins.yaml`): functions and practices such as `mysql_*`, `ereg()`, `each()`, `<center>`, `<font>`, `escape()`,
Flash. Example entry:

```yaml
- id: php-ext-mysql
  technology: PHP mysql extension (mysql_* functions)
  patterns: ['\bmysql_[a-z_]+\s*\(']
  fact:
    stage: eol
    removed_in: {product: php, cycle: "7.0"}     # date = PHP 7.0 release date from endoflife.date
    doc: php-migration70-incompatible            # a document in the Source Library
    quote: "All ext/mysql functions were removed. For details about choosing a different MySQL API, see Choosing a MySQL API."
  upgrade:
    target: mysqli or PDO (with prepared statements)
    source_url: https://www.php.net/manual/en/mysqlinfo.api.choosing.php
```

At analysis time `_static_lifecycle()` verifies that (a) the document exists in the snapshot, (b) the quote is
contained in it (normalised), and (c) the date is either derived from `removed_in` via endoflife.date or literally
written in the quoted sentence. **If any check fails the finding becomes `unverified`** — the code never trusts the
YAML on its own.

### 3.5 Status rules — `score.py::status_for`

```
eol_date ≤ analysis_date                → eol
source marks release EOL without a date → eol
registry stage == deprecated            → nearing_eol
eol_date within 12 months               → nearing_eol
otherwise                               → supported   (listed for transparency, not scored)
no verifiable source                    → unverified  (never scored; "needs manual check")
```

### 3.6 Retrieval (the RAG part) — `library.py`

**Source Library build** (`python -m app.cli library build`): for each entry in `library/sources.yaml`
(id, URL, publisher, **tier**, license, CSS selector) → fetch with retries → BeautifulSoup → keep the main content
selector, drop nav/footer/scripts and non-official parts (e.g. php.net user notes) → split at `h1–h4` into passages
of ≤ 220 words → write `snapshot/<id>.json` with `content_sha256`. Failures are recorded as `failed` /
`needs_manual` with a reason and the previous snapshot is kept. The snapshot is **committed to git**.

**Index:** an in-memory SQLite **FTS5** table (`tokenize='porter unicode61'`) over all passages, built once per
process. Search = OR over query tokens, ranked by **BM25**, ties broken by `(doc_id, n)` so ranking is deterministic.

**Retrieval per finding** (`passages_for`) is *registry-scoped* — it only searches documents the registry points to,
so nothing unrelated is attached:

- **`fact` passage:** the passage in the fact's document that contains the quote (fallback: BM25 best match for the
  quote). Flag `contains_fact_quote` records whether it really contains it.
- **`replacement` passage** ("what to use instead") from the upgrade's document: if a curated `passage_hint` exists,
  the best BM25-ranked passage containing that exact phrase; otherwise the top BM25 hit for
  `"<technology> <replacement>"`, but only when it is a different page from the fact (unguided matches on the same
  page were too often unrelated sections).

**Design choice:** keyword search over a small curated corpus instead of embeddings. With a few hundred passages of
technical text full of exact identifiers (`mysql_connect`, `<center>`), BM25 is precise, explainable and
deterministic. The original design (Postgres + pgvector, hybrid search) is in [design-brief.md](design-brief.md) and
is a candidate once the corpus grows.

**Drift check** (`library check`): re-fetches every live page the registry relies on and confirms each quote and
`passage_hint` is still there → `ok` / `missing` / `unreachable`, saved and exposed in `/api/health`. It never edits
anything; a person reviews and rebuilds.

### 3.7 Teaching signals — `signals.py`, `rules/teaching.yaml`

For each finding, every line on its pages that matches the entry is classified:

- **code** if it matches a code pattern (`$var`, trailing `;`, `<?php`, `mysql>`, `SELECT … FROM`, a function-call
  statement, an HTML tag students type…)
- **explained** if it's a sentence of ≥ 8 words
- **listed** otherwise

The finding's depth = the max over its lines. **Hands-on** = the page (or the page just before it — a "Lab 3"
title slide followed by a code slide) matches lab/exercise/activity patterns (with exclusions like "Lab Manual",
"Lab Setup").

### 3.8 Scoring — `score.py`, weights in `config.py`

```
total = lifecycle + teaching + frequency + hands_on          (0–100)

lifecycle  = 40 if ended/removed | 25 if deprecated | 20 if EOL ≤ 12 months | 10 if ≤ 24 months
teaching   = 30 code | 15 explained | 5 listed
frequency  = min(20, 4 × pages_mentioned)
hands_on   = 10 if any mention is on a lab/exercise page

priority   = high ≥ 80 | medium ≥ 50 | low
```

Each component returns a human-readable reason, shown in the UI's score breakdown. The weighting ("Option C") favours
**impact on students** over age: a removed function in lab code students type outranks a dead product named once.
These weights are a hand-set heuristic — calibrating them against faculty decisions is an open problem (§7).

### 3.9 Provenance and output

`Analysis` (Pydantic, `models.py`) contains `summary` counts by status, `findings` (sorted by score), per-page text
for the side-by-side view, OCR stats, and:

```json
"provenance": {
  "file_sha256": "…", "pipeline_version": "0.7.0", "registry_version": "…", "rules_version": "…",
  "library_version": "…", "detector": "registry+ocr(rapidocr-onnxruntime 1.4.4)",
  "eol_data": {"php": "<last_modified> (snapshot)"}, "analysis_date": "2026-11-15"
}
```

### 3.10 The LLM — `llm.py`

Used **only** for `POST /api/analysis/{id}/findings/{fid}/draft`, on user request:

- Input: the module snippets + the verified fact + the replacement target. System prompt forbids adding versions,
  dates or claims not in the input and treats module text as data (prompt-injection guard).
- Gemini, **temperature 0**, JSON response schema, pinned model + exactly one fallback, 20 s timeout, versioned prompt
  (`draft-v1`). Drafts are cached and rate-limited (per client per minute, per server per day).
- Output is rendered in a dashed violet box labelled **"AI suggestion · Not a sourced fact"**.

(`detect.detect_technologies()` is a stub for LLM-proposed mentions the registry missed; by design those could
only ever be `unverified`. It is not wired in.)

---

## 4. Evaluation

`python -m app.cli eval` (`evaluate.py`) runs the pipeline on labelled private modules (`private/modules/`, git-ignored
— real course material) against `testset/expected.yaml`. Each module is analysed **3 times** without cache.

Ground truth was built in two passes: list every technology/version in the text without judgement, then keep only
items an official source says are removed/deprecated/EOL. Four modules are expected to produce **zero** findings
(basic syntax) — they measure false alarms. Items inside screenshots were verified by viewing the images.

| Metric | Definition |
|---|---|
| **Coverage** | expected items found / expected items (recall) |
| **False alarms** | non-`supported` findings not in the ground truth (precision side) |
| **Claims backed** | scored findings with a source URL **and** a verified citation (target 100%) |
| **Citation page match** | found items whose citations include the expected page |
| **Consistency** | modules whose (id, status, score, pages) signature is identical across the 3 runs |
| **Fact passage accuracy** | retrieved `fact` passages that actually contain the registry quote |

Known limitation: this measures *"did we find and cite what the sources prove"*, not *teacher agreement*. Faculty
decisions are stored (`POST /api/feedback`) but not yet used as an evaluation signal.

Tests: `uv run pytest` — 160 tests (incl. parametrised cases) covering grounding, version resolution, history
filtering, scoring, retrieval, OCR rules and API limits. Coverage of the knowledge base is itself tested:
every product in `library/coverage.yaml` must have a registry entry.

---

## 5. Tech stack and repo map

| Layer | Stack |
|---|---|
| Backend | Python 3.11+ · FastAPI · Pydantic v2 · SQLite (WAL) · PyMuPDF · RapidOCR (ONNX) · httpx · BeautifulSoup · `uv` |
| Knowledge | YAML registry · committed doc snapshots · endoflife.date v1 · SQLite FTS5 / BM25 |
| LLM | Google Gemini via `google-genai` (drafts only) |
| Frontend | React 18 · Vite 6 · TypeScript · Tailwind v4 · React Router · pdfjs-dist |
| Deploy | Docker Compose · Caddy (auto HTTPS) · Vultr Cloud Compute (2 vCPU / 4 GB) |

```text
backend/
  app/
    main.py        HTTP endpoints only            pipeline.py   orchestration, cache key, provenance
    pdf.py         text, header strip, bboxes     ocr.py        RapidOCR on code screenshots
    detect.py      regex detection + grounding    registry.py   registry loader / schema
    eol.py         endoflife.date + version map   library.py    source build, FTS5 search, retrieval, live check
    signals.py     code/explained/listed, labs    score.py      status + 100-pt score
    llm.py         Gemini drafts (only LLM use)   models.py     API contract (Pydantic)
    config.py      weights, limits, env           cache.py/db.py SQLite storage, retention purge
    evaluate.py    eval runner                    cli.py        eval / library build|check|search
    limits.py      concurrency + rate limits
  registry/        php, mysql, html, javascript, plugins, platforms, products (.yaml) + FLAGGED.md
  library/         sources.yaml · coverage.yaml · snapshot/ (docs + eol/)
  rules/           mentions.yaml · teaching.yaml · images.yaml
  testset/         expected.yaml (ground truth for private modules)
  tests/           pytest suite
  data/samples/    public demo PDFs
frontend/src/      pages/ · components/ (PdfViewer, FindingItem, ScoreBreakdown, ReportExport, ui/) · api.ts · types.ts
deploy/            docker-compose.yml · Caddyfile
docs/              this overview + architecture, API, use cases, user flow, deploy guide
DESIGN.md          UI design system          CLAUDE.md   short project rule sheet
```

### API

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | Status incl. last source check |
| `GET /api/samples` · `GET /api/samples/{id}/file` | Built-in sample modules |
| `POST /api/analyze` | Upload a PDF (≤ 10 MB) or pick a sample → `Analysis` |
| `GET /api/analysis/{id}` | Fetch a stored analysis |
| `POST /api/analysis/{id}/findings/{finding_id}/draft` | Optional LLM draft |
| `POST /api/feedback` | Store a faculty decision |

Contract: [api.md](api.md); interactive docs at `http://localhost:8000/docs`. Operational limits (all env-configurable
in `config.py`): 3 concurrent analyses, 15 s queue wait, 90 s timeout, 300 pages, reports purged after 24 h.

---

## 6. Running it locally

Prerequisites: Git, Python 3.11+ with [`uv`](https://docs.astral.sh/uv/), Node 20+.

```bash
git clone https://github.com/educ-jkescritor/GroundEd.git && cd GroundEd

# backend
cd backend
uv venv && uv pip install -r requirements.txt
cp .env.example .env            # GEMINI_API_KEY optional (only for drafts)
uv run uvicorn app.main:app --reload --port 8000

# frontend (second terminal)
cd frontend && npm install && npm run dev      # http://localhost:5173, proxies /api → :8000
```

```bash
uv run pytest                                  # tests (~2 min; OCR tests dominate)
uv run python -m app.cli eval                  # evaluation (needs private/modules/; slow: 3 runs × modules with OCR)
uv run python -m app.cli library build         # refresh source + endoflife.date snapshots
uv run python -m app.cli library check         # are registry quotes still on the live pages?
uv run python -m app.cli library search "mysql_connect removed"   # query the BM25 index
```

Deployment: [deploy-vultr.md](deploy-vultr.md).

---

## 7. Open problems and next steps

These are the areas with the most room for improvement, several of them data/ML problems.

**Evaluation and data**
- **Bigger, labelled test set.** 7 private modules today. More modules (and inter-annotator agreement on the
  ground truth) would make coverage / false-alarm numbers meaningful.
- **Teacher-agreement metric.** Faculty decisions (Update / Keep / Dismiss + reason) are already collected —
  turn them into an evaluation signal (accept rate per entry, per score band).
- **Score calibration.** The 40/30/20/10 weights and thresholds are hand-set. With decision data you could fit them
  (e.g. ordinal/logistic regression on decision vs. components) while keeping the final scorer a fixed, published
  rule — reproducibility must not be lost.

**Detection and retrieval**
- **Recall beyond the registry.** Detection is regex-only, so unknown technologies are invisible. An LLM/NER
  candidate generator (the `detect_technologies` stub) could propose mentions that remain `unverified` until a
  sourced entry exists — a "candidate → curation queue" loop.
- **Hybrid retrieval.** If the library grows past a few hundred passages, add embeddings (dense) alongside BM25,
  with a reranker; measure with the existing fact-passage accuracy metric.
- **OCR quality.** Full-page OCR for scanned PDFs (currently rejected), better handling of low-contrast editor
  screenshots, and error analysis of OCR misreads on code.
- **Ambiguity.** Version-aware matching for names that are ordinary words (Mac OS X "Lion", "Snow Leopard"),
  Java vs. JavaScript, etc.

**Knowledge coverage** (see `library/coverage.yaml`, `registry/FLAGGED.md`)
- Missing: React (no EOL dates published), Java, TypeScript, Safari, Edge, IIS, XAMPP, Angular 2–8, Windows XP/Vista,
  Java applets and `<blink>` (sources returned 404).
- **New subjects:** mobile development next (Xamarin, PhoneGap, Kotlin-first, Play target-API rules), then
  cybersecurity (OWASP, NIST NICE) and standards-based checks (ACM/IEEE CS2023) for concept-heavy courses.
  By design this needs only new sources, registry entries and test modules.

**Engineering**
- No authentication yet (random report IDs + 24 h retention is the current mitigation).
- Synchronous analysis with a 90 s timeout → background jobs with progress.
- PyMuPDF is AGPL: fine for a competition, needs a licence or a swap (e.g. Docling) for a product.
- README test count and scanned-PDF wording lag behind v1.1.0.

**Product ideas** ([design-brief.md §10](design-brief.md#10-build-order))
- "Ask your module" — a cited Q&A over a module and the source library.
- Batch review of many modules for department chairs.

---

## 8. Development workflow

```
feat/<task> ─┐
fix/<task>  ─┼─► feature/backend-pipeline ─┐
docs/<task> ─┘   feature/frontend-ui      ─┴─► develop ──► main (release / demo only)
```

- No direct commits to `main` or `develop`; everything goes through pull requests.
- Each task gets a short-lived branch off its area branch. `backend/**` changes only on backend branches,
  frontend files only on frontend branches. Merge `develop` into the feature branch before touching shared files.
- **Conventional Commits** (`feat:` `fix:` `docs:` `refactor:` `test:` `chore:`), imperative, ≤ 72 chars,
  one logical change per commit, and **every commit passes the tests on its own**.
- **API contract:** `models.py` ⇄ `frontend/src/types.ts` ⇄ `docs/api.md` change together, additive only
  (new optional fields; never rename/remove).
- **Adding knowledge — library first:** source (`sources.yaml`, tier 1–2) → `library build` → verbatim quote →
  registry entry → `coverage.yaml` → test. No acceptable source → log it in `registry/FLAGGED.md`, never guess.
- **Data hygiene:** never commit `.env`, databases or real course modules (they live in git-ignored `private/`).
  Errors must say what actually failed.

### Ground rules (non-negotiable)

1. **No source, no claim** — verified PDF quote **and** sourced fact, else `unverified`.
2. **The LLM never supplies facts or scores**; it only drafts labelled suggestions.
3. **Scores come from fixed rules in code** — same input, same output.
4. **Facts come only from** the registry (official docs) or endoflife.date.
5. **Every analysis carries a provenance stamp set by code.**
6. **Subject knowledge lives in data**, never in code.
7. **The faculty decides** — UI wording is advisory.
8. **Unreachable sources are flagged** (`needs_manual` / `failed` + reason), never guessed.

---

## 9. Glossary

| Term | Meaning |
|---|---|
| **Finding** | One detected item with citations, lifecycle, status, score and passages |
| **Status** | `eol` · `nearing_eol` · `supported` (verified, not scored) · `unverified` (no source, not scored) |
| **Facts Registry** | YAML entries: detection patterns + sourced fact (doc + verbatim quote, or endoflife.date product) |
| **Source Library** | Committed snapshots of trusted documents, split into passages, indexed with FTS5 |
| **Track A / B** | A = version lifecycles from endoflife.date · B = document-backed function/practice facts |
| **Grounding check** | Normalised substring test that a snippet/quote exists in its page/document |
| **Provenance stamp** | File hash + content hashes of every knowledge/rules/code version + analysis date |
| **Tier** | Source authority: 1 lifecycle data · 2 official docs · 3 standards · 4 trend data · 5 research |

---

## 10. Further reading

- [README.md](../README.md) — overview with screenshots
- [architecture.md](architecture.md) — architecture and sequence diagram
- [design-brief.md](design-brief.md) — design reasoning, metrics, source tiers (Postgres/pgvector parts are future plans)
- [api.md](api.md) — API contract
- [use-cases.md](use-cases.md) · [user-flow.md](user-flow.md) — users, journey, screens
- [DESIGN.md](../DESIGN.md) — UI design system
- [deploy-vultr.md](deploy-vultr.md) — deployment
- [CLAUDE.md](../CLAUDE.md) — short rule sheet
