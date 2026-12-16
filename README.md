<!-- Profile README · HugoMachadoRodrigues -->

<a href="https://hugomachadorodrigues.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img alt="Hugo Rodrigues: Research Soil Scientist, Postdoctoral Associate at the University of Florida" src="assets/header-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://hugomachadorodrigues.github.io/"><img alt="Website" src="https://img.shields.io/badge/Website-hugomachadorodrigues.github.io-2d5a3d?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="https://scholar.google.com/citations?user=vu-Ka7wAAAAJ&hl=en"><img alt="Google Scholar" src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white"></a>
  <a href="https://orcid.org/0000-0002-8070-8126"><img alt="ORCID" src="https://img.shields.io/badge/ORCID-0000--0002--8070--8126-A6CE39?style=flat-square&logo=orcid&logoColor=white"></a>
  <a href="https://www.researchgate.net/profile/Hugo-Rodrigues-12"><img alt="ResearchGate" src="https://img.shields.io/badge/ResearchGate-00CCBB?style=flat-square&logo=researchgate&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/hugo-rodrigues-52b535119/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logoColor=white"></a>
  <a href="https://x.com/Hugo_MRodrigues"><img alt="X" src="https://img.shields.io/badge/@Hugo__MRodrigues-000000?style=flat-square&logo=x&logoColor=white"></a>
  <a href="mailto:rodrigues.h@ufl.edu"><img alt="Email" src="https://img.shields.io/badge/rodrigues.h@ufl.edu-8a5130?style=flat-square&logo=maildotru&logoColor=white"></a>
</p>

## About

I study how soils store and move water, and how to map that variability from the lab bench to the landscape. My work sits where **soil science meets statistics, machine learning and remote sensing**: proximal and orbital sensors, soil spectroscopy, pedometrics and reproducible geocomputing. Most of it ends up as an open **R package**, a **data cube** or a **reproducible paper repository** here on GitHub.

