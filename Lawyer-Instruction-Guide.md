# Lawyer Instruction Guide

> Satyagraha Law Group — **SLIP PDF to Markdown Ingestion Tool**. Research project; not legal advice or a solicitation. [satyagraha.com](https://www.satyagraha.com)

Source of truth also lives in the [repository docs](https://github.com/Satyagraha-Law-Group/pdf-to-markdown/tree/main/docs).

---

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
# Satyagraha Law Group

# PDF to Markdown — Lawyer Instruction Guide

**Family:** SLIP — Satyagraha Law Group Legal Intelligence Platform

SLIP PDF to Markdown Ingestion Tool. No Python required after someone has run deploy.

1. Put PDFs in `0_01_RAW_PDF`.
2. Ask whoever keeps the machine to run convert, or open the web page if it is running.
3. Open `20_03_CLEAN_MARKDOWN`. A convert is **staging** until a Satyagraha lawyer runs approve; only then is GUBERNATIO closed for downstream work.

Same PDF under a new name is converted **once**. Duplicates go to `50_90_DUPLICATES` and are never deleted by the tool.

After SHA-256, **GUBERNATIO** (Latin: governance, steering, direction, administration) is the gate: already DONE means duplicate, and the identity registry is updated second. A Mistral convert takes a short key lease so two lawyers cannot spend the same API key at once; if that lease is held you will see **HALT** and the PDF stays in RAW. Local Tesseract does not take a lease. A file over 100 pages or 100 MB is split at Ready for Doc Link. You still get **one** markdown. The extra part files are deleted. The original PDF sits in its own folder under `60_90_PROCESSED`.

![[Convert-Pipeline-Flowchart|Convert happy-path flowchart]]

- Tool folder: `D:\satyagraha\VAULT\Satyagraha Law Group\SLIP_DOCUMENT_PROCESSING\Convert-PDF-TO-MARKDOWN-01`
- SLIP root: `D:\satyagraha\VAULT\Satyagraha Law Group\SLIP_DOCUMENT_PROCESSING`
- Public repo: https://github.com/Satyagraha-Law-Group/pdf-to-markdown

For an LLM: open `playbooks/01-Deploy-Scaffold.md` and point it at that GitHub URL.
