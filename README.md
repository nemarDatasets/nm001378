[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001378-blue)](https://doi.org/10.82901/nemar.nm001378)

# Raw EEG from a simultaneous EEG and eye-tracking study of 31 elite athletes and 43 college students during alertness and concentration tasks (eye-tracking files not included)

## What this dataset is

BIDS (raw) EEG dataset: Raw EEG from a simultaneous EEG and eye-tracking study of 31 elite athletes and 43 college students during alertness and concentration tasks (eye-tracking files not included). This deposit contains 74 participant(s); 148 EEG recording(s); task(s): ABT, CCT. Source record: https://doi.org/10.6084/m9.figshare.c.5740424.v1.
This dataset holds the raw scalp EEG of the figshare collection "A simultaneous EEG and eye-tracking dataset in elite athletes during alertness and concentration tasks": 148 continuous recordings (one Alertness Behavior Task and one Concentration Cognitive Task recording per participant) from 74 participants (31 athletes and 43 controls), 110.18 h in total, measured from the file headers. The upstream files are the raw recordings of the acquisition software (Curry 8); they were converted to BrainVision without filtering, resampling or re-referencing. The simultaneous eye-tracking recordings of the same collection are not part of this dataset.


## Citation and contact

Yuguo Yu, Xinzhen Pei, Guiying Xu, Yunhui Zhou, Luna Tao, Xiaozhu Cui, Zhenyu Wang, Bingru Xu, An-Li Wang, Xi Zhao, Haijun Dong, Yan An, Yang Cao, Ruxue Li, Honglin Hu. "A simultaneous EEG and eye-tracking dataset in elite athletes during alertness and concentration tasks" (figshare collection). https://doi.org/10.6084/m9.figshare.c.5740424.v1. This deposit is a BIDS conversion of that release (recordings rewritten as BrainVision float32; see What was changed).

## Source
- Upstream title: A simultaneous EEG and eye-tracking dataset in elite athletes during alertness and concentration tasks
- Upstream record: figshare collection, version 1, https://doi.org/10.6084/m9.figshare.c.5740424.v1 (published 2022-07-29).
- Upstream authors (collection creators, in record order): Yuguo Yu; Xinzhen Pei; Guiying Xu; Yunhui Zhou; Luna Tao; Xiaozhu Cui; Zhenyu Wang; Bingru Xu; An-Li Wang; Xi Zhao; Haijun Dong; Yan An; Yang Cao; Ruxue Li; Honglin Hu.
- Associated paper (linked by the collection record): Yu, Y. et al. A simultaneous electroencephalography and eye-tracking dataset in elite athletes during alertness and concentration tasks. Scientific Data (2022), https://doi.org/10.1038/s41597-022-01575-0.
- Files converted: the Curry EEG files (`.cdt` data, `.cdt.dpa` or `.cdt.dpo` header, `.cdt.ceo` events) inside the 74 participant ZIP archives of the collection (one figshare article per participant, all version 1; their DOIs are listed in `SourceDatasets`).
- Licence: each participant article is released under CC0 1.0 (figshare API and DataCite metadata of every article), and this dataset is distributed under CC0 1.0 (`License` in dataset_description.json). The DataCite entry of the collection record itself lists CC BY 4.0; please cite the collection and the paper.

## Participants
`participants.tsv` lists 74 labels, one per participant, matching the record ("31 professional shooting, archery and modern pentathlon athletes (Sub3** and Sub5**) and 43 college students (Sub0** and Sub7**)") and the paper ("Seventy-four participants were recruited in total"). `sub-NNN` is the upstream participant id `SubNNN` without the `Sub` prefix. The `group` column (athlete / control) is the prefix of the upstream archive name (`Athlete_SubNNN`, `Control_SubNNN`). No other per-participant values were added; the upstream demographics spreadsheet is not included.

## Tasks (label -> condition, from the paper)
- `task-ABT`: Alertness Behavior Task, 10 minutes, adapted from the Mackworth Clock Test (paper, Experiment 1). Upstream folder `Experiment1_ABT`.
- `task-CCT`: Concentration Cognitive Task, 70-90 minutes, upstream folder `Experiment2_CCT`. Its five parts (resting states, baseline focus, interventions, concentration task done twice, resting states), which the paper calls sessions, are segments of one continuous recording; they are marked by the events, not by BIDS `ses-` labels.
Each participant has one recording per task (ABT: 74 recordings, CCT: 74 recordings).

## Recordings and channels
- Acquisition (paper): Neuroscan SynAmps2 with Curry 8.0, 1000 Hz sampling rate, 24-bit A/D, 64-channel cap, reference electrode Cz, ground midway between Fz and Fpz. Sampling rate in this dataset: 1000 Hz (the rate stated in every Curry header; no resampling).
- Channels per recording as stored in the Curry header (65 channels: 16 recordings; 67 channels: 131 recordings; 69 channels: 1 recordings): 64 EEG, HEO and VEO typed EOG (the paper: "2 bipolar electrooculogram (EOG) channel"), and the Curry `Trigger` channel typed TRIG; in 1 recordings a channel labelled `EKG` (typed ECG from its header label; the paper does not describe it), 1 recordings a channel labelled `EMG` (typed EMG from its header label; the paper does not describe it). MNE reads all non-EEG channels of these files as miscellaneous; only these types were changed, as stated here and in `channels.tsv`.
- Units: the Curry headers give microvolts (DataUnit uV); the BrainVision files store IEEE float32 microvolts. Read back from the BrainVision files, the first and last 30 000 samples of every channel agree with the Curry source to float32 precision (largest relative difference 6.0e-08).
- Header cross-check: for every recording, the sampling rate, sample count, channel count and channel labels read by MNE equal those in the Curry header text (header file versions {'800': 148}).

## Events
The 103059 events stored in the Curry `.cdt.ceo` files are written to `events.tsv` (and the `.vmrk` markers) with their stored codes in `value` and `trial_type`. The `*_events.json` sidecars give the meaning of each code as the paper states it (Fig. 2: ABT; Table 2: CCT). Codes ['128', '130', '132', '134', '135', '136', '16', '24', '3', '38', '4', '5', '6', '7', '8', '800000', '800001'] are not described in the paper; they are listed as 'not documented upstream'. Codes not listed in the paper but stored with a text remark in the Curry event files: 700010 (remark 'Impedance Check'), in 24 recordings; their sidecar entry quotes the remark.

## What was changed
- Format: Curry 8 -> BrainVision (`.vhdr/.vmrk/.eeg`, float32) with MNE-Python 1.13.2 (`mne.io.read_raw_curry`, using curryreader 0.1.2) and mne-bids 0.20.
- Removed from the headers: recording date and time, amplifier serial/configuration text, and the electrode coordinates stored by the acquisition software.
- Signal values, channel order and labels, and event positions and codes are unchanged.

## What was left out
- The eye-tracking recordings (EyeLink `.edf` files, 148 in the participant archives): they are in SR Research's binary EDF format, which this conversion has no reader for, so they are not included. They remain available in the upstream collection.
- The other articles of the collection (Participants Behavior Results; Codes; Participants Questionnaires Results; Participants Demographic Information): spreadsheets, questionnaire results, behavioural results and analysis code (with processed eye-tracking files); not included.
- The native Curry files themselves; their contents are in the BrainVision files, sidecars and events files.

## Ethics
`EthicsApprovals` quotes the paper (Methods, Participants): "The study protocol was approved by the Ethics Committee of the School of Life Sciences, Fudan University."

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars; signal values were carried over to float32 as described in What was changed. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-09)

- Licence recorded for this deposit: CC0-1.0 (the licence of every converted participant article; see Source).
- Ethics approvals recorded in dataset_description.json: The study protocol was approved by the Ethics Committee of the School of Life Sciences, Fudan University.

## At a glance

- 74 participant(s); 148 EEG recording(s); task(s): ABT, CCT; device (sidecar): Neuroscan SynAmps2; sampling 1000.0 Hz (values carried over to float32; details in What was changed).
