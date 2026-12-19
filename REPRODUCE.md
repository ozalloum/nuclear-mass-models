# Reproduce the nuclear-mass analysis

## Reproduce the baseline

Use a fresh copy of the [main branch](https://github.com/ozalloum/nuclear-mass-models/tree/main). From the repository root, run

```bash
python -m pip install -r requirements.txt
python code/reproduce_repository.py
```

The script regenerates the baseline figures and runs ten checks against the archived results. Look for `PASS` in the terminal. To run the checks alone, use `python code/verify_repository.py`.

## Reproduce the extended analysis

For a copy of `JPhysG_106072_Code_Data_v1.2.1.zip`, use the following workflow. The named archive has its own directory structure and includes the shell-exclusion analysis, chain bootstrap and regression estimates. GitHub’s automatic source archives preserve the original tag snapshot.

Check the ZIP against its accompanying SHA-256 file. On Linux, run `sha256sum -c JPhysG_106072_Code_Data_v1.2.1.zip.sha256`. In Windows PowerShell, run `Get-FileHash .\JPhysG_106072_Code_Data_v1.2.1.zip -Algorithm SHA256` and compare the result with the checksum.

Extract the ZIP and run these commands in a fresh Python environment. The tested version was Python 3.12.16.

```bash
cd public_release
python -m pip install -r requirements.txt
python reproduce_review_package.py --verify-only
python reproduce_review_package.py --output ../mass-results
```

Each run needs a new output directory.

- `mass-results/baseline/REPRODUCTION_RESULT.json` records 11 steps, 44 numerical CSV comparisons and checks of 19 frozen files.
- `mass-results/confirmation/confirmation_results.json` contains the shell-exclusion correlations, 95% chain-bootstrap intervals, coverage and HC3 regression results.
- `mass-results/confirmation/` also contains the regenerated spread–error and calcium plots.

The default run checks the archived DZ31 output. Add `--compile-dz31` for a fresh build with GNU Fortran. Repeating the calcium extraction requires the original source papers.

[Release v1.2.1](https://github.com/ozalloum/nuclear-mass-models/releases/tag/v1.2.1)
