# Lawyer User Guide
> Satyagraha Law Group — SLIP PDF to Markdown Ingestion Tool. Research project; not legal advice. [Repo docs](https://github.com/Satyagraha-Law-Group/pdf-to-markdown/tree/main/docs)


This is the hub for converting a PDF to Markdown in the Satyagraha Law Group SLIP vault.
Open this file in Obsidian to see the graph: every wiki link (the bracket-name form) is a real related file.
On the web, use the HTML twin of this guide — each wiki name is a clickable file.

<!-- Related documents: Obsidian wiki links AND relative file links -->
<!-- [[Product-Overview]] [[Lawyer-User-Guide]] [[Lawyer-Instruction-Guide]] [[Mistral-Engine-Guide]] [[Marker-Mistral-Engine]] [[Product-Requirements-Spec]] [[System-Design-Document]] [[Implementation-Plan-Guide]] [[System-Architecture-Diagram]] [[Process-Workflow-Guide]] [[Slip-Markdown-Glossary]] [[Convert-Pipeline-Flowchart]] [[Slip-Product-Faqs]] [[Test-Suite-Summary]] [[Test-Suite-Detailed]] [[Error-Code-Catalog]] [[Tool-Build-Practice]] [[02-Convert-Documents]] [[01-Deploy-Scaffold]] [[03-Audit-Quality]] [[04-Handle-Duplicates]] [[05-Repair-Markdown]] [[Product-Overview]] [[Product-Overview]] -->

## Related documents

- [[Product-Overview]] — [[Product-Overview|Product overview]]
- [[Lawyer-User-Guide]] — [[Lawyer-User-Guide|User guide hub]]
- [[Lawyer-Instruction-Guide]] — [[Lawyer-Instruction-Guide|Lawyer instruction]]
- [[Mistral-Engine-Guide]] — [[Mistral-Engine-Guide|Mistral engine guide]]
- [[Marker-Mistral-Engine]] — [[Marker-Mistral-Engine|Mistral engine mapping]]
- [[Product-Requirements-Spec]] — [[Product-Requirements-Spec|Requirements]]
- [[System-Design-Document]] — [[System-Design-Document|Design]]
- [[Implementation-Plan-Guide]] — [[Implementation-Plan-Guide|Plan]]
- [[System-Architecture-Diagram]] — [[System-Architecture-Diagram|Architecture]]
- [[Process-Workflow-Guide]] — [[Process-Workflow-Guide|Workflow]]
- [[Slip-Markdown-Glossary]] — [[Slip-Markdown-Glossary|Glossary]]
- [[Convert-Pipeline-Flowchart]] — [[Convert-Pipeline-Flowchart|Pipeline flowchart]]
- [[Slip-Product-Faqs]] — [[Slip-Product-Faqs|FAQs]]
- [[Test-Suite-Summary]] — [[Test-Suite-Summary|Test suite summary]]
- [[Test-Suite-Detailed]] — [[Test-Suite-Detailed|Detailed test report]]
- [[Error-Code-Catalog]] — [[Error-Code-Catalog|Error code table]]
- [[Tool-Build-Practice]] — [[Tool-Build-Practice|Tool-building best practices]]
- [[02-Convert-Documents]] — [[02-Convert-Documents|Convert playbook]]
- [[01-Deploy-Scaffold]] — [[01-Deploy-Scaffold|Deploy playbook]]
- [[03-Audit-Quality]] — [[03-Audit-Quality|Audit playbook]]
- [[04-Handle-Duplicates]] — [[04-Handle-Duplicates|Duplicates playbook]]
- [[05-Repair-Markdown]] — [[05-Repair-Markdown|Repair playbook]]
- [[Product-Overview]] — [[Product-Overview|Tool memory]]
- [[Product-Overview]] — [[Product-Overview|Session notes]]

## What this product does

[[Product-Overview]] is the product overview. You drop a PDF in RAW. The tool hashes the bytes,
asks GUBERNATIO whether this file is new, converts it to Markdown, and stages the
result for a lawyer to approve. Filename is not identity. SHA-256 of the PDF bytes is.

Terms live in [[Slip-Markdown-Glossary]]. The pipeline picture is [[Convert-Pipeline-Flowchart]].
Requirements are [[Product-Requirements-Spec]]. Design is [[System-Design-Document]].
Architecture is [[System-Architecture-Diagram]]. The implementation sequence is [[Implementation-Plan-Guide]].

## Convert a PDF

Day-to-day steps are in [[02-Convert-Documents]]. First-time folders are [[01-Deploy-Scaffold]].
Quality after convert is [[03-Audit-Quality]]. A second copy of the same bytes is [[04-Handle-Duplicates]].
Repair of already-written Markdown is [[05-Repair-Markdown]]. The narrative flow is [[Process-Workflow-Guide]].

Before every convert the tool asks which engine:

- `1` Local Tesseract — nothing is uploaded
- `2` Mistral AI — the PDF is uploaded. Details in [[Mistral-Engine-Guide]] and [[Marker-Mistral-Engine]].

```text
slip-pdf-md convert --vault "D:\satyagraha\VAULT\Satyagraha Law Group\SLIP_DOCUMENT_PROCESSING"
```

## Token usage for each convert

Each PDF-to-Markdown run stores **token usage for that file** in four places:

- the identity table `documents.token_usage` (latest convert of this SHA-256)
- **GUBERNATIO** `token_usage` on the convert row (this run)
- Conversion-Run-Log and Conversion-Runs-Journal next to the registry
- YAML front matter `token_usage` on the Markdown itself, plus the session convert summary

Local Tesseract uses zero LLM tokens. The column still records `markdown_tokens_estimate`
(output size, chars/4) and `equivalent_internal_total_tokens` (1,105 vision tokens per page
plus that markdown estimate). Mistral OCR is billed per page: `mistral_pages_processed`.

Inspect:

```text
slip-pdf-md registry gubernatio --vault PATH
```

## GUBERNATIO

GUBERNATIO is the Latin noun for the system of governance, steering, direction, and administration.
It is the entry gate after SHA-256. One row per file-event (this filename, this host, this agent,
this step). `documents` stays one row per hash.

A successful convert stages Markdown as `AWAITING_APPROVAL`. The loop is not closed until a
Satyagraha lawyer runs `slip-pdf-md approve`. Then status is `APPROVED`.
Lawyer-facing command notes are in [[Lawyer-Instruction-Guide]].

## Test runs and error codes

TEST_CASES is the source of truth for every test scenario. New tests upsert that table first.
Each pytest run appends TEST_RUNS / TEST_RESULTS and republishes [[Test-Suite-Summary]] and [[Test-Suite-Detailed]].
Each convert appends PROCESS_RUNS: the day, the filename, PDF pages, markdown pages, API key type, and whether a lawyer has approved.
Classified product errors live in [[Error-Code-Catalog]] (HIGH / MEDIUM / LOW). New features register a code there.
How we build tools this way is [[Tool-Build-Practice]].

## Tests, FAQs, memory

Numbered test cases: [[Test-Suite-Summary]]. Plain-English questions: [[Slip-Product-Faqs]].
How the tool was built: [[Product-Overview]]. This session: [[Product-Overview]].
