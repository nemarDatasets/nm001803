# DeGennaro_YoungAdults (Scarpelli et al., 2023)

This BIDS dataset is a conversion of the DeGennaro_YoungAdults sleep EEG dataset from the DREAM (Dream EEG and Mentation) collection. It contains 62 participants, each with one BrainVision recording of about 5 minutes (5.17 hours in total).

## Source

- Record: "DeGennaro_YoungAdults", Serena Scarpelli and Luigi De Gennaro, Figshare, version 1.
- DOI: https://doi.org/10.6084/m9.figshare.14899506.v1
- License: CC-BY-4.0, as stated in the `README.txt` inside the source archive.
- Related publication: Marzano et al. (2011), Journal of Neuroscience, 31(18), 6674-6683, https://doi.org/10.1523/JNEUROSCI.0412-11.2011

## Included and excluded recordings

The source archive `Dream_YoungAdults.zip` lists 65 EDF recordings from 65 participants. This dataset contains 62 of them. The other three are damaged in the source archive and are not included:

- `DG41.edf` and `DM02.edf` cannot be extracted, because their ZIP file headers are corrupt.
- `DG05.edf` fails its CRC-32 check. Its signal turns into noise, with jumps about 300 times larger than normal, from about 185 s to its end at 315 s. An earlier revision of this dataset included this recording; it has been removed.

Participant labels run from `sub-01` to `sub-63`. `sub-22` is not used, and the other labels were kept unchanged when the damaged recording was removed. The source archive has 35 male and 30 female participants; this dataset has 35 male and 27 female participants, because the three excluded recordings are all from female participants.

## Protocol

Participants were university students who slept in the laboratory for two consecutive nights, one for adaptation and one for baseline. Each recording (`task-sleep`) covers the end of the second night: the last 5 minutes of REM or stage 2 sleep before a provoked morning awakening. The source has no event markers, so there are no `*_events.tsv` files.

## Recording setup

- Device: VEGA 24 polygraph (Esaote Biomedica).
- Channels: 21 per recording (19 EEG channels of the 10-20 system, 1 horizontal EOG, 1 submental EMG).
- EEG reference: averaged mastoids.
- Sampling rate: 128 Hz.
- Analog filters: EEG high-pass time constant 0.3 s and low-pass 30 Hz; EOG time constant 1 s; EMG time constant 0.03 s. The `low_cutoff` values in the `*_channels.tsv` files are calculated from these time constants as 1/(2 x pi x time constant). The source gives no low-pass value for EOG and EMG, so it is `n/a`.

The source authors converted the recordings from text to EDF. This conversion changed the format from EDF to BrainVision and applied no filtering, re-referencing or resampling.

## Ethics

The source record states: "The protocol of the present study was approved by the local Institutional Ethics Committee and was conducted in accordance with the Declaration of Helsinki. All subjects had previously given their written informed consent for the collection and treatment of data."

## Files

- `participants.tsv` and `participants.json`: one row per participant. Only `sex` has values; `age`, `hand`, `weight` and `height` are `n/a`.
- `sub-XX/sub-XX_scans.tsv`: scan list, with `acq_time` set to `n/a`.
- `sub-XX/eeg/`: the BrainVision recording (`.vhdr`, `.vmrk`, `.eeg`), its `_eeg.json` sidecar and its `_channels.tsv` table.
- `derivatives/neuralreport/`: automated signal-quality report made from this dataset. It is not part of the source recordings.

Ages, sleep stages and dream-recall outcomes are not included here. They are in `Records.csv` in the source archive. This dataset does not provide a table linking participant labels to source file names.
