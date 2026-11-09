<h1 align="center">Contact Center Analytics on Google Cloud</h1>

<p align="center">
  <strong>A year of call-center data, turned into a dashboard that refreshes itself every morning.</strong><br>
  Raw call logs go in; clean tables, automatic quality checks and a live KPI dashboard come out, with no manual steps after setup.
</p>

<p align="center">
  <a href="https://datastudio.google.com/reporting/749f9492-4bf4-43f2-ace8-2d5bda8aaf98">
    <img src="docs/dashboard_overview.png" width="820" alt="Contact Center Performance 2024 dashboard: KPI cards for 71,028 calls, average satisfaction 6.88, 64% resolved on first contact, 56.8% answered within a minute, 15% escalated and 5.73 minutes average hold; charts of calls by month, satisfaction by call reason and hold time by call reason, where billing reasons stand out">
  </a>
</p>

<p align="center">
  <a href="https://datastudio.google.com/reporting/749f9492-4bf4-43f2-ace8-2d5bda8aaf98"><b>Open the live dashboard →</b></a>
</p>

---

## What the data shows (2024)

| Calls | Avg satisfaction | Resolved on first contact | Answered within 1 min | Escalated | Avg hold |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 71,028 | 6.88 / 10 | 64.0% | 56.8% | 15.0% | 5.73 min |

- **Billing calls are where customers get unhappy.** Calls about a billing issue, an overcharge or a refund average **4.7 / 10** in satisfaction; every other reason averages **7.6**.
- **Long holds are the likely reason.** Those same billing calls spend about **9.5 minutes on hold**, against **4.5** for everything else, while call length and queue wait are the same across reasons. Better tools and a better knowledge base for billing agents is the place to start.
- **November is the busy season.** Call volume jumps **12.3%** in November and stays high through December, which matters for staffing.

<p align="center">
  <img src="docs/dashboard_billing_filter.png" width="820" alt="The same dashboard filtered to the Billing Support team, showing its lower satisfaction and longer hold times">
</p>
<p align="center"><sub>Filtered to the Billing Support team: 17,764 calls, average satisfaction 4.72, average hold 9.52 minutes.</sub></p>

---

## How it works

<p align="center">
  <img src="docs/architecture.png" alt="Pipeline: source CSV uploaded to Cloud Storage, read in place by the raw layer, cleaned into the silver layer at 06:00, checked at 06:15, summarised into the gold layer at 06:30, and shown in the dashboard">
</p>

The pipeline follows the **medallion** pattern: the data passes through three layers, each one cleaner than the last.

1. **Raw (bronze).** Call logs are uploaded as CSV files into a Cloud Storage bucket, one folder per day. BigQuery reads them where they sit, untouched, so any day can be reprocessed later.
2. **Clean (silver).** Every morning at 06:00 the data is typed, trimmed and de-duplicated into one row per call. Bad rows are rejected, and every row records which file it came from.
3. **Quality checks.** At 06:15, eight checks run and their results are saved: matching row counts, no duplicates, no missing timestamps, scores in range, no negative durations, and two known problems in the source data.
4. **Ready for reporting (gold).** At 06:30 the clean data is summarised into three small tables: monthly metrics, headline KPIs, and a scorecard per contact reason.
5. **Dashboard.** Data Studio reads only the summary tables and picks up the new numbers by about 07:00.

If a scheduled step fails, an email goes out. Running it costs about **$0 a month**: around 60 MB of storage and a few MB scanned a day, inside the free tiers.

### Two problems found in the source data

- **A daylight-saving gap.** Five calls are stamped 03:00 on 10 March 2024 but say they happened at 2 a.m., an hour that never existed that night. The pipeline works out the hour from the timestamp instead of trusting that column.
- **Calls marked "resolved first time" that were also escalated.** 8,086 calls carry both flags. The pipeline keeps the original flag, marks the conflict, and adds a strict version (resolved and not escalated). Reports use the strict one: **64.0%** instead of the 75.4% the raw flag would suggest.

Both are reported as warnings by the daily checks, so they stay visible instead of being quietly fixed.

---

## The data

