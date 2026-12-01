# Reproducible Stata examples

These examples use the v1.0.x command interface. Save any existing work before using `clear`.

## Example 1 — France and Switzerland since 2020

```stata
ssc install ilostat

ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA CHE) timefrom(2020) ///
    type(both) clear

count
describe
list in 1/12
```

## Example 2 — Three countries and two sexes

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

## Example 3 — Two age groups: discover codes first

```stata
* Step A: inspect classifications available in this dataset
ilostat datasetdic EMP_TEMP_SEX_AGE_NB_A, ///
    var(classif1) clear

list code label in 1/30
```

Choose two exact codes from the output and use them in this template:

```stata
* Step B: replace AGE_CODE_1 and AGE_CODE_2 with valid codes
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA DEU CHE) ///
    sex(SEX_M SEX_F) ///
    classif1(AGE_CODE_1 AGE_CODE_2) ///
    timefrom(2020) type(both) clear
```

The second command intentionally contains placeholders because age classifications differ across ILOSTAT datasets.

## Example 4 — Find quarterly employment datasets

```stata
ilostat toc, by(indicator) indicator(EMP_TEMP) freq(Q) clear
count
list in 1/20
```

## Example 5 — Reference-area view

```stata
ilostat get FRA_A, ///
    indicator(EMP_TEMP_SEX_AGE_NB) ///
    timefrom(2020) clear

count
describe
```

## Example 6 — Save analysis data and provenance

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA) timefrom(2020) clear

ilostat info
save "ilostat_employment_france.dta", replace

clear
use "ilostat_employment_france.dta", clear
ilostat info
```

## Example 7 — Use a translated catalogue

```stata
ilostat toc, by(indicator) lang(fr) clear
list in 1/15
```

A separate [quick-start do-file](https://github.com/ilostat/stilostat/blob/main/examples/ilostat_quickstart.do) is available in the repository. Its filename was aligned with the SSC example to avoid collisions.

**Next:** [Full command reference](reference.md) · [Troubleshooting](troubleshooting.md)
