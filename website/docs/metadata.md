# Dataset metadata

`ilostat metadata` returns a single matching **table-of-contents record** for the specified ILOSTAT dataset. It can provide descriptive fields and the source's reported `last_update`, when available in the catalogue.

## Indicator metadata

```stata
ilostat metadata EMP_TEMP_SEX_AGE_NB_A, clear
```

The result is displayed and left in memory as a Stata dataset.

## Reference-area metadata

```stata
ilostat metadata FRA_A, lang(fr) clear
```

Country-frequency IDs such as `FRA_A` are routed automatically; you can also specify `by(ref_area)`.

## Language and segment

```stata
ilostat metadata EMP_TEMP_SEX_AGE_NB_A, ///
    by(indicator) lang(es) clear
```

- `lang(en|fr|es)` controls metadata labels; English is the default.
- `by(indicator|ref_area)` selects the source catalogue.
- `clear` permits replacement of the current dataset.

!!! important "Scope of the metadata command"
    This command retrieves **catalogue-level metadata only**. It does not return the complete dataset-specific JSON metadata and does not attach a guaranteed source `last_update` to a dataset previously loaded with `ilostat get`.

## Source update vs retrieval timestamp

A catalogue's `last_update` field describes a **source update**. By contrast, `ilostat info` shows when your Stata client **retrieved** the dataset. These are different concepts and should not be confused in research provenance.

To retrieve both kinds of information, use the metadata command for the source update and `ilostat info` immediately after `ilostat get` for retrieval details.

**Next:** [Dimensions and provenance](provenance.md) · [Dataset catalogues](catalogues.md)
