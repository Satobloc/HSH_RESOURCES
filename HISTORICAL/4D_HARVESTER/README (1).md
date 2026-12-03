# Fourth-Dimension History Research Collection

> **SEARCH-SOFTWARE ACCESS — USE THE CONNECTED GITHUB TOOL**
>
> Use the connected **GitHub tool** as the assistant/worker interface for repository-resident search software: inspect repository documentation, source files, request/configuration records, dispatch a documented GitHub Actions workflow when one exists, and retrieve its artifacts, manifests, receipts, and results through GitHub. Mysearch and Mersearch are not standalone ChatGPT connector tools; generic GitHub code search is not execution of either engine. If the required GitHub operation or workflow is unavailable, disclose the blocker and do not claim a search ran.
>
This is a dedicated evidence-acquisition workspace for investigating the history of physical/spatial higher-dimensional thought, the Zöllner–Slade affair, the association of the fourth dimension with spiritualism, and possible academic/professional consequences.

It is **not** a historical synthesis and does not pre-judge whether stigma caused any particular career or research outcome.

## Contents

- `HISTORICAL/4D_HARVESTER/source_registry.json` — known acquisition routes, API status, authentication, and limitations.
- `HISTORICAL/4D_HARVESTER/research_questions.md` — questions, candidate people, career-evidence protocol, and acquisition sequence.
- `HISTORICAL/4D_HARVESTER/seed_file_register.json` — provenance and hashes for the initial user-provided materials.
- `HISTORICAL/4D_HARVESTER/ddb_vierte_dimension_results_2026-11-05.txt` — small user-provided Deutsches Zeitungsportal capture.
- `HISTORICAL/FOURTH_DIMENSION_HISTORY/harvested/runs/` — immutable per-run JSONL records and run manifests (created by the first `--apply` run).
- `HISTORICAL/FOURTH_DIMENSION_HISTORY/harvested/objects/` — content-addressed downloads, only when separately requested and rights-qualified.

The harvester implementation and its operating instructions are in `HISTORICAL/4D_HARVESTER/` (`harvest.py` and `README.md`). Its only generated-output target is `HISTORICAL/FOURTH_DIMENSION_HISTORY/harvested/`.

## Evidence handling

A source hit records a discovery, not a finding. Newspaper pages require full-article inspection and, where possible, page-image verification. Professional consequences require appointment/committee/correspondence/diary/editorial evidence. Distinguish documented causation from a documented career event with unknown cause, a corroborated pattern, and temporal association.

The original 21 November 1924 *Neues Wiener Tagblatt* issue PDF supplied as a 93.6 MB attachment is registered by SHA-256 but is not copied into Git. It contains the two-page Feuilleton article “Das Problem des Vierdimensionalen” on PDF pages 2–3. Keep the original in a separate local source store or approved large-file store; do not replace it with OCR text.

The smaller Deutsches Zeitungsportal result capture is retained at `HISTORICAL/4D_HARVESTER/ddb_vierte_dimension_results_2026-11-05.txt`. Its reported `42,708` total is the portal's hit count for the literal query `vierte dimension`, not a count of relevant documents. The separate `HISTORICAL/FOURTH_DIMENSION_HISTORY/seed_inputs/` directory contains the 24 November 2026 news-feed triage note.

## Scraper boundaries

The harvester is dry-run by default. Repository writes are restricted to `harvested/`. Original sources, existing historical files, source indexes, `PRIOR_ART`, private-workspace, quarantine, and sandbox trees are outside its write scope. API keys are read from environment variables and must never be placed in the repository or run manifest.
