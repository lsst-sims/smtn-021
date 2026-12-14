# Maintaining SMTN-021

Notes for whoever updates this technote (human or AI assistant) as the LSST
Feature Based Scheduler (FBS) configuration changes. This file is not part of
the built technote (documenteer excludes every `.md`/`.rst` file except
`index.rst`).

## What the technote documents

SMTN-021 describes the **deployed MainTel LSST survey configuration**:

| Source | What it provides |
|---|---|
| `ts_config_scheduler/Scheduler/feature_scheduler/maintel/fbs_config_lsst_survey.py` | `get_scheduler()`: all survey-level parameters, tier order, queue manager |
| `ts_config_scheduler/Scheduler/feature_scheduler/maintel/fbs_config_lsst_survey_on_generator.py` | Identical except `apply_time_limited_shadow=True` |
| `ts_config_scheduler/Scheduler/v10/` (`_init.yaml`, site files, `fbs_config_lsst_survey*.yaml`) | Scheduler CSC configuration, observatory model, telemetry |
| `ts_config_scheduler/Scheduler/ddf_gen/` | DDF sequence definitions and generator script for the pre-computed DDF array |
| `ts_fbs_utils/python/lsst/ts/fbs/utils/maintel/` (`lsst_surveys.py`, `lsst_footprints.py`, `too_surveys.py`, `roman_surveys.py`, `lsst_ddf_presched.py`) | Survey factory functions and their defaults |
| `rubin_scheduler` (v4.6.0+) | Behavior of the survey classes, basis functions, detailers, queue manager, `CoreScheduler` |
| SMTN-020 (github.com/lsst-sims/smtn-020) | FBS framework and commissioning history; cited for *why* several features exist |

Out of scope: AuxTel configs, AOS/M1M3/20s test configs, field-survey configs,
and SV-era configurations.

