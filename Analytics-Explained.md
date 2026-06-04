# Analytics Explained

  How each metric is computed — and the thresholds behind automated insights. All analytics are **deterministic and rule-based** (no
  AI in the MVP).

  ## Overview
  - **DAU / WAU / MAU** — distinct players in `PlayerDay` over the last 1 / 7 / 30 days.
  - **Total players / events** — row counts scoped to the project.
  - **Avg session** — `AVG(durationSeconds)` over completed sessions in range.
  - **D1 / D7 / D30** — overall (cohort-weighted) retention; see below.
  - **Stickiness** — DAU ÷ MAU.

  ## Retention (cohorts)
  A player belongs to the cohort of their **first-seen day**. For each cohort, `retention[d]` = fraction active on day `cohort_day +
  d`, computed from `PlayerDay` day-diffs. Default offsets: **D1, D3, D7, D14, D30**. The Overview’s D1/D7/D30 are the
  cohort-weighted averages. Rendered as a heatmap.

  ## Funnels
  You define an **ordered** list of event names. A player passes step *k* only if they triggered each prior step at a time ≤ the next
  step’s first occurrence (monotonic progression). For each step: count, conversion-from-start, conversion-from-previous, and
  drop-off-from-previous.

  ## Progression
  Per numeric `level`:
  - **reached** = distinct players with `level_started` at that level (falls back to the previous level’s completions).
  - **completed** = distinct players with `level_completed` at that level.
  - **completionRate** = completed ÷ reached, **dropOff** = 1 − completionRate.
  - **problematic** = drop-off is an upper outlier (≥ `max(0.3, mean + 1·stddev)` across levels). Flagged levels are highlighted in
  red.

  ## Economy (flagship)
  Per `currency`:
  - **earned / spent / net** — summed from `currency_earned` / `currency_spent` amounts.
  - **sources / sinks** — grouped by `properties.source` / `properties.sink`.
  - **balances** — per player `Σ earned − Σ spent`, then `AVG` and `PERCENTILE_CONT` for **median / p90 / p99** (computed in
  Postgres).
  - **inflationDetected** — total earned in the second half of the window exceeds the first half by **> 25%**.

  ## Idle content
  Per `generator` / `upgrade`:
  - **players**, **purchases**, **adoptionRate** = players ÷ active players.
  - **dead** = adoptionRate **< 1%**.

  ## Insights (nightly balance analyzer)
  A scheduled job (`ANALYZER_HOUR_UTC`, default 03:00 UTC) recomputes rollups and runs rules, upserting `Insight` rows by a stable
  `fingerprint` (re-runs refresh, never duplicate):

  | Insight | Rule | Severity |
  | ------- | ---- | -------- |
  | `DEAD_UPGRADE` / `DEAD_GENERATOR` | adoption < 1% | WARNING |
  | `LEVEL_DROPOFF` | drop-off outlier (≥ mean+std, floor 0.4); ≥ 0.6 → CRITICAL | WARNING/CRITICAL |
  | `UNSPENT_CURRENCY` | spent ÷ earned < 5% (currency hoarded) | WARNING |
  | `ECONOMY_INFLATION` | second-half accumulation > +25% (> +50% → CRITICAL) | WARNING/CRITICAL |

  Insights have a status (`OPEN` / `ACKNOWLEDGED` / `RESOLVED`) you can change via the API. Example outputs:

  > *“Level 8 causes 57% player drop-off.”*
  > *“Upgrade `drill_mk5_legendary` is purchased by only 0.4% of players.”*
  > *“gold accumulation increased 43% over the period.”*