# Filters and labels

The `ilostat get` command accepts dimension-code filters and optional label searches. Most code filters are sent to the API; label matching is performed after downloading labelled data.

## Multiple reference areas and sexes

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA CHE DEU) ///
    sex(SEX_M SEX_F) ///
    timefrom(2020) ///
    type(both) clear
```

Separate multiple codes with spaces. The Gateway applies its **partial-matching semantics** to code filters, so a short prefix can match more values than expected. Prefer complete dimension codes when possible.

## Age groups and classifications

The exact codes in `classif1` and `classif2` vary by dataset. **First inspect them:**

```stata
ilostat datasetdic EMP_TEMP_SEX_AGE_NB_A, ///
    var(classif1) clear

list code label in 1/30
```

Then choose two exact codes returned by the dictionary. Replace `FIRST_AGE_CODE` and `SECOND_AGE_CODE` below:

```stata
* Template: replace both placeholders with real codes from datasetdic
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA CHE DEU) ///
    sex(SEX_M SEX_F) ///
    classif1(FIRST_AGE_CODE SECOND_AGE_CODE) ///
    timefrom(2020) type(both) clear
```

!!! warning "Illustrative placeholders"
    The last example is a **template**, not a directly executable command until you substitute valid dataset-specific age codes. The same principle applies to `classif2()`.

## Label-based filtering

Label filters support quoted phrases, including commas **inside** quotes. They are applied locally after downloading the data with labels:

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area_label("France", "Tanzania, United Republic of") ///
    type(both) clear
```

Available label filters are:

- `ref_area_label()` — reference-area label
- `sex_label()` — sex label
- `classif1_label()` and `classif2_label()` — classification labels
- `indicator_label()` — indicator label

Text comparison is case-insensitive substring matching. Multiple values within a label option are alternatives; several label options constrain the result together. Code filtering is preferable for precise, repeatable requests.

## Code filtering versus label filtering

| Approach | Applied | Good for |
| --- | --- | --- |
| `ref_area()`, `sex()`, `classif1()`, `classif2()`, `indicator()` | API request | Predictable reproducible retrieval with codes. |
| `*_label()` | Locally after downloading labelled data | Finding values by descriptive text when codes are not yet known. |

## Filter by time

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA) timefrom(2015) timeto(2024) clear
```

Use valid four-digit years. For dataset discovery by year or frequency, begin with the [catalogue](catalogues.md).

**Next:** [Dataset dictionaries](dictionaries.md) · [Examples](examples.md)
