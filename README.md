# Complexity of Resting Cortical Activity Predicts Neurophysiological Responses to Theta- Burst Stimulation but Fails to Generalize: A Rigorous Machine-Learning Approach

## Dataset overview

Preprocessed epoched resting-state EEG (`task-rest`) and single-pulse primary motor cortex (M1) TMS-evoked potential EEG (`task-sptms`) derivative recordings (`DatasetType: "derivative"`, `RecordingType: "epoched"`, converted from EEGLAB `.set` files in `PLOS_Comp_Bio_Data_Anonymized.7z` to `IEEE_FLOAT_32` BrainVision `.vhdr/.vmrk/.eeg` in `uV`) across all `52` healthy right-handed adult participants (`350` runs total) from two independent sham-controlled intermittent theta-burst stimulation (iTBS) test-retest reliability cohorts collected at Beth Israel Deaconess Medical Center (BIDMC, Boston, MA):

- Upstream Zenodo release (`Authors` & `Name`): Matthew Ning, Haoqi Sun, Brice Passera, Duygu Bagci Das, Brandon Westover, Alvaro Pascual-Leone, Emiliano Santarnecchi, Mouhsin M Shafi, Recep Ozdemir, https://doi.org/10.5281/zenodo.19238430 (`CC-BY-4.0`; concept DOI `10.5281/zenodo.18704250`)
- Companion article: Ning et al. (2026), *PLOS Computational Biology*, https://doi.org/10.1371/journal.pcbi.1014154

Total duration across all 350 epoched BrainVision recordings is `15.55 hours` (`15.552778 h`) measured from the headers.

## Cohort structure, tasks, and `acq-*` blocks

- **Cohort 1 (`sub-c1s001..sub-c1s048`, `N = 28`, collected 2018–2021, `171` runs)** and **Cohort 2 (`sub-c2s01..sub-c2s24`, `N = 24`, collected 2016–2019, `179` runs)** are two independent test-retest cohorts (`52` distinct participants total).
- `task-rest` (`acq-eyesopen`, `92` runs: `54` Cohort 1 + `38` Cohort 2): Pre-iTBS eyes-open baseline resting-state EEG segmented into `10.0 s` (`2500`-sample) epochs at `250.0 Hz` (`eyes_open_rest_epoch` in `*_events.tsv`).
- `task-sptms` (`258` runs across initial test visit `itbs1` and retest visit `itbs2`): Single-pulse TMS at `120%` RMT over the left M1 motor hotspot segmented into `1.5 s` (`-500` to `+999 ms`, `1500`-sample) epochs at `1000.0 Hz` (`tms_epoch_window` and `single_pulse_m1_tms` at `+0.500 s` in `*_events.tsv`) across `pretbs` (pre-iTBS baseline), `post05m` (5 min post-iTBS), `post20m` (20 min post-iTBS, Cohort 2), and `post25m`/`post35m` (25/35 min post-iTBS, Cohort 1).
- **Channel count reconciliation (`59–63` cortical `EEG` channels per run):** Recordings were acquired with a 64-channel TMS-compatible scalp EEG cap; in the anonymized preprocessed EEGLAB `.set` derivative files distributed on Zenodo, bad/noisy channels removed during preprocessing leave `59` to `63` clean cortical `EEG` channels per run (`EEGChannelCount` in each `*_eeg.json` matches its `*_channels.tsv` 1-to-1 across all `350` runs, including the left-motor LMFP ROI `C1, C3, C5, FC1, FC3, FC5` analyzed in Ning et al., 2026).

## Participant count and omitted non-EEG files (`sourcedata/README`)

All 28 Cohort 1 participants (2018-2021, sub-c1s001..sub-c1s048) and all 24 Cohort 2 participants (2016-2019, sub-c2s01..sub-c2s24) reported in Ning et al. (2026, PLOS Computational Biology 10.1371/journal.pcbi.1014154) and distributed in Zenodo 10.5281/zenodo.19238430 are included (28 + 24 = 52 independent healthy right-handed adults across two independent BIDMC test-retest studies; zero cross-cohort overlap). All `350` cortical `.set` files in `PLOS_Comp_Bio_Data_Anonymized.7z` are included; the remaining `224` peripheral hand-muscle MEP `.mat` and LabChart `.adicht` files (`350 + 224 = 574` archive files) are omitted from the EEG BIDS tree and documented in `sourcedata/README`.

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC-BY-4.0` (matching Zenodo `10.5281/zenodo.19238430`).
- Ethics approval (from Ning et al., 2026, https://doi.org/10.1371/journal.pcbi.1014154, Materials and methods -> Participants, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "In accordance with the Declaration of Helsinki, experimental protocols and voluntary participation procedures were explained to all participants before they gave their written informed consent for the study. All questionnaires and procedures were approved by the Institutional Review Board of the Beth Israel Deaconess Medical Center, Boston, MA."
