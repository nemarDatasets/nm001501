[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001501-blue)](https://doi.org/10.82901/nemar.nm001501)

# Lock-in functional near-infrared spectroscopy for measurement of the haemodynamic brain response

## What this dataset is

BIDS (raw) fNIRS dataset: Lock-in functional near-infrared spectroscopy for measurement of the haemodynamic brain response. This deposit contains 1 participant(s); 1 SNIRF recording(s); task(s): visualcheckerboard. Source record: https://opticapublishing.figshare.com/collections/Lock-in_functional_near-infrared_spectroscopy_for_measurement_of_the_haemodynamic_brain_response/5840273.
NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.


## Citation and contact

Wojtkiewicz, Stanislaw, Bejm, Karolina, Liebert, Adam. "Lock-in functional near-infrared spectroscopy for measurement of the haemodynamic brain response". https://opticapublishing.figshare.com/collections/Lock-in_functional_near-infrared_spectroscopy_for_measurement_of_the_haemodynamic_brain_response/5840273. This deposit is a signal-preserving BIDS conversion of that release.

## Source

- Repository: figshare (figshare:5840273)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.c.5840273.v2
- URL: https://opticapublishing.figshare.com/collections/Lock-in_functional_near-infrared_spectroscopy_for_measurement_of_the_haemodynamic_brain_response/5840273
- Creators (repository metadata): Wojtkiewicz, Stanislaw; Bejm, Karolina; Liebert, Adam
- Publication year: 2022
- Licence stated by the source: CC-BY-4.0
- Associated paper: doi:10.1364/BOE.448038 (Lock-in functional near-infrared spectroscopy for measurement of the haemodynamic brain response)


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: the approval and consent statement of the earlier study Bejm et al. (2019, doi:10.1364/BOE.10.006296, PMC6913388): "Ethical approval was obtained from the Commission of Bioethics at Military Institute of Medicine, Poland (permission no.90/WIM/2018) before commencing the study. All volunteers provided a written consent before participation and were treated in accordance with the Declaration of Helsinki." The associated 2022 article (doi:10.1364/BOE.448038, PMC9045899) states that its in-vivo data were collected on six healthy volunteers following protocols adopted from that earlier study and gives no separate ethics statement; neither article states that the 2019 approval covers these recordings.


## At a glance

- 1 participant(s); 1 SNIRF recording(s); task(s): visualcheckerboard; device (sidecar): in-house (authors' laboratory) in-house high-density diffuse optical tomography system (avalanche photodiode detectors, LED sources); sampling 28.03 Hz (28.0269 Hz). Each recording has 64 channels (32 source-detector combinations x 2 wavelengths = 64 `NIRSCWAMPLITUDE` channels). Signal-preserving BIDS conversion; details in Conversion below.

## Directory layout

Files on disk in this deposit (`tree`-style; repository plumbing such as `.gitattributes`, `.gitignore`, `.github/workflows/` and `.nemar/` is not listed):

```
.
├── .bidsignore
├── CHANGES
├── LICENSE
├── README
├── dataset_description.json
├── participants.json
├── participants.tsv
├── sub-01/
│   └── nirs/
│       ├── sub-01_coordsystem.json
│       ├── sub-01_optodes.tsv
│       ├── sub-01_task-visualcheckerboard_channels.tsv
│       ├── sub-01_task-visualcheckerboard_nirs.json
│       └── sub-01_task-visualcheckerboard_nirs.snirf
└── derivatives/
    └── neuralreport/
        ├── README.md
        ├── dataset_description.json
        ├── report.html
        └── summary.json
```

There is no `scans.tsv`: the release holds one recording and no scans table. No conversion-script or source-archive directory is included in this deposit.

## Contents of this copy

- Recordings converted: 1 of 1 selected (table files in the release); subjects: 1; total duration: 0.142 h.
- fNIRS recording files found by the census, by format: {'table': 1}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'m': 2, '': 1, 'pdf': 1}. They stay available from the source repository.
- Converted: amplitude_750 and amplitude_850 (detected light intensities, all 32 source-detector combinations x 2 wavelengths) at Fm. Not converted: the two MATLAB scripts (lock-in filtering and haemoglobin calculation, 19166456 and 19166462) and the paper PDF (19212606).
- Tasks (BIDS task labels): visualcheckerboard.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 64}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 1 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- Paper: six healthy volunteers measured; this release holds one recording (one volunteer); no age/sex given for it

## Conversion

