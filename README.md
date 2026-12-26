# Energy-H2GasPipe

Can a detector trained on normal operation and individual faults recognize a second fault while the first is still active? This project uses H2-SimNet to compare sensor measurements and their recent history with features derived from pressure and mass flow.

**Status** — Planning. The first implementation milestone is a reproducible feature table for each simulation. No extraction or training command is available yet.

## Decision 01 — Use Parquet for time series

Read the supplied Parquet files and save extracted features in Parquet. Keep CSV for inspection and small reports. Never load both formats as additional examples. If a Parquet file is missing or unreadable, flag it for review before using a CSV replacement with independently verified timing.

The deciding factor is time. All 119 local Parquet files declare a floating-point `Timestamp` index. All 111 anomalous scenario CSV headers omit it, while the six normal CSV headers include it. Losing time would make it hard to check gaps, align clean and noisy signals or measure the delay after each fault. Read the index explicitly and verify its values before calculating features.

Parquet also preserves sensor and label types. Across the same 114 retained paths, the Parquet files occupy about 291 MiB and the CSV files about 640 MiB. This comparison measures file size only. Row-level equivalence remains to be checked.

## Local data inventory

Use the extracted [H2-SimNet V2](https://zenodo.org/records/17871393) dataset. Paths below are relative to `H2-SimNet-Dataset/H2-SimNet-Dataset/`. Keep the source files read-only. Exclude the MATLAB simulation exports from ingestion.

| Condition | Signal version | Parquet directory | Files found | Retained |
| --- | --- | --- | ---: | ---: |
| Normal | Clean | `H2-SimNet-clean/normality-scenarios/parquet/` | 3 | 3 |
| Normal | Noisy | `normality-scenarios/parquet/` | 3 | 3 |
| Anomalous | Clean | `H2-SimNet-clean/anomalous-scenarios/parquet/` | 58 | 54 |
| Anomalous | Noisy | `anomalous-scenarios/parquet/` | 55 | 54 |
| **Total** | | | **119** | **114** |

SHA-256 checks identified five redundant copies in this release. Exclude them from the input list and record their original paths in the audit.

- Both top-level `anomalous-scenarios/parquet/leakG4.parquet` files match the noisy `anom_gestup/assestment_transient/leakG4.parquet`. Keep the latter.
- Three `leakG5G6_overlapped_noisy.parquet` files inside the clean tree match the noisy files for the corresponding withdrawal configurations. Keep the noisy-tree copies and the distinct clean originals.

Matching the remaining relative paths gives **57 candidate clean/noisy pairs** across center, down and up. Each configuration has one normal and 18 anomalous pairs. These counts describe the files. Confirm simulation identity, label alignment and shared histories before treating pairs as independent runs. Use the full relative path because names such as `leakG3` recur in different phases.

## Feature extraction roadmap

1. **Audit each recording.** Inventory the configuration, noise version, fault strengths, prior filtering and source path. Check timestamp order, spacing near 1 s, gaps, channel names, units and missing values. Verify that clean and noisy partners agree on time and labels. Detect repeated normal prefixes across runs. Flag conflicts for review.
2. **Separate inputs from targets.** Retain `PS1`–`PS12` in MPa and signed `MFS1`–`MFS4` in kg/s. Keep six binary targets in order — `leak_G3`, `leak_G4`, `leak_G5`, `leak_G6`, `CompressorFault`, `CompressorDelay`. Derive onsets from label transitions. Check `Leak` against the four leak flags and `label_anomaly` against all six. All six zero means normal. Keep labels, timestamps, file names, scenario identifiers and injection schedules out of model inputs.
3. **Split whole simulations before windowing.** Keep all copies and clean/noisy variants together. Reserve every multi-fault simulation from its first sample for final evaluation. Use separate normal and single-fault groups for training and validation. Fit preprocessing and select features inside training folds only.
4. **Build the measured and temporal baseline (M1).** Process one recording at a time. Start with the 16 unmodified readings and add trailing changes, slopes and variability over 5, 15 and 60 seconds. Compare identity, 5-sample and 10-sample trailing means on the same source signals. Filter sensors only, before deriving features. Use history through the current sample, preserve early events with explicit partial-window rules and reset at gaps and run boundaries. Default to one decision per second after verifying cadence.
5. **Add pressure–flow features (M2).** Verify pressure reference, tap locations and flow direction against the network model before fitting any pipe relation. For the exploratory comparison, compute the 66 unique pressure differences of squares and combine each with four meters to produce 264 ratios `(p_i² - p_j²) / q_k²`. Use float64, mask low flow before division and add one flag per meter. Set thresholds from meter resolution or healthy training data. Only verified pipe segments qualify for physical interpretation.
6. **Verify and save.** Check that changing future samples leaves earlier features unchanged. Test startup, gaps, low and reversed flow, feature counts, label exclusion and split isolation. Write feature tables, separate targets, input and split manifests, configuration and a feature dictionary with units and formulas under a fresh `runs/<unique-run-id>/` for every execution. Preserve previous runs.

After feature checks pass, compare the healthy-data forecasting baseline (M0) with M1, then measure the added value of M2. Tune alarm rules (M3) on validation runs. Freeze decisions before evaluating first- and second-fault recall, delay and false alarm episodes per normal hour.

## Project references

- [Project instructions and experiment design](repo/src/AGENTS.md)
- [Dataset description and label definitions](H2-SimNet-Dataset/H2-SimNet-Dataset/ReadME.txt) in the local download

Record future major decisions here with the evidence behind them. Add setup instructions and tested commands as each stage becomes available.
