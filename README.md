# CAPKN · Hospitality Job Verifier

**Trust your data.** Compare two authorized job-listing CSV exports before updating a job board. Missing from an export does **not** prove a vacancy has closed.

[View CAPKN on Apify](https://apify.com/capkn/hospitality-job-verifier) · [Prefilled public example](https://apify.com/capkn/hospitality-job-verifier/examples/compare-two-hospitality-job-listing-csvs)

## Catch silent changes in job feeds

An unchanged total does not mean an unchanged feed: compare stable **posting IDs** (not aggregated job-group IDs), titles and locations. Check scope and completeness before treating a missing posting as evidence.

## Closure-alert pilot (synthetic, offline)

[Download the interactive alert-check demo](CAPKN-Alert-Check.html) and open the saved HTML locally. It includes four fictional board scenarios: empty board, changed board identity, equal count with a missing ID, and stable board. [Download the n8n workflow JSON](CAPKN-n8n.json), import it into your own n8n instance and run manually with its built-in examples. It has no credentials, network calls, scheduled triggers, automatic closures or paid Actor calls. It is a separate pilot, not a claim that the Apify Actor is integrated with n8n or that the marketplace has accepted the template.

For real use, independently verify both authorized snapshot identities and completeness, counts, timestamps and IDs. The pilot flags suspicious cases, but cannot independently authenticate upstream declarations or prove a vacancy closed. Compare posting IDs at the same source granularity. Never connect the pilot to automatic closure or deletion. Review manual outputs before notifying anyone.

## Interactive 100-row demo

[**Try the live demo — no download or account required**](https://ulvicapkin.pages.dev/capkin/demo/). Alternatively, [download the interactive demo](CAPKN_Feed_Demo.html) (choose **Download raw file** on GitHub and open the saved HTML locally). Both fictional exports contain 100 rows, but comparing IDs reveals 5 missing, 5 new and 10 changed entries; 85 remain unchanged. Switch to incomplete coverage to see why missing IDs require verification. The browser demo compares only its built-in synthetic sample and starts no paid Actor run; the downloadable version also works offline. For your own authorized exports use the separate input helper below and review Apify pricing before running.

## 30-second fictional example

Two exports both contain three listings, but their IDs differ.

| ID | Expected result | Evidence |
| --- | --- | --- |
| DEMO-A | Changed in export | Title and location changed |
| DEMO-B | Missing from later export | Verify with source; not proof of closure |
| DEMO-C | Unchanged | Title and location match |
| DEMO-D | New in later export | Restaurant Supervisor, New York |

Viewing this static demo is free; it triggers no Actor run. The listed price is $0.02 per completed audit on Apify. Review platform pricing and any usage charges before running.

## Prepare CSV input offline

[**Download the V3 CSV input helper**](CAPKN_CSV_Input_Helper_v3.html) (open the file on GitHub and choose **Download raw file**, then open the saved HTML locally). Select two authorized CSV exports, confirm scope and coverage, and generate JSON for the existing Apify Actor. The helper performs preliminary checks in your browser and makes no network request; it neither runs an audit nor charges you. Review prepared input before submitting it to Apify, whose storage and pricing terms apply.

V3 accepts a bounded set of recognized field aliases and reordered columns, while preserving stable IDs, capture timestamps, explicit permission, scope and independent completeness declarations. It rejects ambiguous or unsupported columns. Local checks: 13/13 JavaScript validation scenarios, 1/1 normalized input against the comparison core, and 9/9 actual Chromium UI checks using fictional files (including no network requests and mobile width). These are not live Actor or customer tests. [Previous V2 helper](CAPKN_CSV_Input_Helper_v2.html) remains available. Before sending real exports to Apify, confirm restricted access for the run and its stores; do not submit confidential or personal data.

## Integration guide

1. Export two authorized snapshots of the **same employer and board scope**, using stable IDs and timestamps. Confirm independent source counts and completeness; row counts copied from the files are not independent evidence.
2. Preserve the six headers below. Do not include applicant data, credentials or customer secrets.
3. Open the prefilled Apify example above and inspect the pricing and input fields before running. Replace the fictional CSVs with supported authorized data and declare scope, dates, counts and completeness truthfully.
4. Compare output rows to trusted upstream evidence. New-only or filtered datasets are not complete snapshots. If identity, dates, scope or completeness are uncertain, hold for human review.
5. Treat every result as a review aid, not permission to delete, close, publish or modify any vacancy.

## Example data (fictional)

Before CSV:

```csv
employer,board,jobId,title,location,capturedAt
demo-hospitality,us-management,DEMO-A,Restaurant Manager,New York,2026-12-01T00:00:00+00:00
demo-hospitality,us-management,DEMO-B,Bar Manager,New York,2026-12-01T00:00:00+00:00
demo-hospitality,us-management,DEMO-C,Food & Beverage Manager,New York,2026-12-01T00:00:00+00:00
```

After CSV:

```csv
employer,board,jobId,title,location,capturedAt
demo-hospitality,us-management,DEMO-A,Restaurant Operations Manager,Chicago,2026-12-02T00:00:00+00:00
demo-hospitality,us-management,DEMO-C,Food & Beverage Manager,New York,2026-12-02T00:00:00+00:00
demo-hospitality,us-management,DEMO-D,Restaurant Supervisor,New York,2026-12-02T00:00:00+00:00
```

Expected review states (not a live execution receipt):

```csv
jobId,expected_state,changedFields
DEMO-A,changed_in_export,title|location
DEMO-B,removed_from_export,
DEMO-C,listed_unchanged,
DEMO-D,newly_listed_in_export,
```

## Scope and safety

This repository contains synthetic example data, documentation and a standalone browser-local input helper. It contains no commercial Actor code, API keys, customer data or live integration. CAPKN does not scrape job boards, confirm real-world job status, process applicant information or make live changes. The downloadable closure-alert workflow is a manual synthetic pilot only; no live Apify integration, Make integration or official n8n marketplace approval is claimed. Expected outcomes are static, not a certification of a live API run.

For an evaluation, supply a previously reviewed, authorized and anonymized comparable export pair. Measure accepted differences, false positives and reviewer time before integrating. Use the [official Apify product](https://apify.com/capkn/hospitality-job-verifier) for product feedback.

**CAPKN · Trust Your Data**
