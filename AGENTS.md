# Agent instructions

## Purpose and scope

Maintain a reproducible OpenAlex search and eligibility-screening workflow for literature reviews of continuous sign language recognition (CSLR). The primary output is `html-report/index.html`, with exact searches, reconciled counts, screening criteria, candidate decisions, and linked evidence.

Coverage matrices and comparative analysis of review contents have moved to another repository. Keep this repository focused on discovery, screening, provenance, and reporting.

The research window begins in 2020. Saved searches currently end on 2026-10-25; a report rebuild does not extend that cutoff. For a requested search update, record an explicit new end date and preserve earlier runs.

## Structure and sources of truth

- `work/analysis_config.json`: active runs, selected query IDs, expected candidate count, and report-edition metadata.
- `work/queries*.json`: retrieval configurations. Run-local configurations describe historical executions.
- `work/runs/`: raw API responses, manifests, exports, and execution snapshots.
- `work/screening.json`: AI proposals, criterion assessments, evidence references, and assessment histories.
- `work/manual_decisions.csv`: independent human verdicts. Never replace these with AI proposals or infer them from supplied papers.
- `work/manual_assessments.json`: researcher reasons, access notes, citation concerns, and separately attributed verification notes. `no_access` is an access status, not an eligibility verdict. Preserve manual/AI disagreements explicitly; case-specific manual exclusions do not automatically change M1–M3.
- `work/sources/`, `work/sources.json`, and `work/assessment_batches/`: archived source material, acquisition metadata, and assessment inputs.
- `work/evidence.json`, `work/web_checks.json`, and `work/merge_decisions.json`: supporting evidence and audit records.
- `work/archive/` and `work/decisions.md`: preserved revisions and methodological history. Historical decisions may have been superseded.
- `work/scripts/`: reusable Python tooling. `report.py` builds the corpus, summary, screening exports, HTML/data snapshot, and per-paper reports.
- `html-report/`: generated publication artifacts. `.github/workflows/pages.yml` rebuilds and verifies saved results, then publishes this directory to GitHub Pages on pushes to `main` or manual runs on `main`. Set the repository's Pages source to GitHub Actions before the first deployment.
- `prompts/`: task templates, not authoritative candidate counts or current protocol definitions.

Edit source inputs or generators, not generated reports. Keep the README a concise introduction with basic reproduction commands; put detailed operational guidance here or in script docstrings.

## Screening and evidence

Use the current M1–M3 criteria displayed by `work/scripts/html_report.py`:

- **M1 — Review purpose:** the paper synthesizes previous research, rather than presenting primary methods, datasets, or experiments with only background literature discussion.
- **M2 — CSLR coverage:** it compares at least two prior studies on recognition of sequences of linguistic signs in continuous signing, addressing methods, datasets, or evaluation. Incidental mentions, isolated-sign or fingerspelling coverage alone, and translation without qualifying recognition coverage do not qualify.
- **M3 — Vision-based scope:** it covers video/RGB, depth, or pose/skeleton approaches to CSLR. Sensor-only reviews without this coverage do not qualify.

Broader reviews may qualify. Start with title/abstract screening; exclude only on clear evidence of a failed criterion. At this stage, `include` means proposed advancement to full-text assessment. Full-text inclusion requires all criteria to pass, at least two distinct qualifying studies, and a recorded title/abstract assessment history.

Use `include`, `exclude`, `uncertain`, or `not_screened`, and record the screening stage. AI verdicts remain proposals. For exclusions, identify each failed criterion and supporting evidence. For uncertainty, record the unresolved issue and next action.

Never invent publications, identifiers, findings, quotations, metadata, or successful executions. Base content claims on inspected material, not titles. Record the DOI or OpenAlex ID, evidence level (`metadata_only`, `abstract_only`, or `full_text`), source path/URL, and supporting passage or locator. Distinguish author conclusions from interpretation and state access limitations.

Use saved sources first. Targeted acquisition for existing candidates does not add discovery candidates. Archive new source bytes, extracted text, and provenance under `work/sources/`; do not overwrite existing archives. PDF extraction/import uses optional `pypdf` in a virtual environment:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install pypdf
```

Consult `fetch_sources.py --help` and `import_local_pdf.py --help` for acquisition options. Generated paper reports are capped at 150 words, including their heading; detailed evidence belongs in linked JSON.

## Retrieval and reproducibility

- Use `https://api.openalex.org`. Before implementing or changing queries, read `https://help.openalex.org/api/llm-quick-reference/` and the relevant official documentation at `https://help.openalex.org`.
- Resolve and verify OpenAlex IDs before filtering by author, institution, source, topic, publisher, or funder. Do not silently choose ambiguous matches or filter by entity names.
- Read `OPENALEX_API_KEY` from the environment or local `.env`, using `.env.example` as the setup template. Never commit or print credentials.
- Default to a cumulative limit of 30% of daily OpenAlex credits per task, including retries. Record the limit and usage in configuration and manifests. Historical configurations use a 300-credit cap; do not rewrite their accounting. Explain any necessary budget change to the user before spending against it.
- Check current documented costs and rate limits before live retrieval. Use timeouts, bounded retries, exponential backoff, and `Retry-After` handling.
- Save each new run separately under `work/runs/`, preserving raw responses, configuration, exports, and a manifest. Completed runs are immutable. Resume interrupted runs only with identical configuration and a logged resume event.
- Deduplicate by OpenAlex ID and normalized DOI while retaining all query/run provenance and aliases. Resolve cross-run DOI conflicts explicitly.
- Reuse saved responses for debugging and offline verification. Derive counts, tables, and figures through scripts rather than manually maintained totals.

## Updating and verifying

Work in small, verifiable stages. After retrieval, screening, evidence, or analysis changes, update the relevant saved inputs and `work/analysis_config.json` as needed, then run from the repository root:

```sh
python3 work/scripts/report.py
python3 work/scripts/verify.py
```

These commands use Python 3.10+ and the standard library, without network access. Report generation automatically updates the report timestamp when manual decisions or assessment notes change. For other new reporting editions, set `report_generated_utc` explicitly. Verify that HTML, data, evidence links, and counts agree before handing off.

For relevant code changes, also run the existing offline tests:

```sh
python3 -m unittest discover -s work/scripts -p 'test_*.py'
```

Give scripts a short description and usage example in their docstrings. Explain consequential methodological choices plainly. Finish with a concise account of changed files, validation results, and material limitations.

## Known issues after the repository split

The root `protocol.md` was removed, but `retrieve.py` still attempts to snapshot it for new runs, and historical screening metadata and prompts still reference it. Before new retrieval or work on these components, reconcile those dependencies with the retained screening criteria. Archived run protocols are historical snapshots, not the current screening authority. Screening tests now use their own file as a synthetic evidence-path fixture.

`prompts/ai-screening-prompt.md` also contains an older candidate count and a more detailed per-paper report format. Use the active selection and current generator contract instead. Do not recreate removed matrix-analysis files to satisfy stale references.
