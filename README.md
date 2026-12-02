<h1 align="center">Standardize MEG/EEG FIF Files as MNE Raw</h1>

<p align="center">
  Converts one or more MEG/EEG FIF files to MNE-Python Raw with mne.io.read_raw_fif, optionally reassigning channel types and renaming channels, and outputs the raw file(s) with a channel QC report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.955"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.955-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Converts one or more MEG/EEG FIF files to MNE-Python Raw with mne.io.read_raw_fif, optionally reassigning channel types and renaming channels, and outputs the raw file(s) with a channel QC report.**

Reads each FIF file with `mne.io.read_raw_fif`, optionally reassigns channel types (`set_channel_types`, for example spare EEG channels that carry EOG/ECG) and renames channels (`rename_channels`), and re-saves it as `raw.fif` (a single input) or `raw_<n>.fif` (one per input, numbered from 1 in input order, when several files are given). Each file is processed independently and nothing is concatenated. It also writes an HTML report with the channel information of every file (`report.html`) and a `product.json` summary. Use it to bring FIF recordings into the brainlife MNE pipeline in a consistent format.

| | |
|---|---|
| **Inputs** | `neuro/meg/fif` |
| **Outputs** | `neuro/meeg/mne/raw` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.955](https://doi.org/10.25663/brainlife.app.955) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `fif` | `neuro/meg/fif` | yes | One or more MEG/EEG recordings in FIF format (a single path, or a list of paths). Only the `fif` file of each dataset is read. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` | MNE raw data: `raw.fif` for a single input, or `raw_<n>.fif` per input file. |
| `out_report` | `report/html` | HTML QC report with the channel information of every processed file (`report.html`). |

<details>
<summary><b>Parameters</b> (2)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `channel_types` | string | none (no reassignment) | Optional channel-type reassignments, comma-separated `chan_name-new_type` pairs (e.g. `EEG061-eog,EEG062-eog,EEG063-ecg,EEG064-misc` for a system that digitizes EOG/ECG through spare EEG channels). Applied with MNE's `set_channel_types()` before saving. |
| `rename_channels` | string | none (no renaming) | Optional channel renames, comma-separated `old_name-new_name` pairs (e.g. `EEG061-EOG061,EEG062-EOG062,EEG063-ECG063`). Applied with MNE's `rename_channels()`, after `channel_types`. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.955](https://doi.org/10.25663/brainlife.app.955), select one or more `neuro/meg/fif` datasets from your project as the `fif` input, optionally set `channel_types` and `rename_channels`, and press **Execute**. The refined raw data are saved to your project as `neuro/meeg/mne/raw` (`raw.fif`, or `raw_<n>.fif` per input file). The QC report `out_report/report.html` and `product.json` are written in the task's working directory; the report is not a registered output, so it is not saved to the project as a dataset.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/); the App runs in `brainlifemeeg/mne:1.12.1`.

1. Clone this repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/fif2mne.git
   cd fif2mne
   ```

2. Create `config.json` with the path of your FIF file (or a list of paths for several files) and the optional parameters:

   ```json
   {
       "fif": "/path/to/sub-01_task-example_raw.fif",
       "channel_types": "",
       "rename_channels": ""
   }
   ```

3. Run `./main`.

## Configuration Parameters

The required `fif` input (a path, or a list of paths) is described under Inputs above; an empty or missing value stops the App with an error recorded in `product.json`. The optional parameters are:

| key | type | default | description |
|---|---|---|---|
| `channel_types` | string | none (no reassignment) | Optional comma-separated channel-type reassignments, format `"chan_name-new_type,chan_name2-new_type2"` (e.g. `"EEG061-eog,EEG062-eog,EEG063-ecg,EEG064-misc"`). Applied via MNE's `set_channel_types()` before saving. |
| `rename_channels` | string | none (no renaming) | Optional comma-separated channel renames, format `"old_name-new_name,old_name2-new_name2"` (e.g. `"EEG061-EOG061,EEG062-EOG062"`). Applied via MNE's `rename_channels()`, after `channel_types`. |

## Local Testing

With `config.json` in place (see above), the script can also be run directly in an environment that has MNE-Python installed:

```bash
python3 main.py
```

## Technical Details

- Each input file is read with `mne.io.read_raw_fif` and processed independently; nothing is concatenated. With a single input the output is `out_dir/raw.fif`; with several inputs they are written as `out_dir/raw_1.fif`, `out_dir/raw_2.fif`, ... in input order.
- `channel_types` is applied first, using the original channel names; `rename_channels` is applied afterwards. Both are off when the key is absent or blank.
- The report (`out_report/report.html`) contains the raw-data summary and the channel information (`raw.info`) of every file, labelled with the file name when there are several; `product.json` holds the channel information of each processed file.
- The `neuro/meg/fif` datatype can also carry BIDS sidecars and Maxwell-filter calibration and cross-talk files; this App reads only the `fif` file.
- Supersedes the original single-file `bl.app.632` registration (owned by a different brainlife.io account and not updatable from this repo).

## Limitations

- Each `chan_name-new_type` / `old_name-new_name` pair is split at its first `-`, so channel names that themselves contain a hyphen cannot be addressed by `channel_types` or `rename_channels`.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Standardize MEG/EEG FIF Files as MNE Raw. brainlife.io App. [doi:10.25663/brainlife.app.955](https://doi.org/10.25663/brainlife.app.955)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
