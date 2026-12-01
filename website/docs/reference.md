# Command reference

This page summarizes the **Stata v1.0.x interface**. For help installed with the program, run `help ilostat` in Stata. Square brackets indicate optional arguments; they should not be typed literally.

## `ilostat get`

```stata
ilostat get dataset_id, [by(indicator|ref_area) ///
    indicator(codes) ref_area(codes) sex(codes) ///
    classif1(codes) classif2(codes) ///
    ref_area_label(quoted_labels) sex_label(quoted_labels) ///
    classif1_label(quoted_labels) classif2_label(quoted_labels) ///
    indicator_label(quoted_labels) ///
    timefrom(yyyy) timeto(yyyy) ///
    type(code|label|both) format(dta|csv) clear]
```

Downloads data using the `/data/indicator` or `/data/ref_area` ILOSTAT API endpoint. Reference-area IDs such as `FRA_A` are auto-detected; `by()` overrides the selected segment.

- `ref_area()`, `indicator()`, `sex()`, `classif1()`, `classif2()` accept space-separated codes. The API may apply partial matching.
- `*_label()` filters compare case-insensitive label text locally, after labelled data are retrieved. Quoted values can contain commas.
- `timefrom()` and `timeto()` require four-digit years.
- `type()` defaults to `code`; `format()` defaults to `dta`.
- `clear` allows the existing dataset to be replaced.

## `ilostat toc`

```stata
ilostat toc, [by(indicator|ref_area) lang(en|fr|es) ///
    indicator(text) ref_area(text) label(text) freq(code) ///
    subject(text) classification(text) clear]
```

Returns one of the dataset catalogues and supports local text filtering. The default is the indicator catalogue in English; `freq()` is exact, while other text filters are case-insensitive substrings.

## `ilostat metadata`

```stata
ilostat metadata dataset_id, ///
    [by(indicator|ref_area) lang(en|fr|es) clear]
```

Returns the matching table-of-contents entry, **not** full JSON metadata.

## `ilostat dic`

```stata
ilostat dic dictionary_name, [lang(en|fr|es) clear]
```

Returns a general ILOSTAT dictionary as a Stata dataset.

## `ilostat datasetdic`

```stata
ilostat datasetdic dataset_id, var(dimension) ///
    [by(indicator|ref_area) lang(en|fr|es) ///
     code(pattern) match(contains|exact) clear]
```

Returns a dataset-specific code list. `var()` is required; the default match type is `contains`.

## `ilostat dimensions`

```stata
ilostat dimensions
```

Reports supported dimension variables present in the currently loaded dataset.

## `ilostat info`

```stata
ilostat info
```

Shows dataset characteristics attached by `ilostat get`: dataset ID, segment, type, language, transfer format, retrieval timestamp, package version and request URL.

## Language support and format scope

| Operation | Language support | Format |
| --- | --- | --- |
| `get` | Code and label views using `type()` | Native `.dta` (default) or CSV |
| `toc` | `lang(en|fr|es)` | Native Stata dataset |
| `metadata` | `lang(en|fr|es)` | Native Stata dataset |
| `dic` | `lang(en|fr|es)` | Native Stata dataset |
| `datasetdic` | `lang(en|fr|es)` | Native Stata dataset |

The `get` command does not currently expose a `lang()` option in this release. This website deliberately documents implemented Stata options rather than the larger set of parameters offered by the underlying API.

See also: [GitHub source](https://github.com/ilostat/stilostat/blob/main/ilostat.ado) · [ILOSTAT API](https://rplumber.ilo.org/)
