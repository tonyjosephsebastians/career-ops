# Architecture

## System Overview

Career-Ops is a local job-search pipeline coordinated by Codex plus checked-in
mode files and utility scripts.

Core paths:
- Single evaluation: job URL or JD text -> evaluation -> report -> PDF -> tracker line
- Portal scan: configured companies and search queries -> discovered URLs -> pipeline
- Batch processing: `batch-input.tsv` -> `batch-runner.sh` -> parallel `codex exec` workers
- Dashboard: Go TUI that reads the canonical tracker and report metadata

## Evaluation Flow

1. Input arrives as raw JD text or a job URL.
2. Playwright or WebFetch extracts the job description.
3. The agent classifies the role archetype.
4. The mode files drive the six evaluation blocks.
5. `generate-pdf.mjs` renders the tailored HTML CV to PDF with Playwright.
6. A TSV tracker row is written to `batch/tracker-additions/`.
7. `merge-tracker.mjs` merges that row into `data/applications.md`.

## Batch Processing

The batch system processes multiple offers in parallel:

```text
batch-input.tsv -> batch-runner.sh -> N x codex exec workers
                   batch-state.tsv
```

Each worker receives the fully resolved `batch-prompt.md` instructions and is
expected to produce:
- A markdown report in `reports/`
- A PDF in `output/`
- A tracker TSV line in `batch/tracker-additions/`
- A final JSON summary on stdout for the orchestrator to parse

The orchestrator manages locking, retries, resumability, report numbering, and
post-run verification.

## Data Flow

- `cv.md` -> canonical candidate CV
- `article-digest.md` -> proof points and expanded evidence
- `config/profile.yml` -> identity, target roles, compensation, narrative
- `portals.yml` -> scanner targets and search queries
- `templates/states.yml` -> canonical tracker states
- `templates/cv-template.html` -> PDF template

## Integrity Scripts

- `merge-tracker.mjs` merges staged TSV additions into the tracker
- `verify-pipeline.mjs` checks statuses, duplicates, broken report links, and TSV health
- `dedup-tracker.mjs` removes duplicate company-role rows
- `normalize-statuses.mjs` maps aliases to canonical tracker states
- `cv-sync-check.mjs` validates setup consistency

## Dashboard

The `dashboard/` directory contains a standalone Go TUI that reads the tracker,
computes metrics, previews reports, and supports inline status updates.
