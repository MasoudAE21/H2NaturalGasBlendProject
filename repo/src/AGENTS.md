# Energy-H2GasPipe

**Project title** — Machine Learning-Based Detection of Abnormal Pressure and Flow Patterns in Hydrogen-Blended Gas Pipelines

These instructions apply throughout this repository. This is a course project using H2-SimNet. Keep the workflow small enough for a personal computer and clear enough for another student to reproduce and explain.

## Research question and priorities

Can a detector trained on normal operation and individual faults identify unseen combinations, including a new fault while another is active? Can pressure–flow features improve detection speed and reduce false alarms at comparable recall?

1. Identify each active fault independently. Measure whether the second fault is detected, how quickly, and whether the first is still recognized.
2. Compare measured signals and temporal features against the same inputs augmented with hydraulic features.
3. Test smoothing, decision frequency and alarm rules. Measure the trade-off between missed events, delay and false alarms.
4. Keep a lightweight forecasting detector as a baseline and fallback.

On the first implementation pass, inspect the repository, existing instructions, data and tests. Preserve useful code and conventions. Build a working CPU pipeline from data audit to event metrics before expanding the experiment grid. Report actual commands, test outcomes, output paths and unresolved issues. If data are unavailable, implement and test with small clearly marked synthetic fixtures, document how to supply the real files and leave empirical claims open.

## Every run owns a new directory

This is a hard requirement. A previous report may be open in Excel or another viewer. Two identical commands may run at the same time.

- Accept a configurable target directory through the CLI and config, defaulting to `runs/`. Before writing any output, create a **new child directory** for each audit, training, evaluation, comparison, smoke test or rerun. Print its absolute path at startup and completion.
- Use a short Windows-safe name such as `20261227T101530123456Z_m2-ma5_4fa21e87` built from UTC time with microseconds, a sanitized experiment slug and a random UUID suffix. Use an atomic directory creation with `exist_ok=False`. On collision, generate a fresh suffix and retry. A timestamp or config hash alone is insufficient.
- Put all generated results, logs, plots, models, tables, job-specific caches and temporary exports inside that directory. For a sweep, give every configuration, fold and seed its own unique subdirectory under a fresh sweep directory. Write the aggregate report inside that sweep directory.
- Never overwrite, delete, rename, clean or append to previous runs. Avoid shared writable files such as `latest.csv`, global logs or a fixed workbook. Read older artifacts only when explicitly used as inputs. Resuming, comparing or regenerating a report creates a new run with references to its sources.
- Close files and figures promptly. Track running, completed and failed status. Preserve failed runs and record the reason. Keep raw inputs read-only and exclude generated outputs and large datasets from Git.

## Data contract and split discipline

