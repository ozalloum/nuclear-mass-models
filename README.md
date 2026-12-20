# Nuclear-mass models

**How informative is agreement among nuclear-mass models? Chronology-respecting tests of error coverage and shell proximity**

This repository provides the code and data for testing how closely disagreement between FRDM2012, HFB-27, DZ31 and WS4 tracks errors in predicted nuclear masses.

[Release v1.2.2](https://github.com/ozalloum/nuclear-mass-models/releases/tag/v1.2.2) · [Reproduction instructions](REPRODUCE.md) · [Calcium data provenance](GSM_PROTOCOL_AMENDMENT.txt)

## Study design

The AME2012–2016 transition defines the development sample. The AME2016–2020 transition tests the frozen selection and scoring rules. The primary confirmation cohort contains 51 nuclei with experimental uncertainty below 100 keV. The broad cohort includes 20 additional nuclei.

| Confirmation cohort | Nuclei | Spearman ρ | Nuclei away from shell closures | ρ away from shell closures |
| --- | ---: | ---: | ---: | ---: |
| Primary | 51 | 0.265 | 42 | 0.161 |
| Broad | 71 | 0.329 | 52 | 0.155 |

The cohorts overlap and cover nuclei close to previously measured masses. The correlations describe error ranking. Interval coverage is evaluated separately.

## Code and data for the full analysis

Download `JPhysG_106072_Code_Data_v1.2.2.zip`, its SHA-256 checksum and the [numerical supplement](https://github.com/ozalloum/nuclear-mass-models/releases/tag/v1.2.2) from the release assets. The named ZIP includes the analysis of nuclei away from shell closures, the regression estimates, the calcium comparison and the scripts for Figures 2 and 7. The [reproduction guide](REPRODUCE.md) gives the commands for the full analysis.

Version 1.2.2 adds the recovered input conversion scripts and the reconstruction record for 11 tables. All 47 CSV files and the confirmation results in JSON match v1.2.1 byte for byte. The plotting code adds a small margin below zero in Figure 2 to keep marker outlines visible.

## Reproduce the baseline

Use a fresh copy of the [main branch](https://github.com/ozalloum/nuclear-mass-models/tree/main). From the repository root, run

```bash
python -m pip install -r requirements.txt
python code/reproduce_repository.py
```

The script regenerates the baseline figures and runs ten checks against the archived results. Look for `PASS` in the terminal. To run the checks alone, use `python code/verify_repository.py`.

## Repository contents

- [Frozen protocol](frozen_protocol/) and [development configuration](stage2a_development/) record the prespecified decisions.
- [Data](data/), [code](code/) and [tables](tables/) contain the original baseline analysis.
- [Digitized calcium values](Li2020_Fig2b_GSM_digitized.csv) accompany the source documentation.

The calcium comparison uses estimates reconstructed from the plotted curves of Li et al. The two core series are kept separate. The ±0.10 MeV variation tests sensitivity to extraction error.

