[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001683-blue)](https://doi.org/10.82901/nemar.nm001683)

# NeuXus artifact reduction validation data

Raw (unprocessed) BrainVision EEG recorded simultaneously with fMRI during a motor imagery task, converted to BIDS. There is 1 subject (`sub-01`), 0 sessions, and 1 BrainVision EEG recording (`sub-01_task-motorimagery_eeg.vhdr`). The recording has 32 channels (31 EEG + 1 ECG), a 5000.0 Hz sampling rate, and a duration of 363.1198 s / 0.1009 h. No gradient or other artifact correction has been applied, because the upstream author deposited the data to validate artifact reduction software.

## Source
Caetano, G. "NeuXus artifact reduction validation data", figshare, version 2, https://doi.org/10.6084/m9.figshare.22561555.v2 (published 2023-04-05). Licence: CC BY 4.0, as stated on the record's DOI metadata. The upstream record states the data were uploaded to validate the EEG artifact reduction tool at https://github.com/LaSEEB/NeuXus/tree/master/examples/mri-artifact-correction.

## Acquisition (from the upstream description and the BrainVision header)
EEG acquired with an MR-compatible Brain Products system (32-channel BrainCap-MR) and BrainVision Recorder, 5000 Hz, 0.5 uV resolution, 10 s low cutoff (hardware, as listed in the header), 250 Hz high cutoff, no notch, software filters disabled. fMRI was acquired at the same time in a 3T scanner while the subject performed a motor imagery task. The task label `motorimagery` comes from the upstream description. Channel 32 is ECG. The reference electrode is listed in the header only as "Ref"; its location is not documented, so EEGReference is n/a.

## Conversion scope
All upstream files were converted: file.vhdr, file.vmrk, file.eeg (3 of 3). Events (`events.tsv`) are the 287 BrainVision markers of the recording: 182 `SyncStatus/Sync On` (amplifier synchronisation) and 105 `Stimulus/S  N` markers (S 1 to S 12, as named by the recorder; the double space is in the source). The upstream record does not document what the stimulus codes mean, so they are kept as raw codes with no condition labels. The acquisition date was removed from the scans table (acq_time is n/a). Participant age, sex and handedness are not documented upstream (n/a). The power line frequency is not documented upstream (n/a).

## Events, participants and scans
Events are present in `sub-01/eeg/sub-01_task-motorimagery_events.tsv` and described by `sub-01/eeg/sub-01_task-motorimagery_events.json`. The event table contains the raw BrainVision synchronization and stimulus markers. `participants.tsv` and `participants.json` are included. `sub-01/sub-01_scans.tsv` is included; its `acq_time` is anonymized as `n/a`.

## Ethics
The human EEG-fMRI validation study was approved by the Hospital da Luz Ethics Committee (Comissao de Etica do Hospital da Luz, Lisbon, Portugal) in accordance with the Declaration of Helsinki, and written informed consent was obtained from all participants (Caetano et al., NeuroImage 2023, doi:10.1016/j.neuroimage.2023.120353).

## Derivatives
No `derivatives/` directory is present in this repository; the checkout contains the raw BIDS dataset only, with no derivative report artifacts to inspect or cite.

## Directory layout
```text
.
├── .bidsignore
├── .gitattributes
├── .gitignore
├── .nemar
│   └── metadata.json
├── CHANGES
├── LICENSE
├── README
├── dataset_description.json
├── participants.json
├── participants.tsv
└── sub-01
    ├── eeg
    │   ├── sub-01_space-CapTrak_coordsystem.json
    │   ├── sub-01_space-CapTrak_electrodes.json
    │   ├── sub-01_space-CapTrak_electrodes.tsv
    │   ├── sub-01_task-motorimagery_channels.tsv
    │   ├── sub-01_task-motorimagery_eeg.eeg
    │   ├── sub-01_task-motorimagery_eeg.json
    │   ├── sub-01_task-motorimagery_eeg.vhdr
    │   ├── sub-01_task-motorimagery_eeg.vmrk
    │   ├── sub-01_task-motorimagery_events.json
    │   └── sub-01_task-motorimagery_events.tsv
    └── sub-01_scans.tsv
```
