[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001022-blue)](https://doi.org/10.82901/nemar.nm001022)

# taskDemandsECoG: intracranial EEG from human visual cortex in two patients during categorization and fixation tasks (Qadir et al., 2026)

Dataset corresponding to the publication [Task demands modulate neural representations in human intracranial electroencephalography](https://doi.org/10.1101/2025.04.23.648016) (PMC13105061) and the [OSF source record](https://osf.io/tw2c3).

## Source

OSF project "taskDemandsECoG", https://osf.io/tw2c3, https://doi.org/10.17605/OSF.IO/TW2C3 (folder `ecogTaskDemands-raw`, retrieved 2026-11-04).

## Licence

CC-BY-NC-SA-4.0. The OSF project licence was set to "CC-BY Attribution-NonCommercial-ShareAlike 4.0 International" on 2026-12-23, after the files were retrieved. The `dataset_description.json` inside the OSF release reads "CC BY". This deposit follows the more restrictive project licence; earlier versions of this deposit said CC-BY-4.0.

The OSF README now cites the article: Qadir et al., "Dissociating stimulus encoding and task demands in ECoG responses from human visual cortex", J Neurophysiol, https://doi.org/10.1152/jn.90115.2026.

## Ethics

Quoted from the preprint (https://doi.org/10.1101/2025.04.23.648016): "The experimental protocol was approved by the Institutional Review Board of the Baylor College of Medicine."

## Known discrepancy

`participants.tsv` gives the ages in the OSF release (23 and 45 years); the preprint reports 30 and 52 years. A free-text health comment column in the upstream table is not included.

## At a glance

- 2 subjects (`sub-01`, `sub-02`) and 2 sessions (`sub-01/ses-ieeg01`, `sub-02/ses-ieeg01`).
- 8 BrainVision iEEG recordings (0.7244 hours total) across the `Categorization1`, `Categorization2`, `Fixation1`, and `Fixation2` tasks.
- All recordings were sampled at 2000 Hz. The 4 recordings for `sub-01` each have 94 channels; the 4 recordings for `sub-02` each have 122 channels, as specified in the BrainVision `.vhdr` files and corresponding `*_ieeg.json` sidecars.
- No `*_channels.tsv` files are present upstream in this deposit; electrode coordinate files are provided as `*_electrodes.tsv` with their JSON sidecars.

## Directory layout

- `LICENSE` — CC-BY-NC-SA-4.0 license text.
- `dataset_description.json` — dataset metadata.
- `participants.tsv` and `participants.json` — participant data and column definitions.
- `CHANGES` — release history.
- `sub-01/sub-01_sessions.tsv` and `sub-01/sub-01_sessions.json` — `sub-01` session metadata.
- `sub-02/sub-02_sessions.tsv` and `sub-02/sub-02_sessions.json` — `sub-02` session metadata.
- `sub-01/ses-ieeg01/ieeg/` — `sub-01` BrainVision iEEG recordings, events, and electrode coordinates.
- `sub-02/ses-ieeg01/ieeg/` — `sub-02` BrainVision iEEG recordings, events, and electrode coordinates.
- `derivatives/neuralreport/` — NeuralReport QC summary and report.