- signal tables were written to SNIRF 1.1. Raw light-intensity columns became CW amplitude channels (SNIRF dataType 1, one channel per source-detector pair and wavelength); values are unchanged. Source/detector indices are the release's source (1-8) and detector (1-4) numbers, the 2nd and 1st dimensions of amplitude_750 / amplitude_850 (analyse_lockin_in_vivo_published.m), one channel per source-detector combination (32) and wavelength; no positions are stored (optodes n/a).
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Notes from the readers: fs 28.0269 Hz from Fm; source/detector indices from the channel names.

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 750.0, 850.0 | 19166456/analyse_lockin_in_vivo_published.m (release, header comment) | amplitude_750 - detected intensity @750nm ... amplitude_850 - detected intensity @850nm | stated |
| Sampling frequency (Hz) | 28.02691 | lock_in_in_vivo_data_published.mat: Fm; 19166456/analyse_lockin_in_vivo_published.m (release, header comment) | Fm 28.027 (script: 'Fm - in Hz, sampling frequency') | stated |
| Device | in-house high-density diffuse optical tomography system (CW, LED sources, ava... | https://doi.org/10.1364/BOE.448038 (PMC9045899, Section 2.4 Testing methods > In-vivo visual cortex stimulation) | The high-density diffuse optical tomography measurement system is in-house developed and capable of high dynamic range measurements (up to 7 orders of magnitude). This is enabled by in-house developed avalanche photodiode detection and LED light source modules. | paper |
| Channel kinds | raw CW light intensity (SNIRF dataType 1, NIRSCWAMPLITUDE) per source-detecto... | 19166456/analyse_lockin_in_vivo_published.m (release, header comment) | detected intensity @750nm, sampled @Fm by 24-bit ADC converted, in the ADC units (from 0 to 16777216) | stated |
| Channel layout | MATLAB v7.3 arrays amplitude_750 / amplitude_850, detector (4) x source (8) x... | 19166456/analyse_lockin_in_vivo_published.m (release, header comment) | 1st dimension - detector number / 2nd dimension - source number / 3rd dimension - time; HDF5 shapes (14335, 8, 4) | stated |

- Wavelengths (nm): paper: 'Source points combine two wavelengths of 750 nm and 850 nm using a bifurcated bundle of optical fibres.'
- Sampling frequency (Hz): paper: 'The measurement frequency for the setup as in Fig. 4 (all pairs) was set to 28 Hz.' The time axis is sample index / Fm
- Channel kinds: values 9.4e5-2.1e8 (750 nm) and 2.2e6-6.1e8 (850 nm), no zeros or NaN
- Channel layout: paper text says '4 sources x 8 detectors x 2 wavelengths'; the release script and the array say 8 sources and 4 detectors; the release is followed

## Known issues

- Single recording without stimulus timing or optode positions.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.

## Events

- 0 events over all runs.
- The converted files carry no events. No events.tsv: the release holds no stimulus timing. Paper: 'A flickering (at 8 Hz) black and white, round checkerboard was displayed ... The protocol was set as: >=30 s of rest followed by 10 epochs of 40 s, built as 20 s of stimulation and 20 s of rest. The visual stimulation is synchronized with the fNIRS measurement through an external PC registering sync signals' (the sync signals are not released). The release script uses 30-90 s of the lock-in time axis as the rest reference ('rest_start_time = 30; rest_stop_time = 90').

## Known gaps

- No optode positions are released; source and detector indices are the release's numbers (sources x1-x8, detectors o1-o4 in the script's layout sketch: 'x1 x2 / x6 o4 x8 / o1 o2 / x5 o3 x7 / x3 x4'). All 32 combinations are written; the paper uses 30 mm and 15 mm pairs of this mesh.
- No stimulus events: the protocol (>=30 s rest, then 10 x [20 s checkerboard + 20 s rest]) is stated by the paper but the onsets are not in the release.
- Intensities are in ADC units as stated by the script ('in the ADC units (from 0 to 16777216)'), but the values reach 2.10e8 (750 nm) and 6.10e8 (850 nm), above the stated 24-bit range: converted as released.
- One of the six volunteers of the paper is released.

## Release contents

This release contains the converted BIDS-NIRS recording for `sub-01` (`sub-01/nirs/`), root metadata (`dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `README`, `LICENSE`), and automated quality-control summaries under `derivatives/neuralreport/`. No separate conversion scripts or raw source archives are bundled; original files remain available at https://doi.org/10.6084/m9.figshare.c.5840273.v2.

## Source verification

- Repository record: Wojtkiewicz, Stanislaw; Bejm, Karolina; Liebert, Adam (2022). *Lock-in functional near-infrared spectroscopy for measurement of the haemodynamic brain response*. Figshare collection `https://doi.org/10.6084/m9.figshare.c.5840273.v2` (`CC-BY-4.0`), matching the deposit's `Authors`, `1` subject folder (`sub-01`), and `1` in-vivo visual stimulation recording. Associated article: `doi:10.1364/BOE.448038` (earlier cohort methods/ethics in `PMC6913388`, `doi:10.1364/boe.10.006296`).
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 1 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
