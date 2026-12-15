# Seismic Tools

Free, browser-based tools for earthquake engineering: response spectrum calculation, ground-motion processing and spectrum scaling. Each tool is a single HTML page that runs entirely in the web browser — records are read from your computer and never uploaded, and nothing needs to be installed.

**Web application:** <https://ozguryurdakul.github.io/seismic-tools/responsespectrum.html>

| Tool | Version | Open | Documentation |
|---|---|---|---|
| **Response Spectrum Calculator** | v2.2 | [responsespectrum.html](https://ozguryurdakul.github.io/seismic-tools/responsespectrum.html) | [User Guide](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_UserGuide.pdf) · [Technical Documentation](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_TechnicalDocumentation.pdf) · [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_VerificationReport.pdf) |
| Ground Motion Processor | v1.0 | [groundmotion.html](https://ozguryurdakul.github.io/seismic-tools/groundmotion.html) | — |
| Response Spectrum Scaling | v1.3.5 | [spectrascaling.html](https://ozguryurdakul.github.io/seismic-tools/spectrascaling.html) | — |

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

### Documentation

| Document | Content |
|---|---|
| [User Guide](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_UserGuide.pdf) | Purpose, users, inputs, outputs, functions and constraints, step by step with screenshots |
| [Technical Documentation](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_TechnicalDocumentation.pdf) | Architecture, input processing, equations and algorithms, data formats, testing and deployment |
| [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_VerificationReport.pdf) | Benchmarks, reference solutions, tolerances and results |

The User Guide and the Technical Documentation are also linked from the **? Help** button in the application.

### Verification

The code agrees with the reference MATLAB implementation (`ResponseSpectrumGUI.m` v3.2) to better than 10⁻¹² (relative) for all three methods, reproduces analytical and exact numerical solutions, and agrees with the response spectra published by AFAD for a recorded earthquake (station 6005, 13 March 2026) within 2 % between 0.2 and 4 s. See the [Verification Report](https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_VerificationReport.pdf).

---

## Repository structure

```
responsespectrum.html                            Response Spectrum Calculator
groundmotion.html                                Ground Motion Processor
spectrascaling.html                              Response Spectrum Scaling
example_data.zip                                 11 sample records (PEER NGA-West2), their spectra and a design spectrum
ResponseSpectrumGUI_UserGuide.pdf                User Guide
ResponseSpectrumGUI_TechnicalDocumentation.pdf   Technical Documentation
ResponseSpectrumGUI_VerificationReport.pdf       Verification Report
README.md                                        This file
RELEASE_NOTES_ResponseSpectrum.md                Release notes
CITATION_ResponseSpectrum.cff                    Citation metadata
LICENSE                                          MIT License
```

To run a tool offline, download the HTML file and open it in a web browser (an internet connection is needed once to load the plotting library). To use the sample data, unzip `example_data.zip`. The records in `sample_earthquake_data` are one acceleration column in g without a time column: set the units to g and enter the time step listed under **? Help** in the application.

## Authors and owner

- **Author:** Özgür Yurdakul — Faculty of Transport Engineering, University of Pardubice, Czech Republic
- **Owner:** University of Pardubice

## Licence

Released under the [MIT License](https://github.com/ozguryurdakul/seismic-tools/blob/main/LICENSE). © 2026 University of Pardubice.

## Funding

This software was developed within the framework of a project co-financed from the state budget by the **Technology Agency of the Czech Republic (TA ČR)** under the **SIGMA Programme** within the **M.ERA-NET Cofund**, project No. **TQ05000005**.

## How to cite

> Yurdakul, Ö. (2026). *ResponseSpectrumGUI v2.2: A web-based earthquake response spectrum calculator.* University of Pardubice. https://ozguryurdakul.github.io/seismic-tools/responsespectrum.html

> Yurdakul, Ö. (2026). *ResponseSpectrumGUI v2.2 — User Guide.* University of Pardubice. https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_UserGuide.pdf

> Yurdakul, Ö. (2026). *ResponseSpectrumGUI v2.2 — Technical Documentation.* University of Pardubice. https://github.com/ozguryurdakul/seismic-tools/blob/main/ResponseSpectrumGUI_TechnicalDocumentation.pdf

## Support

Questions and error reports: [GitHub Issues](https://github.com/ozguryurdakul/seismic-tools/issues).
