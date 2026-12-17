# games-testing: testing history, 18 Oct to 17 Dec 2026

Last updated 17 Dec 2026.

## 1. Scope and sources

- **Repository:** `FChecklist/games-testing`, default branch `main`, not archived. It holds notes, plans and runner scripts for the Corporate Games test programme (Tambola, Bingo, Snakes and Ladders, Luck by Chance, Lucky Draw, Tic Tac Toe, and the home and console sites). It is not a product; its runs test the game repositories.
- **Window:** 18 Oct 2026 to 17 Dec 2026. GitHub run dates are UTC dates. Registry dates are used as written.
- **Master note (source of truth for the group):** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md (this repository is in its section 6, "Games").
- **Registry:** `tests.csv` row 138 (games-testing `suite-smoke-shard`, latest run in window). The full `tests.csv` was searched for this repository name on 17 Dec 2026.
- **CI source:** the GitHub Actions run list for this repository, collated on 17 Dec 2026, with job-level detail for the latest failing run. The run list was not re-fetched for this document.
- **Test commands:** section 6 lists them from the workflow file and the `suite-smoke` folder. No test was run to write this document.

## 2. Dated test and check runs

| Date (UTC) | Layer | What | Count or result | Commit | Source |
|---|---|---|---|---|---|
| 17 Nov 2026 to 20 Nov 2026 | Mixed (suite smoke, sharded) | Workflow `suite-smoke-shard` (26 runs, all in window) | 7 success, 18 failure, 1 cancelled. Test-case count per run `unverified` | Latest: `203dcd8f459534c34f11642dabac175ba6aaf1e5` | CI run list for this repo; `tests.csv` row 138 |
| 20 Nov 2026 03:02 | CI, sharded suite (aggregate job) | Latest run, branch `main`, red | Failure at job `aggregate`, step `Run node -e` (inline tally script; step text is cut in the source) | `203dcd8f459534c34f11642dabac175ba6aaf1e5` | `tests.csv` row 138; run `44664914171` |
| 18 Oct 2026 to 17 Dec 2026 | Unit, integration, browser/UI, API, security, performance, audit, live smoke | No other registry row names this repository | 0 rows | n/a | `tests.csv`, `audits.csv` (search on repository name) |

Notes:

- Registry row 138 gives the count as `unverified` and the result as a failure. It does not give the number of failed test cases.
- Rows 2 and 3 of `tests.csv` (28 Nov 2026) are paper-model walks of the Housie and Bingo sites. They are not test runs of this repository, and this document does not count them. Master note, section 6, records that they are not play tests.
- A note named `notes/SMOKE-100M-FINAL-2026-11-04.md` is in `notes/`. Its date is before the window, so it is not counted here. The file was not opened for this document.

## 3. CI run counts in window, per workflow

Twenty-six runs were fetched in total; all 26 fall in the window.

| Workflow | In window | Success | Failure | Cancelled or skipped | Oldest to newest (UTC) |
|---|---|---|---|---|---|
| suite-smoke-shard | 26 | 7 | 18 | 1 | 17 Nov 2026 to 20 Nov 2026 |

## 4. Latest run per workflow

| Workflow | Date and time (UTC) | Commit | Branch | Result | URL |
|---|---|---|---|---|---|
| suite-smoke-shard | 20 Nov 2026 03:02 | `203dcd8f459534c34f11642dabac175ba6aaf1e5` | `main` | failure (job `aggregate`) | https://github.com/FChecklist/games-testing/actions/runs/44664914171 |

No run is recorded after 20 Nov 2026 in the run list used here.

## 5. Known failures and flaky results

- **Known failures in window:** 18 of 26 `suite-smoke-shard` runs failed. The latest run on `main` (20 Nov 2026, run `44664914171`) failed at job `aggregate`. The number of failed test cases is `unverified`.
- **Owner-named failures (master note, section 15):** none names this repository. Master note, section 6, records the 18 of 26 count and the latest red run.
- **Flaky results:** none recorded in the registry or in the run list. Because some runs are red and others green, the cause is not known from the sources read. GitHub re-run history is not exposed by the run list, so reruns are not counted.
- **Open question:** the sources read do not say whether the failures are in the game repositories under test or in this runner. This document does not guess.

## 6. How to run each suite (commands from the repository; not run for this document)

| Suite or check | Command | Source |
|---|---|---|
| Sharded suite smoke (CI) | GitHub Actions, workflow `suite-smoke-shard`, "Run workflow" with inputs: `suite` (game or suite name, for example `mp`, `bingo`, `snakes`, `ttt`), `seed`, `shards` (default 10, maximum 20), `per_shard` (default 20000 cases), `tambola_ref` (branch or commit of corporate-tambola; empty uses the default) | `.github/workflows/suite-shard.yml` |
| One suite, locally | From `suite-smoke/`: `node run-suite.mjs <suite> <seed> <total> [outDir]`. Shard mode: set `RANGE=<first>-<last>`. Resumes from `<outDir>/<suite>.ckpt.json` | `suite-smoke/run-suite.mjs` header comment |
| Local daemon and job scripts | `suite-scripts/suite-daemon.sh`, `suite-scripts/run-job.sh`, `suite-scripts/suitelib.py`. Their run commands are not documented in the README | `suite-scripts/` file headers (`run-job.sh` is started by `suitelib.py`) |

`suite-smoke/package.json` has no `scripts` entry. The README points to `notes/TARGET-9999-SAMPLING-PLAN-2026-11-08.md` as the starting note.

## 7. Gaps and open owner steps

- **Never tested in this window (as far as the sources show):**
  - The cause of the 18 red `suite-smoke-shard` runs is not recorded in the sources read.
  - No registry row gives a test-case count for any `suite-smoke-shard` run (`unverified`).
  - No live check, security, performance or audit record names this repository.
  - No CI run is recorded after 20 Nov 2026 in the run list used here.
  - Master note, section 20, says no security (static analysis or penetration test) or performance record exists for any product.
- **Owner test steps still open (master note, section 19):** none names this repository.
- **Master note:** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md
