# Installation

Install the Stata package from the official [Statistical Software Components (SSC) archive](https://ideas.repec.org/c/boc/bocode/s460053.html) or the project's [GitHub repository](https://github.com/ilostat/stilostat).

## Requirements

- **Stata 16 or newer.** The release has been tested with Stata/MP 19; other supported versions have not all been tested independently.
- An internet connection with access to `https://rplumber.ilo.org`.
- No R, Python, curl, PowerShell or external Stata package dependency for normal use.

## Install from SSC (recommended)

In Stata's Command window:

```stata
ssc install ilostat
which ilostat
help ilostat
```

To refresh an existing SSC installation:

```stata
ssc install ilostat, replace
discard
which ilostat
```

!!! note "SSC and GitHub are separate release channels"
    The [SSC catalogue](https://ideas.repec.org/c/boc/bocode/s460053.html) is authoritative for the SSC distribution. This website covers GitHub source v1.0.1. A push to GitHub does **not** automatically update SSC. `which ilostat` displays the version installed on your computer.

## Install from GitHub

To test the current GitHub `main` branch:

```stata
net install ilostat, ///
    from("https://raw.githubusercontent.com/ilostat/stilostat/main/") replace

discard
which ilostat
```

For a *fixed release*, use a tag only once that tag has been published. For example, the previously published v1.0.0 tag is:

```stata
net install ilostat, ///
    from("https://raw.githubusercontent.com/ilostat/stilostat/v1.0.0/") replace
```

Do not assume that a `v1.0.1` tag exists until you have created it on GitHub.

## First download

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA) timefrom(2020) clear

count
describe
```

The `clear` option allows the command to replace the current dataset in memory. Save any unsaved work first.

## Using the help files

```stata
help ilostat
help ilostat_toc
help ilostat_metadata
help ilostat_datasetdic
help ilostat_info
```

Help files are part of the package distribution; the [command reference](reference.md) summarizes their syntax online.

**Next:** [Quick start](quickstart.md) · [Troubleshooting](troubleshooting.md)
