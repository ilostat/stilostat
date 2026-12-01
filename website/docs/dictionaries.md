# Classification dictionaries

`ilostat` supports two complementary dictionary operations: **general ILOSTAT dictionaries** and **codes available for a particular dataset**.

## General dictionary: `ilostat dic`

Use a dictionary name such as `sex`, `source` or `ref_area`:

```stata
ilostat dic sex, lang(en) clear
list in 1/10
```

For a translated reference-area dictionary:

```stata
ilostat dic ref_area, lang(es) clear
```

The general dictionary is not restricted to one dataset. `lang()` supports `en`, `fr` and `es`.

## Dataset-specific dictionary: `ilostat datasetdic`

The dataset-specific command retrieves **only the codes that occur in the chosen dataset**:

```stata
ilostat datasetdic EMP_TEMP_SEX_AGE_NB_A, ///
    var(sex) clear

list code label
```

Choose a classification variable to discover valid age codes:

```stata
ilostat datasetdic EMP_TEMP_SEX_AGE_NB_A, ///
    var(classif1) clear

list code label in 1/30
```

The response contains `code` and `label` and may include `label_short` when available.

## Search codes within a dataset dictionary

```stata
ilostat datasetdic EMP_TEMP_SEX_AGE_NB_A, ///
    var(sex) code(SEX_F) match(exact) clear
```

| Option | Meaning |
| --- | --- |
| `var()` | Required dictionary dimension, e.g. `sex` or `classif1`. |
| `code()` | Code value or pattern to search. |
| `match(contains)` | Default: search codes containing the pattern. |
| `match(exact)` | Require the exact code. |
| `lang(en|fr|es)` | Label language. |
| `by(indicator|ref_area)` | Dataset segment; otherwise auto-detected. |
| `clear` | Replace data in memory. |

Reference-area datasets can also be inspected:

```stata
ilostat datasetdic FRA_A, var(indicator) lang(fr) clear
```

!!! tip "Practical workflow"
    Run `datasetdic` to find the exact classification codes, then run `ilostat get` with those codes in `sex()`, `classif1()` or `classif2()`.

**Next:** [Filters and labels](filtering.md) · [Command reference](reference.md)
