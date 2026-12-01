<div class="ilostat-hero">
  <span class="ilostat-kicker">ILOSTAT · Stata client</span>
  <h1>Labour statistics, directly in Stata.</h1>
  <p>Download official ILOSTAT data, discover available series and explore metadata and classifications—without leaving your Stata workflow.</p>
  <div class="ilostat-actions">
    <a class="ilostat-button ilostat-button--primary" href="getting-started/">Get started</a>
    <a class="ilostat-button ilostat-button--ghost" href="quickstart/">Explore examples</a>
    <a class="ilostat-button ilostat-button--ghost" href="https://github.com/ilostat/stilostat">Source on GitHub</a>
  </div>
</div>

<div class="ilostat-eyebrow">Open access · Reproducible workflows</div>

`ilostat` is a community-contributed Stata package by David Bescond, International Labour Organization (ILO), Department of Statistics. It retrieves ILOSTAT statistics in **native Stata `.dta` format by default** and provides access to metadata, dictionaries and dataset catalogues.

## Install and retrieve

```stata
ssc install ilostat

ilostat get EMP_TEMP_SEX_AGE_NB_A, ///
    ref_area(FRA CHE) ///
    sex(SEX_M SEX_F) ///
    timefrom(2020) ///
    type(both) clear

count
describe
```

!!! info "Version and distribution"
    These pages describe the **v1.0.1 GitHub source**. The SSC archive is maintained separately and may carry an earlier version until the maintainer publishes an update. Use `which ilostat` in Stata to inspect your installed version. See [installation](getting-started.md).

## Everything you need to work with ILOSTAT

<div class="ilostat-feature-grid">
  <a class="ilostat-feature-card" href="data-access/"><span class="ilostat-feature-icon">▤</span><strong>Data retrieval</strong><span>Indicator or country-based datasets, annual, quarterly and monthly series.</span></a>
  <a class="ilostat-feature-card" href="filtering/"><span class="ilostat-feature-icon">⌕</span><strong>Flexible filtering</strong><span>Choose reference areas, sex, classifications, sources and time periods.</span></a>
  <a class="ilostat-feature-card" href="catalogues/"><span class="ilostat-feature-icon">≡</span><strong>Dataset discovery</strong><span>Search multilingual indicator and reference-area catalogues.</span></a>
  <a class="ilostat-feature-card" href="dictionaries/"><span class="ilostat-feature-icon">≣</span><strong>Code dictionaries</strong><span>Inspect classifications globally or within a selected dataset.</span></a>
  <a class="ilostat-feature-card" href="metadata/"><span class="ilostat-feature-icon">ⓘ</span><strong>Dataset metadata</strong><span>Look up catalogue descriptions and the reported source update.</span></a>
  <a class="ilostat-feature-card" href="provenance/"><span class="ilostat-feature-icon">↗</span><strong>Provenance</strong><span>Inspect request details stored with the downloaded Stata dataset.</span></a>
</div>

## Designed for reproducible analysis

- **Stata-native:** `.dta` transfer is the default; CSV is optional.
- **Minimal setup:** Stata 16 or newer and an internet connection. No Python, R, curl or PowerShell runtime is required to use the Stata package.
- **Multilingual discovery:** catalogue and dictionary labels in English, French and Spanish.
- **Transparent retrieval:** ILOSTAT requests identify the Stata client using `channel=ilostat-stata`; no persistent local cache is created by this package.

<div class="ilostat-links">
  <strong>ILOSTAT ecosystem</strong>
  <a href="https://ilostat.ilo.org/">ILOSTAT database</a>
  <a href="https://ilostat.github.io/Rilostat/">Rilostat (R)</a>
  <a href="https://ilostat.github.io/pyilostat/">pyilostat (Python)</a>
  <a href="https://ideas.repec.org/c/boc/bocode/s460053.html">Official SSC entry</a>
</div>
