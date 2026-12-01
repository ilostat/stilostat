# Retrieve datasets

`ilostat get` downloads a statistical dataset from the ILOSTAT API and opens the result in Stata.

## Indicator-based datasets

Use an indicator identifier, for example:

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA) timefrom(2020) clear
```

The identifier includes its frequency suffix: `_A` (annual), `_Q` (quarterly), or `_M` (monthly) where available.

## Reference-area datasets

Country-frequency identifiers such as `FRA_A` are automatically routed to the `/data/ref_area` segment:

```stata
ilostat get FRA_A, ///
    indicator(EMP_TEMP_SEX_AGE_NB) timefrom(2020) clear
```

You may force a route with `by(indicator)` or `by(ref_area)` if needed:

```stata
ilostat get FRA_A, by(ref_area) clear
```

For other dataset identifiers, `by(indicator)` is the default.

## Set the transfer format

=== "Native Stata (default)"

    ```stata
    ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
        ref_area(FRA) format(dta) clear
    ```

    Native `.dta` avoids a CSV import step and preserves Stata-friendly data types.

=== "CSV"

    ```stata
    ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
        ref_area(FRA) format(csv) clear
    ```

    CSV is downloaded and then imported into Stata. Stata may normalize field names when importing.

## Choose codes or labels

| Option | Result |
| --- | --- |
| `type(code)` | Codes only (default). |
| `type(label)` | Labels. |
| `type(both)` | Codes and companion labels together. |

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA) timefrom(2020) type(both) clear
```

The choice affects returned columns. Always inspect `describe` before using a column name in analysis.

## Time filters

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA) timefrom(2020) timeto(2024) clear
```

Both options take four-digit calendar years. These are API time filters; the returned time strings remain as provided by the ILOSTAT dataset.

## Notes on large datasets

ILOSTAT datasets can be large. Restrict country, classification and time dimensions when possible, and save data to your own project after retrieval:

```stata
ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA) timefrom(2020) clear
save "employment_france.dta", replace
```

The Stata package does **not** maintain a persistent local cache. Repeating a `get` command makes a new API request.

**Next:** [Filtering](filtering.md) · [Example workflows](examples.md)
