# Warehouse operation evidence — 2026-12-15

This file records one manual weekly refresh and liveness check of the production warehouse. It is evidence of operation, not a claim of unattended automation or third-party use. Local paths, exclusion directory names, commit subjects, and account identifiers are intentionally omitted.

## Result summary

- Local loader run finished writing its run-ledger rows at 2026-12-15T12:30:29-12:30:30Z with exit code 0.
- BigQuery reload completed successfully: 9/9 `LOAD` jobs reached `DONE` with no failed loads (2026-12-15 12:44:48-12:45:34 UTC).
- Cloud Run `GET /health` returned HTTP 200 and `{"status":"ok"}` at 2026-12-15T12:47:25Z.

## BigQuery load jobs

The raw-layer tables were replaced from locally regenerated snapshot files, following steps 1-2 of the README "Weekly refresh" procedure (`--replace`, not append). Step 3, the public telemetry export, was not run; see "Limits of this evidence".

| table | load job started (UTC) | job id | state | bytes processed |
|---|---:|---|---|---:|
| `raw.articles` | 2026-12-15 12:44:48 | `bqjob_r7120779f357db331_000001a279bbe27b_1` | DONE | 5,243 |
| `raw.cost` | 2026-12-15 12:44:55 | `bqjob_rdae3aeec4cd9ebb_000001a279bbfa05_1` | DONE | 1,365 |
| `raw.git_commits` | 2026-12-15 12:45:00 | `bqjob_r734d1c8a46cd1cf1_000001a279bc12fb_1` | DONE | 374,877 |
| `raw.kpi_snapshots` | 2026-12-15 12:45:06 | `bqjob_r5643a3268a774d58_000001a279bc27ef_1` | DONE | 16 |
| `raw.lessons` | 2026-12-15 12:45:14 | `bqjob_r32e8d2ada08fa31_000001a279bc46c3_1` | DONE | 25,464 |
| `raw.load_runs` | 2026-12-15 12:45:19 | `bqjob_r60cebfad9dae1c7e_000001a279bc5bf1_1` | DONE | 1,284 |
| `raw.metrics_monthly` | 2026-12-15 12:45:23 | `bqjob_r1fec6589517269bc_000001a279bc7184_1` | DONE | 0 |
| `raw.session_stats` | 2026-12-15 12:45:28 | `bqjob_r19b88a1f5bd81b32_000001a279bc8074_1` | DONE | 896 |
| `raw.x_posts` | 2026-12-15 12:45:34 | `bqjob_r520aa45fde75c068_000001a279bc94fa_1` | DONE | 1,492 |

## Post-load checks

```text
raw.articles:       36 rows, latest published_date = 2026-12-06
raw.git_commits:    1,828 rows, latest committed_at = 2026-12-14 14:17:57 UTC
raw.session_stats:  16 rows, latest stat_date = 2026-12-13
raw.article_chunks: 442 rows across 36 distinct articles
```

A consumer-side mart query also ran after the reload:

```text
marts.mart_ship_velocity, latest 3 months:
2026-12-01: articles=2, commits=172, x_posts=0, total=174
2026-11-01: articles=0, commits=80,  x_posts=0, total=80
2026-10-01: articles=1, commits=779, x_posts=1, total=781
```

## Cloud Run state

- URL checked: `https://rag-api-kgjvrywpmq-uc.a.run.app/health`
- Ready revision: `rag-api-00003-6gf`
- Revision created: 2026-08-12T23:39:50Z
- Scaling bounds on the serving revision template: minScale=0, maxScale=1
- Traffic: 100% to the ready revision
- Runtime identity: dedicated service account (account identifier omitted here)

Cloud Logging contained the corresponding HTTP 200 entries for `GET /health` during this check. The returned request entries were 2026-12-15T12:05:05Z, 12:20:25Z, and 12:47:25Z, all `GET /health` with HTTP 200. The service scales to zero when idle, so a cold start precedes the first log entry; that is expected behavior, not a failure.

## Recent BigQuery activity window

`INFORMATION_SCHEMA.JOBS_BY_USER` for the 30 days ending 2026-12-15 showed warehouse activity on four distinct dates. This table is a point-in-time snapshot from a query that started at 2026-12-15T12:45:55Z; later jobs are outside the snapshot. Query counts on 2026-12-15 include this audit itself and must not be read as external consumption.

| day (UTC) | job type | jobs | bytes processed |
|---|---|---:|---:|
| 2026-12-15 | LOAD | 9 | 410,637 |
| 2026-12-15 | QUERY | 13 | 10,782,942 |
| 2026-12-12 | QUERY | 3 | 549,046 |
| 2026-12-06 | LOAD | 2 | 390,904 |
| 2026-12-06 | QUERY | 4 | 1,077,989 |
| 2026-11-28 | LOAD | 9 | 376,433 |
| 2026-11-28 | QUERY | 2 | 28,967 |

## Limits of this evidence

1. **Manual operation only.** This evidence does not establish unattended scheduling. No user `launchd` agent for this warehouse was found on the machine at audit time.
2. **No third-party consumption is claimed.** The Cloud Logging HTTP entries returned for the audit window were `GET /health` only; no `POST /query` usage was observed. At least one health check was issued by this audit itself.
3. **Two loader warnings remain unresolved.** `raw.metrics_monthly` is still empty because the loader found no monthly summary table in its source, and `raw.kpi_snapshots` loaded one row while recording an import fallback warning. These are data-quality gaps, not hidden successes. The load ledger also records skipped lines/files and excluded sources; those skips mean the tables are not a complete census of every local source.
4. **`raw.article_chunks` follows a separate append/update path.** It was not part of the nine-table full snapshot reload; the count above verifies corpus presence after the separate embedding-index flow, not a re-embed performed on 2026-12-15.
5. **The public telemetry export was not run.** Only steps 1-2 of the weekly refresh were executed. The portfolio-side telemetry artifact still has `generated_at=2026-10-04T09:02:26Z`, so the public page does not reflect this warehouse refresh.