Use [H2-SimNet V2](https://zenodo.org/records/17871393). Read the dataset README, network schematic, label definitions and actual file headers before assigning columns or connecting sensors. Prefer Parquet when available. CSV and Parquet may store the same simulation.

- Expect 12 pressure channels `PS1`–`PS12` in MPa and four mass flow channels `MFS1`–`MFS4` in kg/s, typically sampled at 1 s. Verify time, units, pressure reference, flow signs, missing values, sampling gaps and channel names. Map aliases explicitly. Record any discrepancies.
- Use six independent binary targets in a stable order, `leak_G3`, `leak_G4`, `leak_G5`, `leak_G6`, `CompressorFault`, `CompressorDelay`. Normal means all six are zero. Cross-check aggregate labels against the row-wise union. Never feed labels, filenames, scenario IDs, injection schedules or absolute simulation time into a model.
- Inventory physical runs, withdrawal configurations, fault sets, label transitions, strengths, noise realizations and prior filtering. Derive event times from verified label transitions. Resolve conflicts with metadata explicitly. Do not invent missing per-fault labels.
- Split entire independent simulations **before** windowing. Group duplicate formats, copies, clean/noisy variants and derived windows of the same underlying run. Check for identical prefixes across simulations and avoid counting repeated normal exposure as independent evidence.
- Reserve **every** multi-fault run, including its initial normal and single-fault portions, for final evaluation. Fit and tune using separate normal and single-fault development runs only. Reserve independent normal and single-fault tests where available. If runs are scarce, use grouped folds by withdrawal configuration where feasible, documenting missing classes and any added difficulty from an unseen configuration. Never substitute random row splits.
- Fit imputers, scalers, hydraulic parameters, feature selectors and model weights within training folds. Choose hyperparameters and alarm rules on validation runs. Freeze decisions before opening final test results. Keep full chronological streams and natural prevalence in validation and testing.
- Use causal transformations. At decision time `t`, use observations through `t` only. Reset filters, windows and alarm state at run boundaries and documented gaps. Use partial history with explicit validity rules at startup. A compressor event can begin at 25 s. Never silently discard early events.

The simulated blend is fixed at 10% hydrogen and 90% methane. The authors emulate leak scenarios with local restrictions. Limit conclusions to the simulated patterns and available conditions. Avoid claims of measured gas loss, validated field performance or generalization across blend ratios.

## Feature design

Always retain the 16 measured channels as the foundation of the classifier. Keep each transformation selectable. Store a feature manifest with names, sensor IDs, units, orientation, formula, filtering and fitted parameters.

### Measurements and timing

- Compare **no smoothing**, **5-sample** and **10-sample** trailing arithmetic means. Represent no smoothing as `ma_samples: 1` with an exact identity path. Start from the same unfiltered measurements and noise realization for each comparison. If only smoothed files are available, document that limitation and skip unsupported claims about raw data.
- Apply the selected filter to sensor channels before computing nonlinear features. Never smooth labels. Use trailing windows only, with the current observation included. A separate raw-plus-filtered model may be tested after the controlled comparison.
- Start with 5, 15 and 60 s trailing changes, slopes and variability. Allow 30 and 100 s windows. Distinguish feature history, smoothing length, training subsampling and inference stride. Score every second by default. Test 5 s and a 50 s reference cadence separately, measuring alarm time at the **end** of the available history.
- Compare smoothing settings with matching folds, feature definitions, seeds, noise, model budget and alarm policy. Retrain for each setting. Show both a fixed decision rule and validation-calibrated operating points at comparable recall. Less smoothing may improve responsiveness and increase noise. At 1 Hz the mean age of samples in a full trailing mean is 4.5 s for 10 samples, 2 s for 5 and 0 s for no filter. Actual alarm delay also depends on the signal, classifier and threshold. Measure it directly.

### Hydraulic features and nonlinear interactions

Use absolute pressures in consistent units for pressure squares. Verify the pressure reference before converting. If it is unknown, flag the ambiguity and withhold physical interpretation. Use measured signed mass flow `q` in kg/s. Keep the sensor orientation fixed through reversals.

For a documented passive pipe segment with compatible pressure taps and through-flow, use the quasi-steady approximation

```text
D = p_u² - p_d² = (p_u - p_d)(p_u + p_d)
S = q |q|
D ≈ K S
```

Here `D` is the difference of squares, distinct from `(p_u - p_d)²`. Estimate an effective nonnegative `K` from healthy, sufficiently flowing, approximately steady **training** samples only. A robust median of valid `D/S` values is a simple starting point. Investigate sign inconsistencies and insufficient support before fitting. Save the mapping and fitted values.

| Feature | Use |
| --- | --- |
| `p_u - p_d`, `D`, `q · abs(q)` | Pressure loss and nonlinear flow response |
| `D / q²` | Requested interaction. Its sign follows the pressure ordering, including during flow reversal. |
| `D / (q · abs(q))` | Direction-aware apparent resistance for a verified segment |
| `D - K · q · abs(q)` | Departure from the healthy relation without dividing by instantaneous flow |
| Change in residual and deviation from its healthy median | Sudden changes and sustained departures |

Use the schematic to define a small, reviewable sensor mapping first. If the mapping cannot be verified, skip the affected physical fits, document the gap and continue with the measured channels and exploratory interactions. Flag branches, inactive lines, valves, compressors and transient gas storage. Flow imbalance during pressurization can reflect linepack. Apply a mass balance only when the relevant boundaries, withdrawals and inventory change are accounted for. Do not force a steady pipe equation across a compressor or unrelated branches.

**Run the exhaustive interaction experiment.** Generate each numeric pressure pair once with `i < j`. Compute `D_ij = p_i² - p_j²` for 66 pairs and cross each with all four flows. This produces exactly **264** candidate `D_ij / q_k²` columns per timestamp. Use stable names such as `dp2_PS03_PS07_over_MFS02_sq`. Reversing the pair only negates the feature. Retain the original sensor values. Treat arbitrary triples as statistical interactions. Only verified triples support an interpretation as pipe resistance.

- Define a configurable positive low-flow threshold per meter from its resolution or healthy training noise. Record the basis and units. For `abs(q) <= threshold`, mask the ratio before division and add one low-flow flag per meter. Use native missing-value handling or training-fitted imputation. Never create infinities or divide by an arbitrary tiny constant. Log masking and any training-fitted clipping rates.
- Compute squares, differences and safe divisions in float64. Downcast model inputs to float32 where accuracy permits. Generate the 66 numerators once and process flows in blocks. Avoid generating lagged and rolling copies of all 264 candidates by default.
- Compare three additions to the same M1 inputs under a matched budget — mapped features only, mapped features plus all 264 candidates, and mapped features plus a compact subset. Deduplicate identical expressions. Rank candidates inside training folds only, for example by grouped permutation importance on inner holdouts. Try top 16, 32 or 64 if resources allow. Keep base measurements. Report selection stability, memory use, time and improvement over the smaller set. Prefer the smaller set if performance is comparable.

## Experiment plan

| ID | Model | Question |
| --- | --- | --- |
| M0 | Multi-output autoregressive Ridge trained on healthy data | How well do standardized one-step forecast errors detect a new anomaly? |
| M1 | Six independent gradient-boosted binary classifiers on measurements and temporal features | Can individual fault signatures transfer to combinations? |
| M2 | M1 plus hydraulic features and the interaction comparisons above | Which nonlinear features improve detection, and at what cost? |
| M3 | Reuse frozen scores from the selected classifier with alternative alarm rules | Can alarm timing and reliability improve without retraining? |

Start with scikit-learn histogram gradient boosting, shallow trees and bounded iterations. Use independent scores so multiple outputs can fire together. Disable random row-based internal validation or supply a proper grouped alternative. M0 gives a general alarm unless separately extended for localization. For M0, forecast from past data and compare with the observation only when it arrives. Normalize errors with healthy training statistics.

Proceed in stages. Smoke-test M0 and M1, compare all three smoothing choices, then evaluate M2 on promising settings. Retest the selected feature set under all three smoothing choices. For M3, compare direct thresholding, persistence such as 3 of 5 decisions, hysteresis and optionally CUSUM. Tune each output independently and evaluate the combined burden. Never use a global cooldown that hides a second fault. Avoid a full Cartesian grid. Consider a small TCN only after the CPU baselines work and measurements justify the cost.

## Evaluation contract

- Replay complete held-out runs in time order. Save actual injection times, predicted label transitions, matches, misses and delays. A correct detection requires a fresh alarm for the corresponding label at or after onset while the fault is active. A flag already high before onset earns no credit. Match each alarm once. Score simultaneous onsets separately.
- Report scenario detection and first-alarm delay from the earliest injection using the union of outputs. Separately report per-label event recall, precision, F1, second-fault recall and delay, and how often both faults are correctly active. For simultaneous pairs, report both-label success and time to identify both.
- Example check from the paper's Table 2 — G3 begins at 4,000 s and G6 at 7,000 s. A continuing G3 alarm does not detect G6. Compare against a held-out G3-only run when available and count spurious G6 alerts there. Never encode those timestamps as model logic.
- Report mean, median and 90th-percentile delay for detected events alongside counts of all misses. Report fractions detected within 60 and 120 s using **all** eligible events as denominator. Never assign a missed event zero delay.
- For normal periods, count contiguous false-positive decisions of the union as one episode. Divide episode count by valid normal hours. Publish raw counts, hours, pooled and per-run rates, plus fraction of normal time in alarm. Separately count incorrect extra labels while a real fault is active. Preserve the same episode definition across experiments.
- Break results down by configuration, noise, startup versus steady operation, fault type and sequential versus simultaneous pairs. Show individual cases when counts are small. Estimate uncertainty by independent run when supported. Do not treat overlapping windows as independent trials.
- Select an operating point on validation data. Seek at least 98% scenario detection, mean first-alarm delay at most 120 s and at most 1 false episode per normal hour. Stretch goals are 60 s and 0.5/h. These are exploratory targets. Publish trade-off curves and missed events even when targets are unmet.

The [original study, Table 18 and Section 4.5.3](https://www.mdpi.com/2227-9717/14/16/2636) reports 98.15% scenario detection, 275.4–340.5 s mean first-event delay and 2.94–3.04 false episodes per normal hour under moderate noise. Its 100 s windows, 50-sample stride, 10-sample smoothing and weak supervision provide context. The proposed classifiers use labeled single faults. Compare methods directly on matched splits, noise, timing and scoring rules. Label published numbers as external references. Training runtime and simulated detection delay are separate quantities.

## Engineering and reproducibility

- Write optimized, readable Python. Use clear names with units, type hints for public functions, short functions and comments explaining physical or statistical choices. Separate loading, validation, splits, features, training, alarms, metrics and reporting. Keep notebooks optional. Avoid duplicating code for different experiments.
- Provide one documented command-line entry point and validated configuration files. Include a small smoke configuration and a course-project configuration. Support overrides for data and target directories, splits, sensors, features, filters, windows, stride, models, thresholds, seeds and CPU limits. Use explicit CLI overrides over config over defaults. Reject unknown keys. Rerunning a different configuration must require no source edits.
- Design for a CPU laptop with roughly 8 GB of available RAM. Process one run or bounded batch at a time, vectorize numerical work, avoid row loops for feature construction, cap nested parallelism and avoid materializing overlapping 3D windows. Profile before optimizing. Record elapsed computation time, peak memory where available and feature counts.
- Save the resolved configuration, seed, package versions, Git revision and dirty state if available, input manifest, split assignments, feature definitions, fitted preprocessing, models, thresholds, event tables, metrics and relevant plots per experiment. Include a short Markdown summary with the exact rerun command, differences from the baseline and limitations. Use machine-readable CSV, JSON or Parquet alongside summaries.
- Keep a README with setup, data layout and tested commands for audit, smoke run, full training, frozen evaluation and comparison. Include a reproducible dependency specification. Avoid requiring a GPU, paid service or MATLAB to use the published time series.

## Tests before declaring success

1. Verify group separation, absence of multi-fault runs from fitting and tuning, label exclusion, filter reset and causality. Changing future inputs must leave earlier predictions unchanged.
2. Check identity filtering, trailing means of 5 and 10 samples, early startup and gaps. Verify exactly 66 pressure pairs and 264 unique ratio names with 12 pressures and four flows.
3. Test zero, near-zero, positive and negative flow, pressure reversal, missing values and correct residual signs. For `p_u=5`, `p_d=3`, `q=2`, expect `D=16`, `D/q²=4` and residual zero for `K=4`. Reversing both taps and flow gives `D/q²=-4`, `D/(q·abs(q))=4` and residual zero.
4. Test false-alarm grouping, a pre-existing false alert, missed faults, near-simultaneous and simultaneous events, and G3 followed by G6. Check that persistent G3 alone never receives G6 credit.
5. Run the same smoke configuration twice with an earlier output open. Test concurrent directory allocation and a forced name collision. Confirm paths differ and prior file contents remain unchanged. Reload a saved model and reproduce predictions within numerical tolerance.

## Reference material

- [Dataset description and sensor layout](https://pmc.ncbi.nlm.nih.gov/articles/PMC12907863/)
- [Authors' H2-SimNet repository](https://github.com/andysinx/H2-SimNet)
- [Bidirectional gas flow and the Weymouth relation, Section 2.2](https://www.mdpi.com/2071-1050/15/8/6602)
