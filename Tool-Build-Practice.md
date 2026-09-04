# Tool Build Practice
> Satyagraha Law Group — SLIP PDF to Markdown Ingestion Tool. Research project; not legal advice. [Repo docs](https://github.com/Satyagraha-Law-Group/pdf-to-markdown/tree/main/docs)


Best practices learned while building the SLIP PDF to Markdown Ingestion Tool. Apply these to every new Satyagraha Law Group tool.

1. **One sqlite book.** Identity, GUBERNATIO, TEST_CASES, TEST_RUNS, PROCESS_RUNS, and ERROR_CODES live together and share the sibling `.bak`.
2. **Tests upsert the catalog first.** A new test case is a row in TEST_CASES (`TC-XXX-NNN` stays stable). Reports are generated from the tables, not from a disposable pytest dump.
3. **Two reports every run.** Test-Suite-Summary (totals, recent runs) and Test-Suite-Detailed (every case plus files processed that day).
4. **Process metrics on every convert.** Day, filename, PDF pages, markdown pages, API key type (`local_tesseract` or provider), status, approved yes/no.
5. **Error codes before features ship.** `SLIP-E-NNN`, type, HIGH/MEDIUM/LOW, message, suggested resolution. Publish Error-Code-Catalog markdown and HTML.
6. **Satyagraha header and footer** on every doc and report (Rig Veda, Aristotle, research disclaimer, site index / Calendly / channels).
7. **Wiki graph.** Related files use Obsidian `[[Name]]` plus relative hrefs so HTML readers can click through.
8. **Three-word names.** `Word1-Word2-Word3-vN-DD-MM-YYYY-HH-MI-SS`. Living files keep the first-created stamp.
9. **Never store raw API keys.** Fingerprint plus provider only. Sentinel lease for remote APIs.
10. **Memory.** Update Tool-Creation-Memory (global) and Session-Learning-Notes (session) in place after each slice. Git only after Anil approves.
11. **Engine choice.** Before convert (including `--force`), ask 1 Local Tesseract or 2 Mistral AI. Do not pick `--engine` yourself.