**Call Center Metrics (synthetic), 2024**: 71,028 calls with 28 columns covering 1 January to 31 December 2024, including channel, contact reason, team, satisfaction score, first-contact resolution, escalation, queue wait, hold time and duration. From [Real World Fake Data](https://sonsofhierarchies.com/real-world-fake-data/), Season 4, by Mark Bradbourne ([GitHub](https://github.com/MBradbourne/real-world-fake-data)). Real call-center logs are rarely public because they contain customer data, so this dataset is synthetic.

---

## Reference

### Tables

| Layer | Table | What it holds |
|---|---|---|
| Landing | `gs://…-landing/raw/call_center/ingest_date=YYYY-MM-DD/*.csv` | Raw files, one folder per ingest day |
| Bronze | `bronze.call_center_raw` | External table over the bucket: every column as text, values untouched, new files picked up automatically |
| Silver | `silver.calls` | Typed and de-duplicated (one row per `call_id`, latest ingest wins), with derived dates, quality flags and lineage (`source_file`, `ingest_date`, `processed_at`). Partitioned by `call_date`, clustered by `team` and `contact_channel` |
| Gold | `gold.call_metrics_monthly` | Month × team × channel × call type × reason (1,248 rows). Stores only sums and counts, so ratios are computed at report time and stay correct under any filter |
| | `gold.kpi_monthly` | One row per month: headline KPIs plus month-over-month change |
| | `gold.contact_reason_scorecard` | Full-year scorecard per contact reason, ranked by volume and satisfaction, compared with the overall average |

### Daily schedule (America/Guatemala)

| Time | Scheduled query | What it does |
|---|---|---|
| 06:00 | `daily_silver_build` | Rebuild `silver.calls` from every file in the bucket |
| 06:15 | `daily_dq_checks` *(optional)* | Append the 8 quality-check results to `silver.dq_check_log` |
| 06:30 | `daily_gold_build` | Rebuild the three gold tables |

### Quality checks (`sql/04_silver_checks.sql`)

**FAIL** means the pipeline is broken; **WARN** means a known source issue that is handled and reported.

| Check | Result |
|---|---|
| Silver row count matches bronze (71,028) | PASS |
| No duplicate call IDs · no null timestamps · no null CSAT · CSAT within 1–10 · no negative durations | PASS |
| Resolved first time but escalated | WARN, 8,086 calls |
| Source `hour_of_day` disagrees with the timestamp | WARN, 5 calls |

### KPI definitions

| KPI | Definition |
|---|---|
| CSAT (satisfaction) | Average survey score, 1–10. *Top-2-box* = share of 9s and 10s |
| FCR (first-contact resolution) | Calls resolved on first contact **and** not escalated ÷ calls |
| Service level (≤ 1 min) | Calls that waited ≤ 1 minute in queue ÷ calls (source wait times are whole minutes) |
| Escalation rate · Dropped rate | Escalated calls ÷ calls · Dropped calls ÷ calls |
| Avg hold / wait / duration | Total minutes ÷ calls |

In Data Studio each KPI is a calculated field over the stored sums, for example `SUM(csat_sum) / SUM(csat_responses)`.

### Files

```
sql/
  01_bronze_create.sql       external table over the landing bucket
  02_bronze_profile.sql      row counts, uniqueness, castability
  03_silver_build.sql        typed, de-duplicated silver table   (scheduled 06:00)
  04_silver_checks.sql       8 data-quality checks
  05_gold_build.sql          three gold tables                   (scheduled 06:30)
  06_gold_verify.sql         gold totals vs expectations
  07_pipeline_freshness.sql  last build time per layer
  08_dq_check_log.sql        checks + timestamp, appended daily  (scheduled 06:15)
docs/
  architecture.png / .mmd
  dashboard_*.png
```

---

## Build it yourself

1. Create a Google Cloud project with billing enabled (scheduled queries need it). Create a bucket and three BigQuery datasets, `bronze`, `silver` and `gold`, all in `us-central1`.
2. Upload the CSV to `gs://<bucket>/raw/call_center/ingest_date=<YYYY-MM-DD>/`.
3. Replace `cx-medallion-gagp` with your project ID in `sql/`, then run files 01 to 06 in order.
4. Schedule `03` and `05` (plus `08`, with destination `silver.dq_check_log` and *Append*) as daily scheduled queries.
5. In Data Studio, connect `gold.call_metrics_monthly` and `gold.contact_reason_scorecard`, and add the calculated fields from the KPI definitions above.

---

## Limitations and next steps

- **Orchestration.** The steps run on a clock, so the gold build doesn't wait for silver to succeed. Next: Dataform or Cloud Composer, for runs that respect dependencies and alert on failure.
- **Full rebuilds.** Silver is rebuilt from every file each day. At larger volumes, switch to an incremental `MERGE` on new days only.
- **Load on arrival.** Trigger the load when a file lands (Cloud Storage → Eventarc → Cloud Run or Workflows) instead of waiting for the morning.
- **Synthetic IDs.** Agent and customer IDs are unique on every row, so per-agent scorecards and customer-level analysis aren't possible with this data.

---

Made by [@GabGP](https://github.com/GabGP). Built with Cloud Storage, BigQuery, SQL and Data Studio.
