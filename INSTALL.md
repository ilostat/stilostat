# Apply licensing patch

These are **replacement text files only**. Do not overwrite `ilostat.ado` or other working help files.

1. Copy `LICENSE`, `README.md`, `ATTRIBUTION.md`, `CITATION.cff`, `ilostat.sthlp`, and `ilostat.pkg` into `H:\_Sys\packages\stilostat` after reviewing the diff.
2. Obtain ILO confirmation of the proposed institutional copyright and funding attribution before final publication.
3. In PowerShell, run:

```powershell
cd H:\_Sys\packages\stilostat
git diff --check
git diff -- LICENSE README.md ATTRIBUTION.md CITATION.cff ilostat.sthlp ilostat.pkg
git add LICENSE README.md ATTRIBUTION.md CITATION.cff ilostat.sthlp ilostat.pkg
git diff --cached --check
git diff --cached --stat
git commit -m "docs: align stilostat licensing with BSD-2-Clause"
```

4. After institutional approval and push, test a fresh `net install` from GitHub and verify that the installed license file is present.

The `ilostat.pkg` manifest includes the six existing ado/help files plus `LICENSE`; check that all exist in the root before publishing.
