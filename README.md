# ILOSTAT for Stata (`ilostat`)

**Download ILOSTAT labour statistics and metadata directly into Stata.**

`ilostat` is a community-contributed Stata package maintained by David Bescond, International Labour Organization (ILO), Department of Statistics. It retrieves statistics and metadata through the ILOSTAT API, with native Stata `.dta` data transfer by default.

[**Official SSC catalogue entry**](https://ideas.repec.org/c/boc/bocode/s460053.html) Â· [**GitHub source code**](https://github.com/ilostat/stilostat) Â· [**Report an issue**](https://github.com/ilostat/stilostat/issues) Â· [**ILOSTAT**](https://ilostat.ilo.org/)

## Install

In Stata 16 or later:

```stata
ssc install ilostat
help ilostat
```

To reinstall from SSC after an update:

```stata
ssc install ilostat, replace
```

Alternatively, install the fixed GitHub v1.0.1 release:

```stata
net install ilostat, from("https://raw.githubusercontent.com/ilostat/stilostat/v1.0.1/") replace
```

**Requirements:** Stata 16 or newer and an internet connection. No R, Python, curl or PowerShell installation is needed. The package has been tested with Stata/MP 19; compatibility with earlier supported Stata releases has not been independently verified on every edition.

## Quick start

### Download a dataset for France

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ref_area(FRA) timefrom(2020) clear
count
describe
```

### Filter several countries and two sexes

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA DEU CHE) ///
    sex(SEX_M SEX_F) ///
    timefrom(2020) ///
    type(both) clear

count
```

The API accepts space-separated code filters. `type(both)` retrieves codes and labels together. Available dimensions and classification codes depend on the dataset.

### Discover available datasets

```stata
ilostat toc, by(indicator) lang(en) clear
```

To inspect reference-area datasets:

```stata
ilostat toc, by(ref_area) lang(en) clear
```

### Inspect metadata

```stata
ilostat metadata EMP_TEMP_SEX_AGE_NB_A
```

### Inspect a dictionary

```stata
ilostat dic sex, lang(en)
```

### Inspect a dataset-specific classification

```stata
ilostat datasetdic EMP_TEMP_SEX_AGE_NB_A, var(sex) clear
list code label
```

### Retrieve a reference-area dataset

```stata
ilostat get FRA_A, clear
```

The package automatically routes reference-area/frequency identifiers such as `FRA_A` to the appropriate API segment.

## Main commands

| Command | Purpose |
| --- | --- |
| `ilostat get` | Download data, with optional country, sex, classification and time filters. |
| `ilostat toc` | Browse indicator or reference-area catalogues. |
| `ilostat metadata` | Show catalogue metadata for a dataset. |
| `ilostat dic` | Retrieve a classification dictionary. |
| `ilostat datasetdic` | Retrieve classification values occurring in a dataset. |
| `ilostat dimensions` | Inspect dimensions in the currently loaded dataset. |
| `ilostat info` | Inspect provenance of the currently loaded dataset. |

For details and additional options, run `help ilostat` within Stata. Other installed help entries cover metadata, catalogues, dataset dictionaries and provenance.

## How it works

- Communicates with the [ILOSTAT API](https://rplumber.ilo.org/).
- Downloads native Stata data by default; no persistent local cache is maintained by this client.
- Supports code and multilingual label workflows.
- Identifies requests using `channel=ilostat-stata` for API usage monitoring.
- The API and internet connectivity must be available when downloading data.

## Citation

Bescond, David (2026). **ILOSTAT: Stata module to Access ILOSTAT statistics and metadata.** Statistical Software Components, S460053, Boston College Department of Economics.

RePEc handle: `RePEc:boc:bocode:s460053`.

[Official citation and archive record](https://ideas.repec.org/c/boc/bocode/s460053.html). See `CITATION.cff` for repository citation metadata.

## Support and development

Report bugs, suggest improvements or describe network/proxy problems in [GitHub Issues](https://github.com/ilostat/stilostat/issues). Include the Stata version, the command executed, and the exact Stata error code. Do not post proxy passwords or other credentials.

Development repository: https://github.com/ilostat/stilostat

## License

**Verify against the repository `LICENSE` before publishing:** the project has been prepared under the BSD 2-Clause License. The SSC/RePEc catalogue currently displays MIT; this discrepancy should be corrected with the archive maintainer once the definitive repository license has been confirmed.

The software licence is distinct from the licensing conditions that apply to ILOSTAT data and metadata.

