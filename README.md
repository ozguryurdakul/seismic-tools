# Seismic Tools

Web-based tools for **earthquake engineering**: response spectrum calculation, ground-motion processing and response spectrum scaling, developed at the Faculty of Transport Engineering, University of Pardubice. Each tool is a single HTML file that runs in any modern web browser, needs no installation, and keeps all data on the user's computer: records are read from your computer and never uploaded.

| Item | Details |
|---|---|
| **Current versions** | Response Spectrum Calculator 2.2, Ground Motion Processor 1.3, Response Spectrum Scaling 3.1 |
| **Author** | doc. Ing. Özgür Yurdakul, Ph.D. — Faculty of Transport Engineering, University of Pardubice |
| **Owner** | University of Pardubice, Czech Republic |
| **Licence** | [MIT License](LICENSE) — © 2026 University of Pardubice |
| **Funding** | Technology Agency of the Czech Republic (TA ČR), SIGMA Programme, M.ERA-NET Cofund — project No. TQ05000005 |

## Tools

| Tool | Version | Open | Video guide | User Guide | Technical Documentation | Verification Report |
|---|---|---|---|---|---|---|
| **Response Spectrum Calculator** | 2.2 | [▶ Open](https://ozguryurdakul.github.io/seismic-tools/responsespectrum.html) | [🎬 Watch (4:06)](https://ozguryurdakul.github.io/seismic-tools/ResponseSpectrumGUI_VideoGuide.mp4) | [PDF](ResponseSpectrumGUI_UserGuide.pdf) | [PDF](ResponseSpectrumGUI_TechnicalDocumentation.pdf) | [PDF](ResponseSpectrumGUI_VerificationReport.pdf) |
| **Ground Motion Processor** | 1.3 | [▶ Open](https://ozguryurdakul.github.io/seismic-tools/groundmotion.html) | [🎬 Watch (4:13)](https://ozguryurdakul.github.io/seismic-tools/GroundMotionGUI_VideoGuide.mp4) | [PDF](GroundMotionGUI_UserGuide.pdf) | [PDF](GroundMotionGUI_TechnicalDocumentation.pdf) | [PDF](GroundMotionGUI_VerificationReport.pdf) |
| **Response Spectrum Scaling** | 3.1 | [▶ Open](https://ozguryurdakul.github.io/seismic-tools/spectrascaling.html) | [🎬 Watch (3:58)](https://ozguryurdakul.github.io/seismic-tools/SpectraScalingGUI_VideoGuide.mp4) | [PDF](SpectraScalingGUI_UserGuide.pdf) | [PDF](SpectraScalingGUI_TechnicalDocumentation.pdf) | [PDF](SpectraScalingGUI_VerificationReport.pdf) |

The three tools work together: correct a record and compute its ground-motion parameters with the **Ground Motion Processor**, compute its response spectrum with the **Response Spectrum Calculator**, then scale a set of record spectra to a design spectrum with **Response Spectrum Scaling**.

## Video guides

Short screen recordings (about 4 minutes each, 1080p) show how to use each tool:

- **Response Spectrum Calculator** — [watch online](https://ozguryurdakul.github.io/seismic-tools/ResponseSpectrumGUI_VideoGuide.mp4) (4:06) · [file in the repository](ResponseSpectrumGUI_VideoGuide.mp4)
- **Ground Motion Processor** — [watch online](https://ozguryurdakul.github.io/seismic-tools/GroundMotionGUI_VideoGuide.mp4) (4:13) · [file in the repository](GroundMotionGUI_VideoGuide.mp4)
- **Response Spectrum Scaling** — [watch online](https://ozguryurdakul.github.io/seismic-tools/SpectraScalingGUI_VideoGuide.mp4) (3:58) · [file in the repository](SpectraScalingGUI_VideoGuide.mp4)

*Watch online* plays the video in the browser; the repository file can be downloaded with the download button on its page.

### Response Spectrum Calculator

Computes the elastic **pseudo-spectral acceleration (PSa)**, **pseudo-spectral velocity (PSv)** and **spectral displacement (Sd)** of an earthquake acceleration record for a linear single-degree-of-freedom oscillator.

- **1D** spectrum of one component, or **2D** geometric mean of an E-W and an N-S component.
- **Three integration methods:** Newmark-β (average acceleration, default), Nigam-Jennings (exact for piecewise-linear input) and Duhamel's integral, or all three overlaid.
- **Data input:** plain text, CSV (including semicolon / decimal comma), AFAD `.asc` and PEER NGA `.AT2` files; time step and units are taken from the file header or a time column when available, with warnings for non-uniform time columns.
- **Settings:** units cm/s², m/s², mm/s² or g; damping ratio ξ (default 0.05); period range (default 0.01–4 s) and number of periods (default 2000, logarithmic grid).
- **Charts and exports:** interactive plots of the record and the three spectra; CSV file of PSa (g), PSv (cm/s) and Sd (cm) versus period.
- **Verification:** agrees with the reference MATLAB implementation (`ResponseSpectrumGUI.m` v3.2) to better than 10⁻¹² (relative) for all three methods, reproduces analytical and exact numerical solutions, and agrees with the response spectra published by AFAD for a recorded earthquake (station 6005, 13 March 2026) within 2 % between 0.2 and 4 s.

### Ground Motion Processor

Corrects an earthquake acceleration record and computes **PGA**, **PGV**, **PGD**, the **Arias intensity** with the significant durations **D5–75** and **D5–95**, and the **Fourier amplitude spectrum**.

- **Processing chain** applied to the acceleration only, so acceleration, velocity and displacement stay consistent: mean or pre-event mean removal, polynomial baseline (order 0–3), cosine taper, zero pads (Boore 2005), Butterworth high-pass or band-pass filter (any order, causal or zero-phase; default band-pass 0.1–25 Hz, order 4, zero-phase), exact linear-acceleration integration, optional displacement drift fix.
- **Processing Steps** table and **Show** boxes: PGV, PGD and time histories after each step (raw, mean removed, baseline and taper, filtered), to show why records must be processed.
- **fc sensitivity** table of PGV and PGD for a list of low cut-offs; drift checks; automatic lowering of a high cut-off above the Nyquist frequency.
- **Data input:** plain text, CSV (including semicolon / tab with decimal commas), AFAD `.asc` and PEER `.AT2` (NGA-West2 and NGA-West1 headers); time step and units are taken from the file header or a time column when available.
- **Charts and exports:** time histories, Fourier spectrum (log-log and linear) and Husid plot; CSV files of all steps and of the Fourier spectra. Results: PGA (cm/s², g), PGV (cm/s), PGD (cm), Arias intensity (cm/s), D5–75 and D5–95 (s).
- **Verification:** agrees with the reference MATLAB implementation (`PGA_PGV_PGD_Fourier_v4.m`) to 5 × 10⁻⁹ (relative) over the full time histories and with an independent NumPy/SciPy implementation over 279 cases; reproduces closed-form solutions, the velocity and displacement exported by SeismoSignal, the PGA, PGV and PGD published for 11 PEER NGA-West2 records within 0.33 %, and the Arias intensity listed by PEER.

### Response Spectrum Scaling

Finds amplitude **scale factors** for a set of ground-motion records so that the mean of their scaled response spectra matches a **target design spectrum** over a period window, and checks the result against the lower-bound requirement of **TBDY 2018** (Turkish Building Earthquake Code) or **EC8** (EN 1998-1:2004).

- **Data input:** target design spectrum and the response spectra of the records from CSV or text files, including the CSV export of the Response Spectrum Calculator; spectra in g, m/s² or cm/s².
- **Period window** from the fundamental period T₁ of the building (or entered directly); scale-factor limits and uniformity of the factors (α); **Auto-Scale** chooses α.
- **Compliance check** at every tabulated period of the window: TBDY 2018 mean ≥ 1.0 × design spectrum over 0.2T₁–1.5T₁ (1.3 for SRSS spectra), EC8 mean ≥ 0.90 × elastic spectrum over 0.2T₁–2T₁; minimum number of records (TBDY 11; EC8 3 / 7).
- **Charts and exports:** plot of the target, the scaled spectra and their mean; CSV file with the settings, results, scale factors and mean spectrum.
- **Verification:** the scale factors agree with an independent Python/NumPy/SciPy implementation to better than 1.2 × 10⁻¹¹ in 945 scaling runs, and the lower-bound check agrees with a dense evaluation in all test cases.

All three tools have a **? Help** button that opens their documentation.

## Getting started

- **Online:** open a tool with the links above.
- **Offline:** download the tool's `.html` file and open it in a web browser. All calculations work offline; the charts load the Plotly library from the internet.
- **Example data:** `example_data.zip` contains 11 earthquake records (PEER NGA-West2), their response spectra and a design spectrum. The records in `sample_earthquake_data` are one acceleration column in g without a time column: set the units to g and enter the time step of the record — 0.005 s for Darfield, Erzincan, Kocaeli, Loma Prieta and North Palm Springs; 0.01 s for Düzce, San Fernando and Superstition; 0.02 s for Kobe, Northridge and Tabas (see Section 8 of the Ground Motion Processor User Guide).
- **Video guides:** for a quick start, watch the video guide of each tool (see above).

Each User Guide describes the purpose, users, inputs, outputs, functions, constraints and a worked example; each Technical Documentation the methods, formulas and numerical algorithms; each Verification Report the benchmarks, reference solutions, tolerances and results.

## Repository contents

```
responsespectrum.html                              Response Spectrum Calculator (single self-contained file)
ResponseSpectrumGUI_UserGuide.pdf
ResponseSpectrumGUI_TechnicalDocumentation.pdf
ResponseSpectrumGUI_VerificationReport.pdf
ResponseSpectrumGUI_VideoGuide.mp4                 video guide (4:06)
groundmotion.html                                  Ground Motion Processor (single self-contained file)
GroundMotionGUI_UserGuide.pdf
GroundMotionGUI_TechnicalDocumentation.pdf
GroundMotionGUI_VerificationReport.pdf
GroundMotionGUI_VideoGuide.mp4                     video guide (4:13)
spectrascaling.html                                Response Spectrum Scaling (single self-contained file)
SpectraScalingGUI_UserGuide.pdf
SpectraScalingGUI_TechnicalDocumentation.pdf
SpectraScalingGUI_VerificationReport.pdf
SpectraScalingGUI_VideoGuide.mp4                   video guide (3:58)
example_data.zip                                   11 sample records (PEER NGA-West2), their spectra and a design spectrum
RELEASE_NOTES.md                                   release notes of all tools
CITATION.cff                                       citation metadata ("Cite this repository")
README.md                                          this file
LICENSE                                            MIT License
```

The changes in each version are listed in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## How to cite

**The collection** (also available through *Cite this repository* on GitHub):

> Yurdakul, Özgür (2026). *Seismic Tools: Web-based tools for earthquake engineering*. Faculty of Transport Engineering, University of Pardubice. <https://github.com/ozguryurdakul/seismic-tools>

**A single tool:**

> Yurdakul, Özgür (2026). *ResponseSpectrumGUI: A web-based earthquake response spectrum calculator* (version 2.2). Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/seismic-tools/responsespectrum.html>

> Yurdakul, Özgür (2026). *GroundMotionGUI: A web-based tool for baseline correction, filtering and PGA/PGV/PGD computation of accelerograms* (version 1.3). Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/seismic-tools/groundmotion.html>

> Yurdakul, Özgür (2026). *SpectraScalingGUI: A web-based tool for ground motion selection and scaling* (version 3.1). Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/seismic-tools/spectrascaling.html>

The citations of the individual User Guides and Technical Documentations are given in each User Guide and in the tools' Help panels.

## Acknowledgement

These tools were developed within the framework of a project co-financed from the state budget by the **Technology Agency of the Czech Republic** under the **SIGMA Programme** within the **M.ERA-NET Cofund**, project No. **TQ05000005**.

## Licence

Released under the [MIT License](LICENSE). © 2026 University of Pardubice.

The software is provided "as is", without warranty of any kind. Users are responsible for checking that the results are appropriate for their application.

## Support

Questions and error reports: [GitHub Issues](https://github.com/ozguryurdakul/seismic-tools/issues).
