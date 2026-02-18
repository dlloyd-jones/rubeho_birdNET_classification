# AudioMoth WAV BirdNET Classification Pipeline (R)

Open-source R workflow for screening large AudioMoth WAV datasets for a focal species using BirdNET, generating:
1) raw per-segment predictions
2) merged detection “events” (clustered by time gap)
3) per-file summary counts
4) produce hourly activity plot 
5) threshold calibration using a small manually reviewed clip set (validation/test split)

This repository was developed as a practical monitoring workflow (presence/absence and activity summaries), with explicit validation to quantify error rates.

## What this does

### Step 1 — Bulk screening
- Recursively scans a directory of AudioMoth WAV files (expected filename format: `YYYYMMDD_HHMMSS.WAV`)
- Runs BirdNET inference for a target species label
- Filters detections using `min_conf_keep`
- Merges adjacent detections into events using `gap_sec`

### Step 2 — Gold-standard prep + calibration 
- Adds “Sound file” column to Raven selection tables (if missing)
- Extracts fixed-length clips around labelled selections (positive + negative) using `tuneR`
- Runs BirdNET on clips and selects a confidence threshold using validation data
- Reports performance on a held-out test set (TP/FP/TN/FN, precision, recall, F1, specificity, balanced accuracy, MCC)


## Requirements

- R (>= 4.2 recommended)
- Python + BirdNET dependencies accessible via `reticulate`
- R packages:
  - `birdnetR`, `reticulate`, `dplyr`, `purrr`, `readr`, `tidyr`, `lubridate`, `ggplot2`, `fs`, `tools`
  - For calibration: `tuneR`, `stringr`

## Setup

1. Install R and RStudio.
2. Create a Python environment with BirdNET-compatible dependencies (or use your existing `birdnetR` environment).
3. In the script, set:
   - `am_root` (AudioMoth WAV root)
   - `out_dir` (output folder)
   - `species_label` (BirdNET label)
   - `min_conf_keep` (screening threshold)
   - `gap_sec` (event merge gap)

## Notes on thresholds

- `min_confidence = 0.0` inside BirdNET inference collects all candidate segments.
- `min_conf_keep` is the operational screening threshold applied afterwards.
- The calibration step estimates performance across thresholds and selects a tuned cutoff based on validation F1 score.


