# Release Notes — Seismic Tools

Release notes of the three tools in this repository. Licence: MIT · © 2026 University of Pardubice.

- [Ground Motion Processor (GroundMotionGUI)](#ground-motion-processor-groundmotiongui)
- [Response Spectrum Calculator (ResponseSpectrumGUI)](#response-spectrum-calculator-responsespectrumgui)
- [Response Spectrum Scaling (SpectraScalingGUI)](#response-spectrum-scaling-spectrascalinggui)

---

## Ground Motion Processor (GroundMotionGUI)

### v1.3 — 2026-12-16

Web application: <https://ozguryurdakul.github.io/seismic-tools/groundmotion.html>
Licence: MIT · © 2026 University of Pardubice

#### New
- **Help button** in the header, with links to the User Guide and the Technical Documentation, how to cite them, and the example data.
- **Documentation** (PDF, repository root): [User Guide](https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_UserGuide.pdf), [Technical Documentation](https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_TechnicalDocumentation.pdf) and [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_VerificationReport.pdf).
- **Test suite** (kept with the source, available from the author on request): comparison with the MATLAB reference implementation and an independent NumPy/SciPy implementation, closed-form benchmarks, comparisons with SeismoSignal, PEER and AFAD, and an end-to-end browser test.
- **File formats**: older PEER NGA-West1 `.AT2` headers (`NPTS, DT` after the numbers); semicolon or tab separated files with decimal commas.
- Warning for a column that looks like time but is not uniformly sampled.

#### Changed
- Acknowledgement now includes project No. **TQ05000005**; the footer reads **© 2026 University of Pardubice · MIT License**.
- Small values keep three significant digits in the tables, plot titles and status line (weak records showed 0.00).
- Processing errors are also shown as a pop-up, not only in the status line of the Files tab.
- The steps table names the displacement drift fix when it is used.

#### Fixed
- **Band-pass filters of high order with a low cut-off** (e.g. order 12 at 0.01 Hz) gave meaningless results (PGA of 10⁴ cm/s² and more). The poles and zeros are now grouped into second-order sections in the same way as SciPy and MATLAB; all 420 tested designs agree with SciPy.
- A pre-event window shorter than 10 samples or longer than the record was silently replaced by another baseline method; it is now refused with a message.
- Older PEER `.AT2` files and decimal-comma files were read as several meaningless columns.
- A low cut-off so low that the zero pads exceeded the memory of the browser is refused with a message; a failing value in the fc sweep is skipped.

#### Verification
The processing agrees with the reference MATLAB implementation (`PGA_PGV_PGD_Fourier_v4.m`) to 5 × 10⁻⁹ over the full time histories, and with an independent NumPy/SciPy implementation in 279 cases. The tool reproduces closed-form solutions, the velocity and displacement exported by SeismoSignal, the PGA, PGV and PGD published for 11 PEER NGA-West2 records within 0.33 %, and the Arias intensity listed by PEER. See the [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_VerificationReport.pdf).

### v1.2 — 2026-11-12
- **Arias intensity** (cm/s), times t5, t75, t95 and significant durations D5–75 and D5–95 on the Results tab; **Arias Intensity** plot tab with the Husid plot; Arias values and the cumulative curve in the CSV export.

### v1.1 — 2026-10-13
- **Processing Steps** table (raw, mean removed, baseline and taper, filtered) and **Show** boxes to draw each step.
- CSV export of all steps and of the Fourier spectra of all steps, with a note on how SeismoSignal reports values.
- Automatic lowering of a band-pass high cut-off above the Nyquist frequency.

### v1.0 — 2026-10-01
- First release: baseline correction, Butterworth filtering, integration, PGA/PGV/PGD, Fourier spectrum, fc sensitivity and CSV export.

---

## Response Spectrum Calculator (ResponseSpectrumGUI)

### v2.2 — 2026-12-15

Web application: <https://ozguryurdakul.github.io/seismic-tools/responsespectrum.html>
Licence: MIT · © 2026 University of Pardubice

#### New
- **Help button** in the header, with links to the User Guide and the Technical Documentation, how to cite them, and the example data with the time step of each record.
- **Documentation** (PDF, repository root): [User Guide](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_UserGuide.pdf), [Technical Documentation](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_TechnicalDocumentation.pdf) and [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_VerificationReport.pdf); also [README](https://github.com/ozguryurdakul/seismic-tools/blob/main/README.md) and [citation metadata](https://github.com/ozguryurdakul/seismic-tools/blob/main/CITATION.cff).
- **Test suite** (kept with the source, available from the author on request): file reading, user input, computation, export, numerical benchmarks and an end-to-end browser test.
- **Automatic time step and units**: read from the file header (AFAD `.asc`, PEER NGA `.AT2`, `DT = …` lines) or computed from a time column. A message below the dt field shows where the value came from:
  - green: read from the header or computed from a time column;
  - amber: default value, please check it;
  - red: non-uniform time column.
- **File formats**: comma CSV, semicolon CSV with decimal commas, PEER `.AT2` with several values per line; numeric header lines are ignored.
- **mm/s²** added as an input unit.
- **2D (same file)**: two acceleration columns of one file can be loaded as an E-W and an N-S record. A time column is never offered as an acceleration column.
- **All 3 methods** export now writes all nine result columns (PSa, PSv and Sd for each method).

#### Changed
- Default period range starts at **T = 0.01 s**, the same as the MATLAB version (0.01–4 s, 2000 periods, logarithmic).
- **2D with "All 3 methods"** uses Newmark-β, the same as the MATLAB version, and the status line says so.
- **2D record pairing**: when several E-W/N-S records are loaded, the tool asks which pair to use instead of choosing one itself.
- **Axis limits** change only the view; results are no longer recomputed.
- **CSV export** writes 10 significant digits, instead of 6 decimals.
- Acknowledgement now includes project No. **TQ05000005**; the footer reads **© 2026 University of Pardubice · MIT License** (previously CC BY-NC-SA 4.0).

#### Fixed
- Comma CSV, semicolon CSV and PEER `.AT2` files were read as empty.
- A 2-column file without a time column was read from the second column in 1D mode.
- A sample-counter column (1, 2, 3, …) was taken as dt = 1 s.
- A time column with missing samples was not reported.
- Damping ξ = 0 was replaced by 0.05; an undamped spectrum can now be computed.
- T max smaller than T min and other invalid settings were accepted; they are now rejected with a message.
- Units of a PEER `.AT2` file were carried over to the next file loaded.
- File names were not escaped in the file table.

#### Verification
The numerical results are unchanged by this release. All three integration methods agree with the reference MATLAB implementation (`ResponseSpectrumGUI.m` v3.2) to better than 10⁻¹². The tool also reproduces analytical and exact numerical solutions, and agrees with the spectra published by AFAD for a recorded earthquake (station 6005, 13 March 2026) within 2 % between 0.2 and 4 s. See the [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_VerificationReport.pdf).

---

## Response Spectrum Scaling (SpectraScalingGUI)

### v3.1

Web application: <https://ozguryurdakul.github.io/seismic-tools/spectrascaling.html>
Licence: MIT · © 2026 University of Pardubice

- **Documentation** (PDF, repository root): [User Guide](https://github.com/ozguryurdakul/seismic-tools/blob/main/SpectraScalingGUI_UserGuide.pdf), [Technical Documentation](https://github.com/ozguryurdakul/seismic-tools/blob/main/SpectraScalingGUI_TechnicalDocumentation.pdf) and [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/SpectraScalingGUI_VerificationReport.pdf).
- **Verification**: the scale factors agree with an independent Python/NumPy/SciPy implementation to better than 1.2 × 10⁻¹¹ in 945 scaling runs; see the Verification Report.

---

## Funding
Technology Agency of the Czech Republic (TA ČR), SIGMA Programme, M.ERA-NET Cofund, project No. TQ05000005.
