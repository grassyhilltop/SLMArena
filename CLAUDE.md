# Notes for agents working on this site

## Charts (owner's standing rule)

* Every chart has a clear title at the top that says what it shows, so a screenshot explains itself, and a legend
  that names every series, band and threshold. The title must look like a title; any subtitle or TL;DR line under it
  is visibly smaller and lower in emphasis.
* Labels must not overlap each other, the data points, or the busy area where the trend meets a threshold. Move
  secondary text (crossing dates, "Today", ranges) to quieter parts of the chart, or leave it to the tooltip.
* The landing view must show the top 3, the key numbers and the whole forecast chart above the fold on a laptop
  screen (about 1440 x 860). Check with a screenshot before publishing.
* Every data point on a chart shows what it is on hover (models, reference models, crossing points, the state of the
  art). Number figures (Fig. 1, Fig. 2, ...) in titles and captions. Say "capability score (ECI)" before using "ECI" alone.

## How the site is built

* `scripts/update_data.py` (daily, GitHub Action) fetches Epoch's ECI data and writes `data/leaderboard.json`;
  `scripts/build_page.py` embeds it into `index.html` from `src/template.html`. Edit the template, never `index.html`.
* The page refits the trend in the browser for each filter (region, model class, window). That code mirrors the
  statistics in `update_data.py` (best-at-release records, OLS, 90% prediction interval, crossing by quadratic);
  keep the two in step.
* This is the only maintained repository. `grassyhilltop/tiny-LMArena` only redirects here; do not mirror changes to it.
* Never send the owner's name, email or GitHub handle to external services (User-Agent stays neutral).
* Estimates for unscored models (`config/claims.csv`, `estimate_unscored()`) are display-only: they must never feed
  official ranks, trend fits, thresholds or alerts, and every claim needs a reference model with a known ECI from the
  same table (or the same harness and settings, as on Ai2's Olmo cards), plus a source link; the independent
  Artificial Analysis index enters only through the calibrated fit in `config/aa_calibration.json` (store the fit and
  the contenders' values, not AA's full table). They are shown off by
  default and always marked as estimates; the leaderboard's "Include estimates" switch shows them at a provisional ≈
  position without renumbering scored models (owner, 29 Nov 2026).
* Nothing tracked may drop out silently (owner, 5 Dec 2026): the tracked list (watchlist plus the daily Hugging Face
  release scan) is matched to Epoch's data by repo, spelling-insensitive name or alias; its curated size is used when
  Epoch has none; new releases from watched labs are announced; any open model still unsized opens an owner issue.
* Track the Olmo family (fully open weights, data and recipe) on the watchlist whether or not Epoch scores it, as the
  marker of where fully open Western recipes sit (owner, 29 Nov 2026).
