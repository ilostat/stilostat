# Troubleshooting

Most data retrieval errors fall into two categories: Stata cannot reach the server, or the server returns data that do not match the requested parameters.

## `r(603)` — File could not be opened

This is a Stata file-access error. In an institutional environment it **may** indicate an HTTP proxy, firewall, TLS or DNS problem, but it can also involve writing the destination file.

1. Confirm that you can open `https://rplumber.ilo.org/` in a browser on the same machine.
2. Test a small remote file in Stata:

    ```stata
    tempfile connectivity_test
    copy "https://raw.githubusercontent.com/ilostat/stilostat/main/stata.toc" ///
        "`connectivity_test'", replace
    ```

3. If needed, ask your IT team for the Stata-compatible proxy settings. On supported Stata installations, try automatic initialization:

    ```stata
    set httpproxy on, init
    ```

4. Repeat a small ILOSTAT query:

    ```stata
    ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
        ref_area(FRA) timefrom(2020) clear
    ```

If GitHub is reachable but the Gateway is not, investigate access specifically to `rplumber.ilo.org`. Avoid posting proxy passwords, authentication headers or private URLs publicly.

See also [StataCorp's proxy setup guidance](https://www.stata.com/support/faqs/web/using-stata-with-proxy-server/).

## `r(198)` — Invalid syntax

Verify the dataset identifier, commas, parentheses and supported option names. For example, use `classif1()` rather than an API-only parameter that is not exposed by this release. See the [command reference](reference.md).

## Error after successful HTTP retrieval

A file may download successfully but fail to load as a Stata dataset if the API returned an error body or an unexpected format. Inspect the full Stata output and consider trying the same request as a normal URL in a browser. API errors are not necessarily Stata syntax errors.

## API returns “Unsupported format: .dta\"”

The sequence `%22` is an encoded double quotation mark. If a client sends `format=.dta%22`, the server may decode this as `.dta"` and reject it. Compare the exact URL used by the Stata client with the Gateway's HTTP access logs to determine where the quote was introduced. A compatibility normalization on the Gateway is a separate server-side measure.

## Inspect the actual Stata command

For a difficult issue, tracing can help identify the final URL created by macro expansion:

```stata
set more off
set trace on
set traceexpand on
capture noisily ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA) timefrom(2020) clear
set trace off
```

Trace output can include query values; inspect it before posting it in an issue.

## Cannot overwrite data in memory

The `clear` option permits replacing the current dataset. Save unsaved work before running a command that changes the data in memory.

## Compare versions

```stata
which ilostat
```

The SSC version and GitHub `main` version may differ. GitHub website updates are **not** package updates, and the GitHub repository does not update the SSC archive automatically.

## Report a reproducible problem

Open a [GitHub issue](https://github.com/ilostat/stilostat/issues) with the Stata version, installed `ilostat` version, command, return code and relevant non-sensitive output. Avoid including credentials or personal data.
