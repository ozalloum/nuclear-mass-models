# Nuclear-mass models

**How informative is agreement among nuclear-mass models? Chronology-respecting tests of error coverage and shell proximity**

This repository provides the code and data for testing how closely disagreement between FRDM2012, HFB-27, DZ31 and WS4 tracks errors in predicted nuclear masses.

[Download the code and data from release v1.2.1](https://github.com/ozalloum/nuclear-mass-models/releases/tag/v1.2.1) · [Reproduction instructions](REPRODUCE.md) · [Calcium data provenance](GSM_PROTOCOL_AMENDMENT.txt)

## Study design

The AME2012–2016 transition defines the development sample. The AME2016–2020 transition tests the frozen selection and scoring rules. The primary confirmation cohort contains 51 nuclei with experimental uncertainty below 100 keV. The broad cohort includes 20 additional nuclei.

| Confirmation cohort | Nuclei | Spearman ρ | Nuclei away from shell closures | ρ away from shell closures |
| --- | ---: | ---: | ---: | ---: |
| Primary | 51 | 0.265 | 42 | 0.161 |
| Broad | 71 | 0.329 | 52 | 0.155 |

The cohorts overlap and cover nuclei close to previously measured masses. The correlations describe error ranking. Interval coverage is evaluated separately.

## Reproduce the results

Extract the named code and data ZIP from the release. In a fresh Python environment, run

```bash
cd public_release
python -m pip install -r requirements.txt
python reproduce_review_package.py --verify-only
python reproduce_review_package.py --output ../mass-results
```

Choose an unused output directory. The analysis runs offline after installation.

## Repository contents

- [Frozen protocol](frozen_protocol/) and [development configuration](stage2a_development/) record the prespecified decisions.
- [Data](data/), [code](code/) and [tables](tables/) contain the original baseline analysis.
- [Digitized calcium values](Li2020_Fig2b_GSM_digitized.csv) accompany the source documentation.
- The named release ZIP includes the full baseline, model checks, shell-exclusion analysis, regression estimates and scripts to regenerate the figures.

The calcium comparison uses estimates reconstructed from the plotted curves of Li et al. The two core series are kept separate. The ±0.10 MeV variation tests sensitivity to extraction error.
