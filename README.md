# Seismic Tools

Free, browser-based tools for earthquake engineering: response spectrum calculation, ground-motion processing and spectrum scaling. Each tool is a single HTML page that runs entirely in the web browser — records are read from your computer and never uploaded, and nothing needs to be installed.

| Tool | Version | Open | Documentation |
|---|---|---|---|
| **Response Spectrum Calculator** | v2.2 | [responsespectrum.html](https://ozguryurdakul.github.io/seismic-tools/responsespectrum.html) | [User Guide](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_UserGuide.pdf) · [Technical Documentation](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_TechnicalDocumentation.pdf) · [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_VerificationReport.pdf) |
| **Ground Motion Processor** | v1.3 | [groundmotion.html](https://ozguryurdakul.github.io/seismic-tools/groundmotion.html) | [User Guide](https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_UserGuide.pdf) · [Technical Documentation](https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_TechnicalDocumentation.pdf) · [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_VerificationReport.pdf) |
| **Response Spectrum Scaling** | v3.1 | [spectrascaling.html](https://ozguryurdakul.github.io/seismic-tools/spectrascaling.html) | [User Guide](https://github.com/ozguryurdakul/seismic-tools/blob/main/SpectraScalingGUI_UserGuide.pdf) · [Technical Documentation](https://github.com/ozguryurdakul/seismic-tools/blob/main/SpectraScalingGUI_TechnicalDocumentation.pdf) · [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/SpectraScalingGUI_VerificationReport.pdf) |

The User Guide and the Technical Documentation of each tool are also linked from the **? Help** button in the application. Release notes of all tools: [RELEASE_NOTES.md](https://github.com/ozguryurdakul/seismic-tools/blob/main/RELEASE_NOTES.md).

---

## Response Spectrum Calculator (ResponseSpectrumGUI v2.2)

Computes the elastic **pseudo-spectral acceleration (PSa)**, **pseudo-spectral velocity (PSv)** and **spectral displacement (Sd)** of an earthquake acceleration record for a linear single-degree-of-freedom oscillator.

- **1D** spectrum of one component, or **2D** geometric mean of an E-W and an N-S component
- Three integration methods: **Newmark-β** (average acceleration, default), **Nigam-Jennings** (exact for piecewise-linear input) and **Duhamel's integral**, or all three overlaid
- Reads plain text, CSV (including semicolon / decimal-comma), **AFAD `.asc`** and **PEER NGA `.AT2`** files; time step and units are taken from the file header or a time column when available, with warnings for non-uniform time columns
- Units cm/s², m/s², mm/s² or g; adjustable damping, period range and number of periods (logarithmic grid)
- Interactive plots of the record and the three spectra; CSV export (same 2D layout as the MATLAB version)

**Inputs:** acceleration record(s), time step, units, component; damping ratio ξ (default 0.05), period range (default 0.01–4 s, 2000 periods), integration method.
**Outputs:** PSa (g), PSv (cm/s), Sd (cm) versus period, on screen and as CSV.

**Verification:** the code agrees with the reference MATLAB implementation (`ResponseSpectrumGUI.m` v3.2) to better than 10⁻¹² (relative) for all three methods, reproduces analytical and exact numerical solutions, and agrees with the response spectra published by AFAD for a recorded earthquake (station 6005, 13 March 2026) within 2 % between 0.2 and 4 s. See the [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_VerificationReport.pdf).

---

## Ground Motion Processor (GroundMotionGUI v1.3)

Corrects an earthquake acceleration record and computes **PGA**, **PGV**, **PGD**, the **Arias intensity** with the significant durations **D5–75** and **D5–95**, and the **Fourier amplitude spectrum**.

- Processing chain applied to the acceleration only, so acceleration, velocity and displacement stay consistent: mean or **pre-event mean** removal, **polynomial baseline** (order 0–3), **cosine taper**, **zero pads** (Boore 2005), **Butterworth** high-pass or band-pass filter (any order, causal or zero-phase), exact **linear-acceleration integration**, optional displacement drift fix
- **Processing Steps** table and **Show** boxes: PGV, PGD and time histories after each step (raw, mean removed, baseline and taper, filtered), to show why records must be processed
- **fc sensitivity** table of PGV and PGD for a list of low cut-offs; drift checks; automatic lowering of a high cut-off above the Nyquist frequency
- Reads plain text, CSV (including semicolon / tab with decimal commas), **AFAD `.asc`** and **PEER `.AT2`** (NGA-West2 and NGA-West1 headers); time step and units are taken from the file header or a time column when available
- Plots of the time histories, the Fourier spectrum (log-log and linear) and the Husid plot; CSV export of all steps and of the Fourier spectra

**Inputs:** acceleration record, time step, units; baseline, taper, filter (default band-pass 0.1–25 Hz, order 4, zero-phase), integration method.
**Outputs:** PGA (cm/s², g), PGV (cm/s), PGD (cm), Arias intensity (cm/s), D5–75 and D5–95 (s), Fourier amplitude (cm/s); time histories and spectra as CSV.

**Verification:** the processing agrees with the reference MATLAB implementation (`PGA_PGV_PGD_Fourier_v4.m`) to 5 × 10⁻⁹ (relative) over the full time histories and with an independent NumPy/SciPy implementation over 279 cases; it reproduces closed-form solutions, the velocity and displacement exported by SeismoSignal, the PGA, PGV and PGD published for 11 PEER NGA-West2 records within 0.33 %, and the Arias intensity listed by PEER. See the [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_VerificationReport.pdf).

---

## Response Spectrum Scaling (SpectraScalingGUI v3.1)

Finds amplitude **scale factors** for a set of ground-motion records so that the mean of their scaled response spectra matches a target design spectrum over a period window, and checks the result against the lower-bound requirement of **TBDY 2018** (Turkish Building Earthquake Code) or **EC8** (EN 1998-1:2004).

- Target design spectrum and the response spectra of the records read from CSV or text files, including the CSV export of the Response Spectrum Calculator
- Period window from the fundamental period T₁ of the building; scale-factor limits and uniformity of the factors
- Plot of the target, the scaled spectra and their mean; compliance check; CSV export of the scale factors

**Inputs:** target spectrum, record spectra, T₁, code (TBDY 2018 or EC8), scaling options.
**Outputs:** scale factor of each record, scaled spectra and their mean, compliance check, on screen and as CSV.

**Verification:** the scale factors agree with an independent Python/NumPy/SciPy implementation to better than 1.2 × 10⁻¹¹ in 945 scaling runs, and the lower-bound check agrees with a dense evaluation in all test cases. See the [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/SpectraScalingGUI_VerificationReport.pdf).

---

## Repository structure

```
responsespectrum.html                              Response Spectrum Calculator
groundmotion.html                                  Ground Motion Processor
spectrascaling.html                                Response Spectrum Scaling
example_data.zip                                   11 sample records (PEER NGA-West2), their spectra and a design spectrum
ResponseSpectrumGUI_UserGuide.pdf                  Response Spectrum Calculator — User Guide
ResponseSpectrumGUI_TechnicalDocumentation.pdf     Response Spectrum Calculator — Technical Documentation
ResponseSpectrumGUI_VerificationReport.pdf         Response Spectrum Calculator — Verification Report
GroundMotionGUI_UserGuide.pdf                      Ground Motion Processor — User Guide
GroundMotionGUI_TechnicalDocumentation.pdf         Ground Motion Processor — Technical Documentation
GroundMotionGUI_VerificationReport.pdf             Ground Motion Processor — Verification Report
SpectraScalingGUI_UserGuide.pdf                    Response Spectrum Scaling — User Guide
SpectraScalingGUI_TechnicalDocumentation.pdf       Response Spectrum Scaling — Technical Documentation
SpectraScalingGUI_VerificationReport.pdf           Response Spectrum Scaling — Verification Report
README.md                                          This file
RELEASE_NOTES.md                                   Release notes of all tools
CITATION.cff                                       Citation metadata
LICENSE                                            MIT License
```

To run a tool offline, download the HTML file and open it in a web browser (an internet connection is needed once to load the plotting library). To use the sample data, unzip `example_data.zip`. The records in `sample_earthquake_data` are one acceleration column in g without a time column: set the units to g and enter the time step of the record — 0.005 s for Darfield, Erzincan, Kocaeli, Loma Prieta and North Palm Springs; 0.01 s for Düzce, San Fernando and Superstition; 0.02 s for Kobe, Northridge and Tabas (see Section 8 of the Ground Motion Processor User Guide).

## Authors and owner

- **Author:** Özgür Yurdakul — Faculty of Transport Engineering, University of Pardubice, Czech Republic
- **Owner:** University of Pardubice

## Licence

Released under the [MIT License](https://github.com/ozguryurdakul/seismic-tools/blob/main/LICENSE). © 2026 University of Pardubice.

## Funding

This software was developed within the framework of a project co-financed from the state budget by the **Technology Agency of the Czech Republic (TA ČR)** under the **SIGMA Programme** within the **M.ERA-NET Cofund**, project No. **TQ05000005**.

## How to cite

Citation metadata for the repository: [CITATION.cff](https://github.com/ozguryurdakul/seismic-tools/blob/main/CITATION.cff).

**Response Spectrum Calculator**

> Yurdakul, Ö. (2026). *ResponseSpectrumGUI v2.2: A web-based earthquake response spectrum calculator.* University of Pardubice. https://ozguryurdakul.github.io/seismic-tools/responsespectrum.html

> Yurdakul, Ö. (2026). *ResponseSpectrumGUI v2.2 — User Guide.* University of Pardubice. https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_UserGuide.pdf

> Yurdakul, Ö. (2026). *ResponseSpectrumGUI v2.2 — Technical Documentation.* University of Pardubice. https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_TechnicalDocumentation.pdf

**Ground Motion Processor**

> Yurdakul, Ö. (2026). *GroundMotionGUI v1.3: A web-based tool for baseline correction, filtering and PGA/PGV/PGD computation of accelerograms.* University of Pardubice. https://ozguryurdakul.github.io/seismic-tools/groundmotion.html

> Yurdakul, Ö. (2026). *GroundMotionGUI v1.3 — User Guide.* University of Pardubice. https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_UserGuide.pdf

> Yurdakul, Ö. (2026). *GroundMotionGUI v1.3 — Technical Documentation.* University of Pardubice. https://github.com/ozguryurdakul/seismic-tools/blob/main/GroundMotionGUI_TechnicalDocumentation.pdf

**Response Spectrum Scaling**

> Yurdakul, Ö. (2026). *SpectraScalingGUI v3.1: A web-based tool for ground motion selection and scaling.* University of Pardubice. https://ozguryurdakul.github.io/seismic-tools/spectrascaling.html

> Yurdakul, Ö. (2026). *SpectraScalingGUI v3.1 — User Guide.* University of Pardubice. https://github.com/ozguryurdakul/seismic-tools/blob/main/SpectraScalingGUI_UserGuide.pdf

> Yurdakul, Ö. (2026). *SpectraScalingGUI v3.1 — Technical Documentation.* University of Pardubice. https://github.com/ozguryurdakul/seismic-tools/blob/main/SpectraScalingGUI_TechnicalDocumentation.pdf

## Support

Questions and error reports: [GitHub Issues](https://github.com/ozguryurdakul/seismic-tools/issues).
