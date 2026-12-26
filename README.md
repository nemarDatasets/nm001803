# DeGennaro_YoungAdults (Scarpelli et al., 2023)

This BIDS dataset is a conversion of the DeGennaro_YoungAdults EEG sleep dataset published at https://doi.org/10.6084/m9.figshare.14899506.v1 (version 1.0.0). It contains 63 participants, each with one BrainVision EEG recording (63 recordings in total, 5.2542 hours of data).

## Recording setup

- Participants: 63 (`sub-01` to `sub-63`), one recording each.
- Recordings: 63 BrainVision EEG recordings (`.vhdr` header, `.vmrk` marker, `.eeg` binary data), 5.2542 hours in total. Note: the upstream Figshare record (`10.6084/m9.figshare.14899506.v1`) contains 65 recordings; 63 were converted and included in this deposit (the upstream MD5-verified Figshare ZIP archive `Dream_YoungAdults.zip`, 36,782,182 bytes, `md5=f4fba4f3b78ce13d54ad424ed2c09aef`, fails `zipfile.testzip()` integrity checks starting at 1 `Bad CRC-32` entry followed by 2 cascading `Bad magic number for file header` errors; 63 of the 65 EDF recordings were successfully converted and included in this deposit, while the remaining 2 could not be cleanly extracted because of this upstream archive corruption).
- Channels: 21 per recording (19 EEG channels, 1 EOG channel, and 1 EMG channel).
- Sampling rate: 128 Hz.
- Equipment: Esaote Biomedica (VEGA 24), recorded with a VEGA 24 polygraph.

## Protocol

The source study is the DREAM (Dream EEG and Mentation) dataset, described at https://doi.org/10.6084/m9.figshare.14899506.v1. Each recording covers the last 5 minutes of REM or Stage 2 sleep before a provoked morning awakening. The release contains these continuous pre-awakening segments. It contains no `*_events.tsv` tables because no trial event tables were released with the segments.

## Ethics

The protocol of the present study was approved by the local Institutional Ethics Committee (Sapienza University of Rome) and was conducted in accordance with the Declaration of Helsinki; all subjects gave prior written informed consent for the collection and treatment of data (`https://doi.org/10.6084/m9.figshare.14899506.v1`).

## Directory layout

- `dataset_description.json`: BIDS dataset metadata (version 1.0.11, CC-BY-4.0, source record pinned to 1.0.0).
- `participants.tsv` and `participants.json`: one row per participant (`sub-01` to `sub-63`).
- `LICENSE`: CC-BY-4.0 license text.
- `CHANGES`: version history.
- `sub-01` to `sub-63`: one folder per participant, each containing:
  - `sub-XX_scans.tsv`: scan list for the participant, with `acq_time` set to `n/a`.
  - `eeg/`: `sub-XX_task-task_eeg.vhdr`, `.vmrk`, `.eeg` (BrainVision recording), `sub-XX_task-task_eeg.json` (sidecar), and `sub-XX_task-task_channels.tsv` (channel table).
- `derivatives/neuralreport/`: automated signal-quality report generated from this dataset, with `README.md`, `dataset_description.json`, `report.html`, and `summary.json`. It is not part of the raw recordings.
## Labels and Outcome Variables

Sleep-stage labels (REM vs. Stage 2) and dream-recall outcomes are not included in this BIDS deposit (`participants.tsv` contains `participant_id`, `age`, `sex`, `hand`, `weight`, and `height`); they remain available in `Records.csv` in the upstream Figshare archive.

