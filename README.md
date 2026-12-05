# CSLR review search and screening

A reproducible workflow for finding and screening literature reviews of continuous sign language recognition (CSLR). It preserves OpenAlex searches, source evidence, AI screening proposals, and independent manual decisions in a browsable report. Coverage-matrix analysis is maintained in a separate repository.

**[Open the HTML report](html-report/index.html)** for candidates, search filters, eligibility criteria, and linked paper assessments. The saved searches cover 1 January 2020–25 October 2026; rebuilding does not retrieve newer publications.

## Repository layout

- `html-report/` — generated report, paper assessments, evidence exports, and nginx Docker packaging.
- `work/` — search configurations, archived runs and sources, screening inputs, and generated data.
- `work/scripts/` — retrieval, source acquisition, report generation, and verification scripts.
- `prompts/` — reusable AI screening instructions; check against the active selection before use.
- [AGENTS.md](AGENTS.md) — contributor workflow, evidence rules, and known maintenance issues.

## Use the saved results

From the repository root, rebuild and verify offline with Python 3.10+ (standard library only):

```sh
python3 work/scripts/report.py
python3 work/scripts/verify.py
```

Open `html-report/index.html` locally, or serve it at `http://localhost:8080` with Docker:

```sh
docker build -t cslr-report html-report
docker run --rm -p 8080:80 cslr-report
```

To record a manual verdict, edit only the `decision` field in [work/manual_decisions.csv](work/manual_decisions.csv): `include`, `exclude`, `uncertain`, or `not_screened`. Reasons and access notes live in [work/manual_assessments.json](work/manual_assessments.json); `NO_ACCESS` does not mean exclusion. Then rebuild and verify. AI assessments live separately in `work/screening.json`; active runs and queries are selected in `work/analysis_config.json`.

Live retrieval requires `OPENALEX_API_KEY` in `.env` (see [.env.example](.env.example)) and the maintenance steps in `AGENTS.md`. Optional PDF extraction requires `pypdf`; neither is needed to view or rebuild the saved report.
