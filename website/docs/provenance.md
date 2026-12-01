# Dimensions and provenance

After downloading a dataset, `ilostat dimensions` and `ilostat info` help document its structure and origin.

## Inspect available dimensions

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA) type(both) clear

ilostat dimensions
```

The command checks which supported dimension columns are **actually present** in memory, rather than inferring them from the dataset name.

## Inspect request provenance

```stata
ilostat info
```

For data loaded with `ilostat get`, this displays available values such as:

| Field | Meaning |
| --- | --- |
| `id` | Requested ILOSTAT dataset identifier. |
| `segment` | `indicator` or `ref_area`. |
| `type` | Requested code / label representation. |
| `format` | Transfer format (`dta` or `csv`). |
| `lang` | Retrieval language recorded by the client. |
| `retrieved` | Client retrieval date/time. |
| `version` | Version of the Stata client that performed retrieval. |
| `url` | API request URL. |

These values are saved as **Stata dataset characteristics** (`char _dta[...]`) and normally survive `save` and `use`:

```stata
save "ilostat_fra.dta", replace
clear
use "ilostat_fra.dta", clear
ilostat info
```

You can also inspect raw characteristics:

```stata
char list _dta[]
```

## About `last_update`

The source's update timestamp is **not** automatically captured from the HTTP response and should not be inferred from `retrieved`. To inspect catalogue update information, run:

```stata
ilostat metadata EMP_TEMP_SEX_AGE_NB_A, clear
```

This replaces the dataset in memory; save your analysis data first if needed.

**Next:** [Dataset metadata](metadata.md) · [Reference](reference.md)