- 🌱 **Now:** Postdoctoral Associate at [UF/IFAS Range Cattle REC](https://rcrec-ona.ifas.ufl.edu/), working on hydrology, water quality, remote sensing and decision support for rangelands
- 🛰️ **Building:** the [Florida Pasture Cube](https://github.com/HugoMachadoRodrigues/fpcube), a field-level time series of Florida pastures from 2016 to 2026
- 🧭 **Before:** Embrapa Soils (GPR and hydropedology in the Brazilian semiarid) and UF/IFAS climate-smart agriculture in the Everglades Agricultural Area
- 🇧🇷 → 🇺🇸 Geographer by training, PhD in Soil Science (UFRRJ), MSc in Applied Statistics

<table>
  <tr>
    <td align="center" width="25%"><b>🗺️ Digital soil mapping</b><br><sub>Pedometrics, geostatistics, hybrid ML + kriging, sampling design</sub></td>
    <td align="center" width="25%"><b>🌈 Soil spectroscopy</b><br><sub>Vis-NIR and MIR modelling, variational autoencoders, OSSL</sub></td>
    <td align="center" width="25%"><b>💧 Soil hydrology</b><br><sub>Water retention, physics-informed neural networks, drainage</sub></td>
    <td align="center" width="25%"><b>🛰️ Remote sensing</b><br><sub>HLS, Sentinel-1, SMAP, UAV biomass, rangelands</sub></td>
  </tr>
</table>

## 📦 R packages

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/HugoMachadoRodrigues/soilKey"><img src="assets/logos/soilKey-hex.png" width="96" align="left" alt="soilKey logo"></a>
      <a href="https://github.com/HugoMachadoRodrigues/soilKey"><b>soilKey</b></a><br>
      <sub>Automated soil profile classification by <b>WRB 2022</b>, <b>SiBCS 5</b> and <b>USDA Soil Taxonomy 13</b>, with a web app at <a href="https://soilkeypro.com">soilkeypro.com</a>.</sub><br><br>
      <a href="https://CRAN.R-project.org/package=soilKey"><img alt="CRAN" src="https://img.shields.io/cran/v/soilKey?style=flat-square&label=CRAN&color=2d5a3d"></a>
      <a href="https://hugomachadorodrigues.github.io/soilKey/"><img alt="Docs" src="https://img.shields.io/badge/docs-pkgdown-4a8c62?style=flat-square"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/HugoMachadoRodrigues/autoSpectra"><img src="assets/logos/autoSpectra-hex.png" width="96" align="left" alt="autoSpectra logo"></a>
      <a href="https://github.com/HugoMachadoRodrigues/autoSpectra"><b>autoSpectra</b></a><br>
      <sub>Soil spectral modelling, visualization and prediction for <b>Vis-NIR</b> and <b>MIR</b>, trained on the Open Soil Spectral Library, with a Shiny interface.</sub><br><br>
      <a href="https://github.com/HugoMachadoRodrigues/autoSpectra/releases"><img alt="Release" src="https://img.shields.io/github/v/release/HugoMachadoRodrigues/autoSpectra?style=flat-square&label=release&color=8a5130"></a>
      <a href="https://hugomachadorodrigues.github.io/autoSpectra/"><img alt="Docs" src="https://img.shields.io/badge/docs-pkgdown-4a8c62?style=flat-square"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://CRAN.R-project.org/package=soilVAE"><img src="assets/logos/soilVAE-hex.png" width="96" align="left" alt="soilVAE logo"></a>
      <a href="https://CRAN.R-project.org/package=soilVAE"><b>soilVAE</b></a><br>
      <sub>Supervised <b>variational autoencoders</b> for regression with high-dimensional predictors such as soil reflectance spectra.</sub><br><br>
      <a href="https://CRAN.R-project.org/package=soilVAE"><img alt="CRAN" src="https://img.shields.io/cran/v/soilVAE?style=flat-square&label=CRAN&color=2d5a3d"></a>
      <a href="https://hugomachadorodrigues.github.io/soilVAE/"><img alt="Docs" src="https://img.shields.io/badge/docs-pkgdown-4a8c62?style=flat-square"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/HugoMachadoRodrigues/soilFlux"><img src="assets/logos/soilFlux-hex.png" width="96" align="left" alt="soilFlux logo"></a>
      <a href="https://github.com/HugoMachadoRodrigues/soilFlux"><b>soilFlux</b></a><br>
      <sub><b>Physics-informed CNN1D</b> that predicts the full soil water retention curve from texture, organic carbon, bulk density and depth.</sub><br><br>
      <a href="https://CRAN.R-project.org/package=soilFlux"><img alt="CRAN" src="https://img.shields.io/cran/v/soilFlux?style=flat-square&label=CRAN&color=2d5a3d"></a>
      <a href="https://hugomachadorodrigues.github.io/soilFlux/"><img alt="Docs" src="https://img.shields.io/badge/docs-pkgdown-4a8c62?style=flat-square"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/HugoMachadoRodrigues/GeoVersa"><img src="assets/logos/GeoVersa-hex-2.png" width="96" align="left" alt="GeoVersa logo"></a>
      <a href="https://github.com/HugoMachadoRodrigues/GeoVersa"><b>GeoVersa</b></a><br>
      <sub>Neural-network and random-forest prediction with <b>residual kriging</b> for digital soil mapping, with conformal prediction intervals.</sub><br><br>
      <a href="https://hugomachadorodrigues.github.io/GeoVersa/"><img alt="Docs" src="https://img.shields.io/badge/docs-pkgdown-4a8c62?style=flat-square"></a>
      <a href="https://CRAN.R-project.org/package=GeoVersa"><img alt="CRAN" src="https://img.shields.io/cran/v/GeoVersa?style=flat-square&label=CRAN&color=2d5a3d"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/HugoMachadoRodrigues/edaphos"><img src="assets/logos/edaphos-hex.png" width="96" align="left" alt="edaphos logo"></a>
      <a href="https://github.com/HugoMachadoRodrigues/edaphos"><b>edaphos</b></a><br>
      <sub>Next-generation digital soil mapping: <b>causal AI</b>, physics-informed ML, 4D pedometry, foundation models and active learning.</sub><br><br>
      <a href="https://github.com/HugoMachadoRodrigues/edaphos/releases"><img alt="Release" src="https://img.shields.io/github/v/release/HugoMachadoRodrigues/edaphos?style=flat-square&label=release&color=8a5130"></a>
      <a href="https://hugomachadorodrigues.github.io/edaphos/"><img alt="Docs" src="https://img.shields.io/badge/docs-pkgdown-4a8c62?style=flat-square"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/HugoMachadoRodrigues/DroneBioR"><img src="assets/logos/DroneBioR-hex.png" width="96" align="left" alt="DroneBioR logo"></a>
      <a href="https://github.com/HugoMachadoRodrigues/DroneBioR"><b>DroneBioR</b></a><br>
      <sub>Reproducible <b>UAV biomass</b> workflows for multispectral imagery: indices, canopy height, field-calibrated models and reports.</sub><br><br>
      <a href="https://hugomachadorodrigues.github.io/DroneBioR/"><img alt="Docs" src="https://img.shields.io/badge/docs-pkgdown-4a8c62?style=flat-square"></a>
      <a href="https://github.com/HugoMachadoRodrigues/DroneBioR/releases"><img alt="Release" src="https://img.shields.io/github/v/release/HugoMachadoRodrigues/DroneBioR?style=flat-square&label=release&color=8a5130"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/HugoMachadoRodrigues/fpcubeR"><img src="assets/logos/fpcubeR-hex.png" width="96" align="left" alt="fpcubeR logo"></a>
      <a href="https://github.com/HugoMachadoRodrigues/fpcubeR"><b>fpcubeR</b></a><br>
      <sub>Download and read the <b>Florida Pasture Cube</b>: fields, 5-day HLS, Sentinel-1 and PRISM composites, drought and hurricane labels.</sub><br><br>
      <a href="https://github.com/HugoMachadoRodrigues/fpcubeR/releases"><img alt="Release" src="https://img.shields.io/github/v/release/HugoMachadoRodrigues/fpcubeR?style=flat-square&label=release&color=8a5130"></a>
      <a href="https://hugomachadorodrigues.github.io/fpcubeR/"><img alt="Docs" src="https://img.shields.io/badge/docs-pkgdown-4a8c62?style=flat-square"></a>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/HugoMachadoRodrigues/PedoGen"><img src="assets/logos/PedoGen-hex.png" width="96" align="left" alt="PedoGen logo"></a>
      <a href="https://github.com/HugoMachadoRodrigues/PedoGen"><b>PedoGen</b></a><br>
      <sub><b>Differentiable models of soil formation</b> written in torch: simulate how a profile develops over thousands of years, fit process rates to measured profiles and follow its classification through time with soilKey.</sub><br><br>
      <a href="https://github.com/HugoMachadoRodrigues/PedoGen/releases"><img alt="Release" src="https://img.shields.io/github/v/release/HugoMachadoRodrigues/PedoGen?style=flat-square&label=release&color=8a5130"></a>
      <a href="https://hugomachadorodrigues.github.io/PedoGen/"><img alt="Docs" src="https://img.shields.io/badge/docs-pkgdown-4a8c62?style=flat-square"></a>
      <a href="https://doi.org/10.5281/zenodo.25297646"><img alt="DOI" src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25297646-1682D4?style=flat-square"></a>
    </td>
  </tr>
</table>

## 🔬 Data and research code

Each repository answers one question and ships the code to reproduce it.

| Project | Question or product | Stack |
| :-- | :-- | :-- |
| [**fpcube**](https://github.com/HugoMachadoRodrigues/fpcube) | Florida Pasture Cube: field-level HLS, Sentinel-1, PRISM, soil, terrain and hazard time series (2016–2026), with validation and a benchmark | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| [**landform-llp**](https://github.com/HugoMachadoRodrigues/landform-llp) | Genetic landform map of the conterminous US, learned from soil-survey map-unit composition with *learning from label proportions* | ![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) |
| [**soil-taxonomy-key-mapping**](https://github.com/HugoMachadoRodrigues/soil-taxonomy-key-mapping) | Can a taxonomic key be mapped? Soil Taxonomy run on 26,726 KSSL pedons under spatial cross-validation | ![R](https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white) |
| [**smap-drydown-evaporative-demand**](https://github.com/HugoMachadoRodrigues/smap-drydown-evaporative-demand) | How do cropland and grassland differ in SMAP soil-moisture drydowns? | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24701643-1682D4?style=flat-square)](https://doi.org/10.5281/zenodo.24701643) |
| [**citrus-et-florida**](https://github.com/HugoMachadoRodrigues/citrus-et-florida) | Evapotranspiration of persistent Florida citrus groves in the huanglongbing era (OpenET, 2000–2025) | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| [**florida-drainage-modeling**](https://github.com/HugoMachadoRodrigues/florida-drainage-modeling) | Does the choice of soil hydraulic data change what a drainage model predicts in Florida? | ![R](https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white) |
| [**soilflux-paper-code**](https://github.com/HugoMachadoRodrigues/soilflux-paper-code) | Analysis code for the continuous CNN1D-PINN pedotransfer function for soil water retention | ![R](https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white) |
| [**autoSpectra-models**](https://github.com/HugoMachadoRodrigues/autoSpectra-models) | Pre-trained OSSL v1.2 spectral models for autoSpectra, archived on Zenodo | ![Zenodo](https://img.shields.io/badge/-Zenodo-1682D4?style=flat-square&logo=zenodo&logoColor=white) |

## 📄 Selected publications

- **AutoRA: an innovative algorithm for automatic delineation of reference areas in support of smart soil sampling and digital soil twins.** *Frontiers in Soil Science*, 2025. [`doi`](https://doi.org/10.3389/fsoil.2025.1557566)
- **autoRA: an algorithm to automatically delineate reference areas. A case study to map soil classes in Bahia, Brazil.** *Land*, 2025. [`doi`](https://doi.org/10.3390/land14030604)
- **Remote and proximal sensors data fusion: digital twins in irrigation management zoning.** *Sensors*, 2024. [`doi`](https://doi.org/10.3390/s24175742)
- **Remote sensing and kriging with external drift to improve sparse proximal soil sensing data and define management zones in precision agriculture.** *AgriEngineering*, 2023. [`doi`](https://doi.org/10.3390/agriengineering5040143)

<sub>Plus five chapters in <i>Pedometrics in Brazil</i> (Springer, 2024). Full list on <a href="https://scholar.google.com/citations?user=vu-Ka7wAAAAJ&hl=en">Google Scholar</a>.</sub>

## 🧰 Toolbox

<p>
  <img alt="Languages and tools" src="https://skillicons.dev/icons?i=r,py,pytorch,tensorflow,js,html,latex,git,githubactions,linux,raspberrypi&perline=11">
</p>

<p>
  <img alt="Shiny" src="https://img.shields.io/badge/Shiny-75AADB?style=flat-square&logo=rstudioide&logoColor=white">
  <img alt="Quarto" src="https://img.shields.io/badge/Quarto-39729E?style=flat-square&logo=quarto&logoColor=white">
  <img alt="QGIS" src="https://img.shields.io/badge/QGIS-589632?style=flat-square&logo=qgis&logoColor=white">
  <img alt="Geostatistics" src="https://img.shields.io/badge/Geostatistics-kriging%20·%20KED-2d5a3d?style=flat-square">
  <img alt="Proximal sensing" src="https://img.shields.io/badge/Proximal_sensing-GPR%20·%20EM38%20·%20gamma-8a5130?style=flat-square">
  <img alt="HYDRUS-1D" src="https://img.shields.io/badge/HYDRUS--1D-soil_water-4a8c62?style=flat-square">
</p>

<p align="center">
  <sub>Open to collaborations on pedometrics, soil spectroscopy, soil hydrology and rangeland remote sensing · <a href="mailto:rodrigues.h@ufl.edu">rodrigues.h@ufl.edu</a></sub>
</p>
