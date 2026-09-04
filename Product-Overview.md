# Product Overview

> Satyagraha Law Group — **SLIP PDF to Markdown Ingestion Tool**. Research project; not legal advice or a solicitation. [satyagraha.com](https://www.satyagraha.com)

Source of truth also lives in the [repository docs](https://github.com/Satyagraha-Law-Group/pdf-to-markdown/tree/main/docs).

---

This is the SLIP PDF to Markdown Ingestion Tool for legal PDFs. It does not summarise, argue, or invent cells. It turns a PDF into Markdown you can open, search, and hand to an LLM.

## Lawyer use (three steps)

1. **Put PDFs in** `0_01_RAW_PDF`
2. **Run convert** — you will be asked to pick an engine (1 local Tesseract, 2 MistralAI)
3. **Open** `20_03_CLEAN_MARKDOWN`

That is the whole product for a lawyer: **Drop PDF → Choose engine → Wait → Open Markdown**.

On a successful convert the original PDF is moved to `60_90_PROCESSED / YYYY-MM-DD / Stem / Stem.pdf`. Duplicates are never deleted. SHA-256 is identity, not the filename.

## Convert happy path

At `10_02_READY_FOR_DOCLING` the tool looks at page count and size. Anything over **100 pages** or **100 MB** is split so that no convert job is over that cap.

- The original PDF is not converted when it is over the cap. Only the parts are.
- After a clean convert the part markdown is merged into **one** file in `20_03_CLEAN_MARKDOWN`. Page headings continue `## Page 1` .. `N`.
- The part PDFs are then **deleted**.
- The untouched original is moved to `60_90_PROCESSED / YYYY-MM-DD / Stem / Stem.pdf`.
- A duplicate (same SHA-256 already `DONE`) skips the split. The whole file moves unchanged into `50_90_DUPLICATES / YYYY-MM-DD`.

![[Convert-Pipeline-Flowchart|Convert happy-path flowchart]]

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#ffffff","primaryTextColor":"#000000","primaryBorderColor":"#000000","lineColor":"#000000","secondaryColor":"#ffffff","tertiaryColor":"#ffffff","background":"#ffffff","mainBkg":"#ffffff","nodeBorder":"#000000","clusterBkg":"#ffffff","titleColor":"#000000","edgeLabelBackground":"#ffffff"}}}%%
flowchart TD
  raw["RAW: whole source PDF"] --> hash["Hash SHA-256"]
  hash --> dup{"Already in registry as DONE?"}
  dup -->|yes| dups["MOVE whole file to 50_90_DUPLICATES / date. Unchanged. No split."]
  dup -->|no| ready["MOVE whole file to 10_02_READY_FOR_DOCLING / date / Stem / Stem.pdf"]
  ready --> inspect{"Pages over 100 or size over 100 MB?"}
  inspect -->|no| one["Convert this one PDF"]
  inspect -->|yes| split["Write parts of at most 100 pages and 100 MB into READY / date / Stem / parts /"]
  split --> conv["Convert each part in order. Never convert the original."]
  conv --> merge["Merge part markdown into ONE file in 20_03_CLEAN_MARKDOWN. Page headings continue 1..N"]
  one --> md["ONE markdown in CLEAN_MARKDOWN"]
  merge --> del["DELETE the part PDFs"]
  del --> proc["MOVE original Stem.pdf to 60_90_PROCESSED / date / Stem / Stem.pdf"]
  md --> proc
```

Convert prints percent complete as it works, then a short session recap. The detailed session log is a three-word-named markdown file under `90_00_PROJECT_TOOLING/pdf-to-markdown/logs/`.

## Engines

In a terminal, `slip-pdf-md convert` always asks which engine to use. That includes a first convert and a `--force` reconvert.

1. **Local Tesseract** — stays on this computer. Use for privileged papers.
2. **Mistral AI** — uploads the PDF. Stronger on tables and formulas. Needs `SECRETS.txt`. See [[Mistral-Engine-Guide]] and [[Marker-Mistral-Engine]].

Scripts and CI pass `--engine pymupdf` or `--engine mistral` because they have no terminal. A lawyer at a keyboard is always asked.

## CLI

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -e ".[dev]"
slip-pdf-md doctor --vault "PATH/TO/SLIP_DOCUMENT_PROCESSING"
slip-pdf-md convert --vault "PATH/TO/SLIP_DOCUMENT_PROCESSING" --repair-citations
slip-pdf-md verify --markdown "PATH/TO/file.md" --pdf "PATH/TO/file.pdf"
slip-pdf-md audit --vault "PATH/TO/SLIP_DOCUMENT_PROCESSING"
```

`--force` reconverts a DONE hash. `--input` points at one file or folder. If that file sits in `0_01_RAW_PDF` and convert succeeds, it is moved to `60_90_PROCESSED`.

## Playbooks

1. [[01-Deploy-Scaffold|Deploy scaffold]] — [[Product-Overview]]
2. [[02-Convert-Documents|Convert documents]]
3. [[03-Audit-Quality|Audit quality]]
4. [[04-Handle-Duplicates|Handle duplicates]]
5. [[05-Repair-Markdown|Repair markdown]]

GitHub repository: https://github.com/Satyagraha-Law-Group/pdf-to-markdown

## SLIP folders

| Folder | Role |
| --- | --- |
| `0_01_RAW_PDF` | Drop zone. Convert empties this sequentially |
| `10_02_READY_FOR_DOCLING` | Ready-for-conversion queue (`YYYY-MM-DD / Stem / Stem.pdf`). Split parts live in `Stem / parts /` and are deleted after a clean merge |
| `20_03_CLEAN_MARKDOWN` | Faithful Markdown |
| `30_04_CASE_BRIEFS` | Layer 2, out of scope |
| `40_05_PROJECT_BRIEFS` | Layer 2, out of scope |
| `50_90_DUPLICATES` | Same SHA-256, dated buckets. Duplicates are not copied to processed |
| `60_90_PROCESSED` | Successful unique converts (`YYYY-MM-DD / Stem / Stem.pdf`) |
| `70_99_NEEDS_REVIEW` | Extract the engine will not stand behind |
| `90_00_PROJECT_TOOLING` | Registry, logs, session summaries |
| `Convert-PDF-TO-MARKDOWN-01` | Working copy of this product |

## Tests

```bash
pytest
python scripts/verify_markdown.py --markdown PATH.md --pdf PATH.pdf
```


## GUBERNATIO

**GUBERNATIO** is the proper Latin noun meaning *the system of governance, steering, direction, and administration*.

It is a table inside the Document-Hash-Registry sqlite. After SHA-256, every file (including a hash already `DONE`) gets a GUBERNATIO row with **this filename** and the registry-like fields (status, engine, pages, path, host, agent, step). `documents` stays one row per hash so several agents, on several devices, do not clog identity. When convert finishes, both `documents` and GUBERNATIO are updated.

```bash
slip-pdf-md registry gubernatio --vault "PATH/TO/SLIP_DOCUMENT_PROCESSING"
```

See [[Slip-Markdown-Glossary]].

## Duplicate identity (SHA-256)

The filename is not identity. Convert hashes the PDF bytes (SHA-256) and stores one row per unique hash in:

`90_00_PROJECT_TOOLING/pdf-to-markdown/Document-Hash-Registry-vN-DD-MM-YYYY-HH-MI-SS.sqlite` (stamp is first-created time; the file is not renamed on later writes)

A sibling `.bak` with the same three-word stem is rewritten after every successful change. `Registry-Safety-Notice-vN-…txt` sits next to them: do not delete either copy.

Six months later a renamed drop of the same bytes prints `[DUP]` on the terminal with the first filename, first-seen date, engine, page count, canonical markdown path, and how many times this hash has been seen.

If the live sqlite is deleted, the next convert or `doctor` restores it from the matching `.bak` automatically.

If both copies are corrupt or gone:

```bash
slip-pdf-md registry status --vault "PATH"
slip-pdf-md registry restore --vault "PATH"
slip-pdf-md registry rebuild --vault "PATH"
```

`rebuild` reconstructs the registry from Markdown front matter in `20_03_CLEAN_MARKDOWN` (and sightings from duplicate sidecars and leftover PDFs). `--force` reconverts even when the hash is already `DONE`.

## Confidentiality

Client PDFs and `SECRETS*` never belong in git. The public repository is the tool, not the evidence.

<!-- Related documents: Obsidian wiki links AND GitHub relative links -->
<!-- [[Product-Overview]] [[Mistral-Engine-Guide]] [[Marker-Mistral-Engine]] [[Product-Requirements-Spec]] [[System-Design-Document]] [[Implementation-Plan-Guide]] [[System-Architecture-Diagram]] [[Process-Workflow-Guide]] -->

## Related documents

- [[Product-Overview]] — [[Product-Overview|Product overview]]
- [[Mistral-Engine-Guide]] — [[Mistral-Engine-Guide|Lawyer user guide]]
- [[Marker-Mistral-Engine]] — [[Marker-Mistral-Engine|Mistral engine mapping]]
- [[Product-Requirements-Spec]] — [[Product-Requirements-Spec|Requirements]]
- [[System-Design-Document]] — [[System-Design-Document|Design]]
- [[Implementation-Plan-Guide]] — [[Implementation-Plan-Guide|Plan]]
- [[System-Architecture-Diagram]] — [[System-Architecture-Diagram|Architecture]]
- [[Process-Workflow-Guide]] — [[Process-Workflow-Guide|Workflow]]
