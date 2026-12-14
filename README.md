[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001348-blue)](https://doi.org/10.82901/nemar.nm001348)

# Complexity of Resting Cortical Activity Predicts Neurophysiological Responses to Theta- Burst Stimulation but Fails to Generalize: A Rigorous Machine-Learning Approach

Preprocessed resting-state and TMS-EEG subset only; peripheral MEP recordings are omitted.

## Dataset overview

Preprocessed epoched resting-state EEG (`task-rest`) and single-pulse primary motor cortex (M1) TMS-evoked potential EEG (`task-sptms`) derivative recordings (`DatasetType: "derivative"`, `RecordingType: "epoched"`, converted from EEGLAB `.set` files in `PLOS_Comp_Bio_Data_Anonymized.7z` to `IEEE_FLOAT_32` BrainVision `.vhdr/.vmrk/.eeg` in `uV`) across all `52` healthy right-handed adult participants (`349` unique runs retained) from two independent sham-controlled intermittent theta-burst stimulation (iTBS) test-retest reliability cohorts collected at Beth Israel Deaconess Medical Center (BIDMC, Boston, MA):

- Upstream Zenodo release (`Title`, `Authors`, `DOI`): "Complexity of Resting Cortical Activity Predicts Neurophysiological Responses to Theta- Burst Stimulation but Fails to Generalize: A Rigorous Machine-Learning Approach"; Matthew Ning, Haoqi Sun, Brice Passera, Duygu Bagci Das, Brandon Westover, Alvaro Pascual-Leone, Emiliano Santarnecchi, Mouhsin M Shafi, Recep Ozdemir, https://doi.org/10.5281/zenodo.19238430 (`Version: "2"`, `CC-BY-4.0`; concept DOI `10.5281/zenodo.18704250`)
- Companion article: Ning et al. (2026), *PLOS Computational Biology*, https://doi.org/10.1371/journal.pcbi.1014154

Total duration across all `349` unique epoched BrainVision recordings is `15.50 hours` (`15.499444 h`) measured from the headers.

## Cohort structure, tasks, and `acq-*` blocks

- **Cohort 1 (`sub-c1s001..sub-c1s048`, `N = 28`, collected 2018–2021, `171` runs)** and **Cohort 2 (`sub-c2s01..sub-c2s24`, `N = 24`, collected 2016–2019, `178` unique runs retained)** are two independent test-retest cohorts (`52` distinct participants total).
- `task-rest` (`acq-eyesopen`, `92` runs: `54` Cohort 1 + `38` Cohort 2): Pre-iTBS eyes-open baseline resting-state EEG segmented into `10.0 s` (`2500`-sample) epochs at `250.0 Hz` (`eyes_open_rest_epoch` in `*_events.tsv`).
- `task-sptms` (`257` unique runs across initial test visit `itbs1` and retest visit `itbs2`): Single-pulse TMS at `120%` RMT over the left M1 motor hotspot segmented into `1.5 s` (`-500` to `+999 ms`, `1500`-sample) epochs at `1000.0 Hz` (`tms_epoch_window` and `single_pulse_m1_tms` at `+0.500 s` in `*_events.tsv`) across `pretbs` (pre-iTBS baseline), `post05m` (5 min post-iTBS), `post20m` (20 min post-iTBS, Cohort 2), and `post25m`/`post35m` (25/35 min post-iTBS, Cohort 1).
- **Channel count reconciliation (`59–63` cortical `EEG` channels per run):** Recordings were acquired with a 64-channel TMS-compatible scalp EEG cap; in the anonymized preprocessed EEGLAB `.set` derivative files distributed on Zenodo, bad/noisy channels removed during preprocessing leave `59` to `63` clean cortical `EEG` channels per run (`EEGChannelCount` in each `*_eeg.json` matches its `*_channels.tsv` 1-to-1 across all `349` runs, including the left-motor LMFP ROI `C1, C3, C5, FC1, FC3, FC5` analyzed in Ning et al., 2026).

## Participant count, upstream duplicate exclusion, and omitted non-EEG files (`sourcedata/README`)

All `28` Cohort 1 participants (`sub-c1s001..sub-c1s048`) and all `24` Cohort 2 participants (`sub-c2s01..sub-c2s24`) reported in Ning et al. (2026) and distributed in Zenodo `10.5281/zenodo.19238430` are included (`28 + 24 = 52` independent healthy right-handed adults; zero cross-cohort overlap). Of the `574` files inside `PLOS_Comp_Bio_Data_Anonymized.7z`:
- **`349` unique cortical EEGLAB `.set` recordings** are included in BrainVision BIDS format (`0` duplicate signal checksums).
- **`1` upstream-duplicated cortical `.set` file** (`Cohort2/iTBS_V2/Sbj08_V6_SP___T20_S11_GMFA.set`, `49,938,400 B`, `sha256=6442b9c2859a...`, whose `48,384,000 B` `EEG.data` signal matrix duplicates `Cohort2/iTBS_V1/Sbj08_V3_SP__T20_S11_GMFA_New.set`, `49,938,072 B`, `sha256=b968e4631f55...`) is omitted (`sub-c2s08` `ses-v06` `acq-itbs2post20m`).
- **`224` peripheral hand-muscle MEP `.mat` and LabChart `.adicht` files** (`349 + 1 + 224 = 574` archive files) are omitted from the EEG BIDS tree and documented in `sourcedata/README`.

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC-BY-4.0` (matching Zenodo `10.5281/zenodo.19238430`).
- Ethics approval (from Ning et al., 2026, https://doi.org/10.1371/journal.pcbi.1014154, Materials and methods -> Participants, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "In accordance with the Declaration of Helsinki, experimental protocols and voluntary participation procedures were explained to all participants before they gave their written informed consent for the study. All questionnaires and procedures were approved by the Institutional Review Board of the Beth Israel Deaconess Medical Center, Boston, MA."

The pinned record and companion article’s methods/supplement do not state the original EEG acquisition sampling rates; deposited rates are 250 Hz (resting EEG) and 1000 Hz (TMS-EEG).
