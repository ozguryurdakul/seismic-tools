# Release Notes — Response Spectrum Calculator (ResponseSpectrumGUI)

## v2.2 — 2026-12-15

Web application: <https://ozguryurdakul.github.io/seismic-tools/responsespectrum.html>
Licence: MIT · © 2026 University of Pardubice

### New
- **Help button** in the header, with links to the User Guide and the Technical Documentation, how to cite them, and the example data with the time step of each record.
- **Documentation** (PDF, repository root): [User Guide](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_UserGuide.pdf), [Technical Documentation](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_TechnicalDocumentation.pdf) and [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_VerificationReport.pdf); also [README](https://github.com/ozguryurdakul/seismic-tools/blob/main/README.md) and [citation metadata](https://github.com/ozguryurdakul/seismic-tools/blob/main/CITATION_ResponseSpectrum.cff).
- **Test suite** (kept with the source, available from the author on request): file reading, user input, computation, export, numerical benchmarks and an end-to-end browser test.
- **Automatic time step and units**: read from the file header (AFAD `.asc`, PEER NGA `.AT2`, `DT = …` lines) or computed from a time column. A message below the dt field shows where the value came from:
  - green: read from the header or computed from a time column;
  - amber: default value, please check it;
  - red: non-uniform time column.
- **File formats**: comma CSV, semicolon CSV with decimal commas, PEER `.AT2` with several values per line; numeric header lines are ignored.
- **mm/s²** added as an input unit.
- **2D (same file)**: two acceleration columns of one file can be loaded as an E-W and an N-S record. A time column is never offered as an acceleration column.
- **All 3 methods** export now writes all nine result columns (PSa, PSv and Sd for each method).

### Changed
- Default period range starts at **T = 0.01 s**, the same as the MATLAB version (0.01–4 s, 2000 periods, logarithmic).
- **2D with "All 3 methods"** uses Newmark-β, the same as the MATLAB version, and the status line says so.
- **2D record pairing**: when several E-W/N-S records are loaded, the tool asks which pair to use instead of choosing one itself.
- **Axis limits** change only the view; results are no longer recomputed.
- **CSV export** writes 10 significant digits, instead of 6 decimals.
- Acknowledgement now includes project No. **TQ05000005**; the footer reads **© 2026 University of Pardubice · MIT License** (previously CC BY-NC-SA 4.0).

### Fixed
- Comma CSV, semicolon CSV and PEER `.AT2` files were read as empty.
- A 2-column file without a time column was read from the second column in 1D mode.
- A sample-counter column (1, 2, 3, …) was taken as dt = 1 s.
- A time column with missing samples was not reported.
- Damping ξ = 0 was replaced by 0.05; an undamped spectrum can now be computed.
- T max smaller than T min and other invalid settings were accepted; they are now rejected with a message.
- Units of a PEER `.AT2` file were carried over to the next file loaded.
- File names were not escaped in the file table.

### Verification
The numerical results are unchanged by this release. All three integration methods agree with the reference MATLAB implementation (`ResponseSpectrumGUI.m` v3.2) to better than 10⁻¹². The tool also reproduces analytical and exact numerical solutions, and agrees with the spectra published by AFAD for a recorded earthquake (station 6005, 13 March 2026) within 2 % between 0.2 and 4 s. See the [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_VerificationReport.pdf).

### Funding
Technology Agency of the Czech Republic (TA ČR), SIGMA Programme, M.ERA-NET Cofund, project No. TQ05000005.
