# Nuclear-mass models · v1.2.1

[Analysis code](https://github.com/ozalloum/nuclear-mass-models/tree/main/code) · [Data](https://github.com/ozalloum/nuclear-mass-models/tree/main/data) · [Results tables](https://github.com/ozalloum/nuclear-mass-models/tree/main/tables) · [Frozen protocol](https://github.com/ozalloum/nuclear-mass-models/tree/main/frozen_protocol)

The baseline compares FRDM2012, HFB-27, DZ31 and WS4. The primary confirmation cohort contains 51 nuclei with experimental uncertainties below 100 keV. The broader cohort includes 20 additional nuclei.

## Reproduce the baseline

Use a fresh copy of the [main branch](https://github.com/ozalloum/nuclear-mass-models/tree/main). From the repository root, run

```bash
python -m pip install -r requirements.txt
python code/reproduce_repository.py
```

The script regenerates the baseline figures and runs ten checks against the archived results. Look for `PASS` in the terminal. To run the checks alone, use `python code/verify_repository.py`.

The [calcium values](https://github.com/ozalloum/nuclear-mass-models/blob/main/Li2020_Fig2b_GSM_digitized.csv) were digitized from Li et al. The [protocol amendment](https://github.com/ozalloum/nuclear-mass-models/blob/main/GSM_PROTOCOL_AMENDMENT.txt) describes the extraction and its limitations.

GitHub’s automatic source archives preserve the original tag snapshot.
