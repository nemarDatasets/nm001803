# DeGennaro_YoungAdults (Scarpelli et al., 2023)

This BIDS dataset is a conversion of the DeGennaro_YoungAdults EEG sleep dataset published at https://doi.org/10.6084/m9.figshare.14899506.v1 (version 1.0.0). It contains 62 participants, each with one BrainVision EEG recording (62 recordings in total, 5.1665 hours of data).

## Recording setup

- Participants: 62 (`sub-01` to `sub-63` (excluding `sub-22`), excluding `sub-22`), one recording each.
- Recordings: 62 BrainVision EEG recordings (`.vhdr` header, `.vmrk` marker, `.eeg` binary data), 5.1665 hours in total. Note: the upstream Figshare record (`10.6084/m9.figshare.14899506.v1`) contains 65 recordings; 63 were converted and included in this deposit (the upstream MD5-verified Figshare ZIP archive `Dream_YoungAdults.zip`, 36,782,182 bytes, `md5=f4fba4f3b78ce13d54ad424ed2c09aef`, fails `zipfile.testzip()` integrity checks on 3 of the 65 EDF entries: `DG41.edf` and `DM02.edf` had corrupt local-header magic numbers and could not be extracted, and `DG05.edf` (`sub-22`) failed CRC-32 integrity check and showed severe noise jumps (~300x normal) from ~185 s to 315 s; all 3 corrupted upstream recordings were excluded, leaving 62 clean recordings in this deposit).
- Channels: 21 per recording (19 EEG channels, 1 EOG channel, and 1 EMG channel).
- Sampling rate: 128 Hz.
- Equipment: Esaote Biomedica (VEGA 24), recorded with a VEGA 24 polygraph.

## Protocol

The source study is the DREAM (Dream EEG and Mentation) dataset, described at https://doi.org/10.6084/m9.figshare.14899506.v1. Each recording covers the last 5 minutes of REM or Stage 2 sleep before a provoked morning awakening. The release contains these continuous pre-awakening segments. It contains no `*_events.tsv` tables because no trial event tables were released with the segments.

## Ethics

The protocol of the present study was approved by the local Institutional Ethics Committee and was conducted in accordance with the Declaration of Helsinki; all subjects gave prior written informed consent for the collection and treatment of data (`https://doi.org/10.6084/m9.figshare.14899506.v1`).

## Directory layout

- `dataset_description.json`: BIDS dataset metadata (version 1.0.15, CC-BY-4.0, source record pinned to 1.0.0).
- `participants.tsv` and `participants.json`: one row per participant (`sub-01` to `sub-63` (excluding `sub-22`)).
- `LICENSE`: CC-BY-4.0 license text.
- `CHANGES`: version history.
- `sub-01` to `sub-63` (excluding `sub-22`): one folder per participant, each containing:
  - `sub-XX_scans.tsv`: scan list for the participant, with `acq_time` set to `n/a`.
  - `eeg/`: `sub-XX_task-task_eeg.vhdr`, `.vmrk`, `.eeg` (BrainVision recording), `sub-XX_task-task_eeg.json` (sidecar), and `sub-XX_task-task_channels.tsv` (channel table).
- `derivatives/neuralreport/`: automated signal-quality report generated from this dataset, with `README.md`, `dataset_description.json`, `report.html`, and `summary.json`. It is not part of the raw recordings.
## Labels and Outcome Variables

Sleep-stage labels (REM vs. Stage 2) and dream-recall outcomes are not included in this BIDS deposit (`participants.tsv` contains `participant_id`, `age`, `sex`, `hand`, `weight`, and `height`); they remain available in `Records.csv` in the upstream Figshare archive.

Note: No `sub-*` to upstream filename crosswalk is retained for de-identification, so individual BIDS subjects cannot be matched back to upstream archive filenames.
