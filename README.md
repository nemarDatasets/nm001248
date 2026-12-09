[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001248-blue)](https://doi.org/10.82901/nemar.nm001248)

# Integrative EEG/fMRI Evidence for a Multi-scale Network underlying Self-Face and Personal-Object Recognition

## What this dataset is

Raw scalp EEG (BioSemi BDF, 1024 Hz) from the EEG experiment of a self-face and personal-object ownership study: 30 participants, one continuous recording each, while they categorised series of face and object images as "mine" or "others" (`task-ownership`). This is the EEG part only. The same participants also took part in a separate fMRI experiment; no fMRI or fNIRS data are in the source record or in this dataset. The recordings are raw: no filtering, re-referencing, resampling or epoching was applied.

The dataset name is the title of the source record. That record contains only the 30 EEG recordings converted here.

## Source

- Source title: Integrative EEG/fMRI Evidence for a Multi-scale Network underlying Self-Face and Personal-Object Recognition
- Source record: Asanowicz, Dariusz (2026). Harvard Dataverse, version 1.0 (released 2026-09-24), https://doi.org/10.7910/DVN/JFZXMB , https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/JFZXMB&version=1.0 . Version 1.0 is the only released version of the record.
- Licence of the source record: CC0 1.0 (Creative Commons Zero, public domain dedication). This dataset is distributed under the same licence (`CC0-1.0`).
- Publication named by the source record: Kotlewska, I., Panek, B., Bielski, K., & Asanowicz, D. (2026). Integrative EEG/fMRI evidence for a multi-scale network underlying self-face and personal-object recognition. Cortex, 205, 340-376. https://doi.org/10.1016/j.cortex.2026.09.020 . The record's description says it holds the data "for the findings presented in the publication" of that title. The article's own transparency statement points to an OSF project for its raw and processed data, code and materials; that project is not a source of this dataset.

## What was converted and what was left out

- Converted: all 30 files of the source record, `sub-01.bdf` to `sub-31.bdf` (there is no `sub-14` file in the record), one BIDS recording per file.
- Left out: nothing from the source record. The record holds no other files (no analysis scripts, no fMRI, fNIRS or behavioural data, no participant table).
- The BDF signal data were not modified. The BDF header's start date and the patient and recording identification fields were anonymised.

## Participants, recordings and labels

- Participants: 30. The publication's EEG methods state that thirty university students took part, and the same thirty were tested in the fMRI experiment. The 30 subject labels (`sub-01` to `sub-31`, without `sub-14`) are the file names of the source record. `participants.tsv` lists the labels only; no demographic data were added.
- Recordings: 30 continuous recordings (one per participant), 32.15 h in total, measured from the file headers.
- Task label `ownership`: the paper's task, in which each trial showed six images of faces or of objects that were the participant's own ("mine") or someone else's ("others"); four blocks of 40 trials, with oddball catch trials. Sessions and runs: none (one recording per participant).
- Events: no `events.tsv` files were written. Stimulus and response codes are in the BDF `Status` channel; the source record does not document the code values.

## Channels

Each recording has 41 channels at 1024 Hz:
- 32 scalp electrodes (`Fp1` ... `Cz`), as described in the publication (BioSemi ActiveTwo, modified 10-20 layout).
- 8 BioSemi external inputs `EXG1` to `EXG8`, typed `EEG` in `channels.tsv`. The publication says the external electrodes were used for the linked-mastoid reference and for vertical and horizontal EOG, but it does not say which input carries which electrode, so they are kept under their recorded names. `EEGChannelCount` (40) therefore counts the 32 scalp channels plus these 8 inputs.
- 1 trigger channel `Status` (`TRIG`).
EEG and fNIRS were recorded together during the EEG experiment; the fNIRS data are not in the source record.

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed by NEMAR from the converted recordings. It is not part of the source record.

## Ethics

`EthicsApprovals` quotes the publication's EEG experiment (section "EEG experiment: methods", Participants): "The experimental protocols were approved by the local ethics committee at Jagiellonian University."

## Citation

Please cite the source record (Asanowicz, 2026, https://doi.org/10.7910/DVN/JFZXMB , version 1.0) and the publication (Kotlewska et al., 2026, https://doi.org/10.1016/j.cortex.2026.09.020).
