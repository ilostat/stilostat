# Quick start

This short tour introduces the main Stata commands without any additional software.

## 1. Download observations

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA CHE) ///
    timefrom(2020) ///
    type(both) clear

count
list in 1/8
```

`type(both)` keeps dimension codes and their labels in the response.

## 2. Select countries and sexes

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA DEU CHE) ///
    sex(SEX_M SEX_F) ///
    timefrom(2020) ///
    type(both) clear

count
tab ref_area
tab sex
```

Options with multiple codes use **space-separated values**. Classification codes and dimensions depend on the selected indicator.

## 3. Discover what is available

```stata
ilostat toc, by(indicator) indicator(EMP_TEMP) freq(Q) clear
list in 1/10
```

Use `by(ref_area)` to browse the reference-area catalogue.

## 4. Retrieve dataset metadata

```stata
ilostat metadata EMP_TEMP_SEX_AGE_NB_A, clear
```

This returns a **catalogue metadata summary**, not the full dataset-specific JSON metadata. See [metadata](metadata.md).

## 5. Examine codes before filtering

```stata
ilostat datasetdic EMP_TEMP_SEX_AGE_NB_A, ///
    var(classif1) clear

list code label in 1/20
```

The result gives codes present for this dataset. Use those exact codes with `classif1()` in a subsequent data request.

## 6. Inspect data provenance

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ref_area(FRA) clear
ilostat dimensions
ilostat info
```

`ilostat info` reports the request and retrieval timestamp stored in the loaded dataset. The dataset's *source update* is available separately through [metadata](metadata.md).

**Continue:** [Data retrieval](data-access.md) · [Filters and labels](filtering.md) · [Command reference](reference.md)
