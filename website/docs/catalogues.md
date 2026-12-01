# Dataset catalogues

`ilostat toc` retrieves ILOSTAT tables of contents as a Stata dataset. Use it to find supported dataset identifiers and explore labels before downloading observations.

## Indicator catalogue

```stata
ilostat toc, by(indicator) lang(en) clear
count
list in 1/10
```

The default is `by(indicator)`, so this is equivalent to `ilostat toc, clear`.

## Search by indicator prefix and frequency

```stata
ilostat toc, indicator(EMP_TEMP) freq(Q) clear
count
list in 1/10
```

The `indicator()` criterion searches the code field as a case-insensitive substring; `freq()` is an exact match where the field exists.

## Reference-area catalogue

```stata
ilostat toc, by(ref_area) lang(fr) clear
```

To look for France in the annual reference-area datasets:

```stata
ilostat toc, by(ref_area) ref_area(FRA) freq(A) clear
```

## Search descriptive labels

```stata
ilostat toc, by(indicator) label(unemployment) clear
```

The option `label()` searches the label field appropriate to the selected catalogue (`indicator_label` or `ref_area_label`). Other available search options include `subject()`, `classification()`, `indicator()` and `ref_area()`.

!!! note "Catalogue schema"
    The two catalogues may have different columns. A search requiring a field missing from the selected catalogue produces an error; examine `describe` after a successful retrieval.

## Languages

```stata
ilostat toc, lang(en) clear
ilostat toc, lang(fr) clear
ilostat toc, lang(es) clear
```

The values `en`, `fr` and `es` select English, French and Spanish metadata labels. The catalogue itself replaces data in memory; use `clear` when an unsaved dataset is open.

**Next:** [Metadata](metadata.md) · [Reference](reference.md)
