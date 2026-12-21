[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001145-blue)](https://doi.org/10.82901/nemar.nm001145)

# COVISLEEP: A sleep dataset to investigate the impact of long-COVID on chronic insomnia.

## What this dataset is

BIDS (raw) EEG dataset of overnight polysomnography (PSG) recordings from 93 adults with chronic insomnia: 31 participants (upstream IDs starting with `S`) who declared insomnia after long-COVID symptoms, and 62 participants (upstream IDs starting with `T`) with chronic insomnia and no COVID-19 infection. Each participant contributes one one-night recording acquired with Nox A1 sensors (Nox Medical). The 93 recordings total 790.1 h. Sleep staging was performed by trained sleep physicians following the AASM guidelines.

Source record: Lerogeron H. et al., "COVISLEEP: A sleep dataset to investigate the impact of long-COVID on chronic insomnia.", Zenodo, https://doi.org/10.5281/zenodo.10527276 (CC-BY-4.0).

## Dataset counts

- Participants: 93 (`sub-S*`: 31; `sub-T*`: 62); 0 sessions (no `ses-` level).
- EEG recordings: 93 (`task-sleep`, one EDF file per participant).
- Channels per recording (from each `*_channels.tsv` vs `*_eeg.json`): total channels per `*_channels.tsv` are 57 channels in 24 recordings, 59 in 26, 58 in 7, 60 in 10, 61 in 7, 62 in 4, 30 in 6, 31 in 3, and one recording each with 33, 34, 35, 65, 66 and 67 channels (range 30 to 67); `*_eeg.json` typed channel sums (`EEG`+`EOG`+`ECG`+`EMG`) span 30, 42, 43, 44, 45, 46, 47, and 48 channels (the remaining channels are `RESP`/`MISC` sensors listed in `*_channels.tsv`).
- Sampling frequency (from each `*_eeg.json` `SamplingFrequency`): 200.0 Hz in 62 recordings, 250.0 Hz in 27 recordings, 199.7 Hz in 3 recordings and 199.9 Hz in 1 recording. The `sampling_frequency` column of `*_channels.tsv` takes several other values for some channels (for example 1, 3, 5, 20, 25, 74.9, 75, 100 Hz) and is not a single rate per recording.
- Event rows (`*_events.tsv`): 34,283 across all recordings, 30 s per row.

## Citation and contact

Hugo Lerogeron, Anis Aloulou, Flynn Crosbie, Miriam Benballa, Mathieu Berger, Paul Bouchequet, Romain Picot-Clemente, Laurent Heutte, Mounir Chennaoui, Alexandre Rouen, Damien Leger. "COVISLEEP: A sleep dataset to investigate the impact of long-COVID on chronic insomnia.". https://zenodo.org/records/10527276. The Zenodo record is the upstream data release. This deposit is a BIDS conversion of that release.

Medical acquisition protocol and ethics: Rouen A. et al., "Polysomnographic parameters in long-COVID chronic insomnia patients", Dialogues in Clinical Neuroscience 25(1):43-49 (2023), https://doi.org/10.1080/19585969.2023.2222714 (PMC10316734). The COVISLEEP cohort is also described in Lerogeron H. (2023), CIFRE PhD thesis, Chapter 5.4 "Jeu de données COVISLEEP", https://theses.hal.science/tel-04473674v1.

## Source

Upstream release: Zenodo record 10527276 (version "First Upload" on the record page), CC-BY-4.0. The Zenodo record itself contains no ethics statement; the ethics wording in the Ethics section is taken from the associated publication listed above.

## What was converted

- One subject per upstream Subject_ID, with dots replaced by `x` (for example `T1.10` becomes `sub-T1x10`). The original Subject_ID is kept in the `upstream_id` column of `participants.tsv`.
- EEG channels are kept as recorded upstream, typed in `*_channels.tsv`. The `*_channels.tsv` files list the channels present in each recording (for example EEG, EOG, ECG, EMG, RESP and MISC types).
- The hypnogram CSVs (`cleaned_csv/*_Hypnogramme.csv` upstream) became `*_events.tsv`. Clock times were converted to seconds from the recording start, using the EDF start time. Upstream rows that lie outside the recorded interval were not converted.
- The upstream `metadata_EN.csv` became `participants.tsv` and `participants.json`, without the test date.
- All 93 EDF headers were screened locally (`0` findings); channel, sampling-frequency and duration values above match the BIDS sidecars.

## What was left out

- `COVISLEEP_preprocessed.zip` (NumPy arrays derived from the same recordings).
- The upstream hypnogram CSV files themselves (their content is in `*_events.tsv`).
- The test date from `metadata_EN.csv`.

## Ethics

The study was approved by the ethics committee (CPP Ile de France 2) under reference 2018-05-06-RIPH 2°, and patient data were protected and anonymized according to the recommendations of the CNIL (Commission Nationale Informatique et Liberté), as documented for the Hôtel-Dieu / VIFASOM COVISLEEP cohort in Rouen et al. (2023, Dialogues in Clinical Neuroscience, doi:10.1080/19585969.2023.2222714; PMC10316734), cited in Lerogeron (2023, tel-04473674).

## Licence

CC-BY-4.0. The `LICENSE` file is the NEMAR publication text for CC-BY-4.0, matching the `License` field in `dataset_description.json`.

## Events

The `*_events.tsv` files hold one row per 30 s scoring epoch with `onset`, `duration`, `trial_type` (sleep stage) and `epoch_id`. Label counts across all recordings: N2 12,853; Wake 10,153 (including 420 rows in `sub-T1x7` normalized from upstream `?veil` / French *Éveil*); N3 6,009; REM 3,998; N1 1,209; `n/a` 61 (blank upstream).

The `*_events.json` sidecars describe the columns. The `trial_type` stage meanings (Wake, N1, N2, N3, REM) follow the AASM staging stated in the upstream record. The `Levels` entry for event codes is present in 37 of the 93 `*_events.json` files: 35 list all five AASM stages, `sub-T1x4` lists the 4 stages occurring in that recording, and `sub-T1x7` lists the 5 AASM stages (with `?veil` normalized to `Wake`). The other 56 files have no `Levels` entry. The mapping from codes to meanings is recorded in `code/events_code_table.json`, which quotes the upstream sentences it relies on.

## File layout

```
dataset_description.json
README.md
CHANGES
LICENSE
participants.tsv
participants.json
.bidsignore
.gitattributes
code/events_code_table.json
derivatives/neuralreport/README.md
derivatives/neuralreport/dataset_description.json
derivatives/neuralreport/report.html
derivatives/neuralreport/summary.json
sub-<label>/sub-<label>_scans.tsv
sub-<label>/eeg/sub-<label>_task-sleep_eeg.edf         (git-annex content)
sub-<label>/eeg/sub-<label>_task-sleep_eeg.json
sub-<label>/eeg/sub-<label>_task-sleep_channels.tsv
sub-<label>/eeg/sub-<label>_task-sleep_events.tsv
sub-<label>/eeg/sub-<label>_task-sleep_events.json
```

## At a glance

- 93 participants; 0 sessions; 93 EEG recordings; task `sleep`.
- Device (sidecar `ManufacturersModelName`): Nox A1 (Nox Medical).
- Sampling frequency: 200.0 Hz in 62 recordings, 250.0 Hz in 27, 199.7 Hz in 3, 199.9 Hz in 1 (see Dataset counts).
- Total recording duration: 790.1 h.