The values quoted in the note come from the config file where it sets them,
otherwise from the ts_fbs_utils or rubin_scheduler defaults. **Always read
the code; don't rely on comments or docstrings.** Several comments and
docstrings disagreed with the code during drafting (see "Behaviors that are
easy to get wrong" below).

## Structure of `index.rst`

1. Introduction: framework overview, package roles, **versions table**
   (`tab-versions`).
2. Survey footprint: `lsst_footprints.get_footprints`, region table, rolling
   cadence, template footprint.
3. Standard masks and cloud avoidance: `standard_masks`, deployed
   `standard_mask_params`, per-tier `max_alt`/`shadow_minutes`/`extinction_limit`
   table (`tab-tier-masks`).
4. Survey tiers 1–8 (ToO, Roman, DDF, templates, long gaps, pairs, near-sun
   twilight, greedy). Each has a basis-function table listing **every** basis
   function with its weight and description, including masks.
5. Queue manager and CoreScheduler assembly, global parameter table
   (`tab-global`).
6. Loading and running: CSC loading, `for_simulation`, v10 yaml, telemetry
   table, `on_generator` variant.
7. Maintaining the configuration: DDF regeneration and hash, other changes,
   configuration records (EFD), testing.
8. Appendix: survey index (`tab-survey-index`): every survey name and
   `observation_reason`, with counts (51 surveys at the time of writing).

## Checklist when the configuration changes

1. Fetch the branches/tags being documented and record the commits in
   `tab-versions`.
2. Diff against the commits currently in `tab-versions`
   (`git diff <old> <new> -- Scheduler/feature_scheduler/maintel Scheduler/v10 Scheduler/ddf_gen`
   and `git diff <old> <new> -- python/lsst/ts/fbs/utils/maintel`).
3. For each change, update every place it appears. The same value often
   shows up in several places:

| If this changes | Update |
|---|---|
| A survey's `extinction_limit` | the tier's basis-function table, its detailer text, `tab-tier-masks` |
| `max_alt` / `blob_max_alt` / `shadow_minutes` | `tab-mask-params`, `tab-tier-masks`, the tier's basis-function table |
| Basis functions or weights in `lsst_surveys.py` | the tier's basis-function table; `tab-standard-bf` if `standard_bf` changes |
| Band pairs or survey counts | the tier text, `tab-templates` (templates), `tab-survey-index` and its total count |
| Survey names / `observation_reason` strings | `tab-survey-index` |
| ToO sequences | `tab-too` |
| DDF sequences or seasons | `tab-ddf-seq`, `tab-ddf-seasons` |
| DDF hash (`expected_hex_digest`) | DDF section text |
| Global parameters | `tab-global` |
| Queue manager (`generate_qm`) | Section 5 "Queue manager" and section 3 "Cloud avoidance" |
| CSC yaml | Section 6 (observatory model limits, telemetry table) |
| `SURVEY_START_MJD` or science program | Sections 2, 4.3, 5, 7; appendix (science program) |

4. Check the on_generator config still differs only by
   `apply_time_limited_shadow` (`diff` the two files).
5. Verify the DDF hash (see below).
6. Build with warnings as errors (see below) and resolve everything.

## Verifying the DDF hash without running the generator

The hash depends only on the bytes of three files, so it can be recomputed
directly and compared with `expected_hex_digest` in both configs:

```python
import hashlib
fs = ["ts_config_scheduler/Scheduler/ddf_gen/lsst_ddf_gen_block_430.py",
      "ts_config_scheduler/Scheduler/ddf_gen/gen_ddf_presched_observations.py",
      "ts_fbs_utils/python/lsst/ts/fbs/utils/maintel/lsst_ddf_presched.py"]
h = hashlib.md5()
for f in fs:
    h.update(open(f, "rb").read())
print(hashlib.sha256(h.digest()).hexdigest()[:7])
```

Any edit to `lsst_ddf_presched.py`, even a small bug fix, changes the hash.
The configuration does **not** recompute it: it keeps loading the old array
until `expected_hex_digest` is updated. `SURVEY_START_MJD` is not a hash
input. It is set in `lsst_footprints.py` and also hard-coded in
`lsst_ddf_gen_block_*.py`, so the two must be kept equal by hand.

## Behaviors that are easy to get wrong

These were checked against the code while drafting; re-check them if the
underlying code changes.

- **Tier selection:** the first tier with any finite reward wins; within a
  tier, the highest reward wins, and ties go to the survey listed first.
- **ScriptedSurvey hour-angle convention:** a visit passes if
  `HA > HA_max` **or** `HA < HA_min`, so `HA_min=5, HA_max=19` means ±5 h.
  The `ScheduledObservationArray` docstring describes the opposite. The DDF
  pre-scheduler uses `HA_min=21, HA_max=3`, which excludes nothing (known
  bug, fix undecided; TODO in `index.rst`).
- **Queue manager clouds:** the only cloud veto is `check_clouds=True`. It
  uses the smallest `extinction_limit` among the valid queued visits and
  vetoes extinction at or above that limit. The queue manager has no cloud
  mask basis function. Surveys without an `ExtinctionLimitDetailer`
  (greedy) carry the default limit of 100 mag.
- **Queue fill:** the queue holds one survey's observations at a time, and is
  flushed when a new ToO arrives (`flush_for_new_too`).
- **`FieldSurvey` (Roman):** basis functions get equal weights (1/N), so the
  reward is 0 when the field is available.
- **ToO large regions:** ordering comes from `ToOScriptedSurvey`'s
  `sort_potential_result="HA"`. This applies only when more than
  `return_n_limit` (500) visits are available; it sorts by band
  (alphabetical) and then by hour angle west to east, then truncates.
  `ChunkByHADetailer` was deliberately **not** used (decision 2026-10-16).
- **ToO alert matching:** substring match on the alert's type.
- **BBH band picks:** in dark time (Moon below 50%), z→g; if the distance is
  under 2200 Mpc, r→u as well. `BandSubstituteDetailer` swaps z→y (BBH,
  neutrino) and z→i (SSO_twi) when z isn't mounted.
- **Templates:** `MaskPoorSeeing`, `MaskAfterNObsSeeing` and the dark-time
  restriction use only the **first** band of the pair. The year-2 group
  allows 10 deg² "island" blobs within ±1.25 h of the meridian.
- **`StrictBandBasisFunction`:** returns 1 in the current band, or if the
  Moon rose/set, twilight started/ended, more than 10 minutes have passed,
  or the last visit was a DDF; otherwise 0, and also 0 if the band isn't
  mounted.
- **`CloseToTwilightBasisFunction` (near-sun):** Sun above −14.8° **or**
  within 25 minutes of morning −12° twilight, with at least 15 minutes
  remaining.
- **Near-sun band:** `RandomBandDetailer` picks one band from riz for each
  night, so all three near-sun surveys use the same band.
- **Night patterns:** near-sun twilight runs on `night % 4 == 0`, long gaps
  on `night % 4 == 1`.
- **Pairs u/g:** the pairs surveys do **not** restrict u/g to dark time
  (templates and greedy do).
- **CSC startup:** a COLD start rebuilds the scheduler from the config and
  replays the observation database. The CSC loads the config with module
  name `"config"` and reads `nside` and `scheduler`.

## Open items at the time of writing

- DDF `HA_min=21, HA_max=3` bug: fix undecided (TODO comment in the DDF
  section).
- Rotator limits: ±60° in the `_init.yaml` observatory model vs
  `CAMERA_ROT_LIMITS` ±80° in the config, being confirmed (TODO comment in
  section 6).
- Optional additions: a footprint figure (placeholder comment in section 2)
  and a tier overview figure.

Search for `.. TODO` in `index.rst` to find these.

## Conventions

- RST, documenteer technote format; one sentence per line is not required.
- Cross-reference tables with `:numref:` and sections with `:ref:`. Keep the
  label names above stable.
- Basis-function tables use the columns *Basis function | Weight |
  Description*; weights for a pair of bands are per band.
- Write descriptions of behavior in plain language, and give the parameter
  name in literal markup.
- Bibliography: documenteer loads the lsst-texmf bib files automatically
  (`lsst.bib`, etc.), so cite SMTN/PSTN/SITCOMTN keys directly and **do not**
  copy those entries into `local.bib`; duplicates fail the build. Put only
  non-Rubin references in `local.bib` (currently Naghib2019, Andreoni2022,
  SurveyStrategy, rubin_scheduler).

## Building

Requires Python ≥ 3.11.

```bash
make init        # once
make html        # or: sphinx-build -n -W -b html . _build/html
```

CI (`.github/workflows/ci.yaml`) publishes `main` to https://smtn-021.lsst.io
and other branches to https://smtn-021.lsst.io/v.
