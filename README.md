# Water demand simulator — Aconcagua river basin

[![Article](https://img.shields.io/badge/Article-10.1016%2Fj.ecohyd.2026.100843-B31B1B.svg)](https://doi.org/10.1016/j.ecohyd.2026.100843)
[![Dataset DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18603158.svg)](https://doi.org/10.5281/zenodo.18603158)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Launch simulator](https://img.shields.io/badge/Launch-simulator-257DE0.svg)](https://lvsantarosa.github.io/aconcagua-simulador/)

**Authors:**
* **Lucas Vituri Santarosa** <sup>1,\*</sup> · [ORCID 0000-0001-7180-7715](https://orcid.org/0000-0001-7180-7715)
* **Cesar de Oliveira Ferreira Silva** <sup>2</sup> · [ORCID 0000-0002-5152-6497](https://orcid.org/0000-0002-5152-6497)

<sup>1</sup> Escuela de Agronomía, Facultad de Ciencias Agronómicas y de los Alimentos, Pontificia Universidad Católica de Valparaíso, Quillota, Chile
<sup>2</sup> Centro de Estudos Ambientais (CEA), Universidade Estadual Paulista (UNESP), Rio Claro, São Paulo, Brazil
<sup>\*</sup> Corresponding author: lucas.vituri@pucv.cl

---

> [!NOTE]
> **En castellano.** Este repositorio contiene un simulador interactivo de la demanda de
> agua de la fruticultura en la cuenca del río Aconcagua, Chile, construido sobre
> evapotranspiración medida por satélite y publicada entre 2014 y 2024. La herramienta
> está íntegramente en castellano y se puede usar aquí:
> **[lvsantarosa.github.io/aconcagua-simulador](https://lvsantarosa.github.io/aconcagua-simulador/)**.
> Este README documenta el repositorio en inglés, como los demás repositorios de los
> autores; la página en sí no cambia de idioma.

## Overview

This repository is the **science-communication companion** to the study **"Assessment of structural water stress in semi-arid agricultural basins using high-resolution evapotranspiration mapping"**, published in *Ecohydrology & Hydrobiology* (2026), https://doi.org/10.1016/j.ecohyd.2026.100843.

It is an interactive tool, in Spanish, about the water demand of fruit growing in the Aconcagua River Basin, Chile. It lets the reader explore the observed evapotranspiration of the whole basin and its land uses year by year between 2014 and 2024, and adjust the perennial-crop area and the proportions between species to see the volume consumed per crop and against the valley's ecological flow.

It is built on actual evapotranspiration (ET<sub>a</sub>) estimated with the **SAFER** algorithm from **Landsat** imagery and **ERA5-Land** forcing, published and peer-reviewed. **No figure on the page was estimated for the simulator**: all of them come from the article's result files and from the databases cited below.

### Key Highlights
* Per-hectare evapotranspiration barely moves while precipitation varies by a factor of 4.7 — what doubles is the share that must come from irrigation.
* Crop substitution is a weak lever; irrigated area is the strong one, and the method's uncertainty band is wider than either.
* Relative comparisons between scenarios are far more reliable than absolute volumes, and the tool states which is which in every verdict.

> [!WARNING]
> **This is transparent accounting, not a hydrological model.** It does not close a mass
> balance, does not route streamflow and does not predict future availability. The
> published uncertainty band (−28%/+43%, Monte Carlo resampling of the algorithm's
> coefficient pair) is **wider than any lever the user can move**: at the 2021 reference
> it spans −80/+122 hm³ against −28 hm³ for a 10% area reduction. That does not
> invalidate comparisons between scenarios — both are computed with the same
> coefficients — but it does forbid reading any absolute volume as a closed figure.
> See [Limitations](#limitations).

---

## What it shows

The finding that structures the tool is in the data itself: **what each hectare of orchard evaporates barely moves**, even though precipitation varies by a factor of 4.7 between the driest year (2021, 121 mm) and the wettest (2024, 565 mm). What doubles is the share that must come from irrigation.

| Year | Precipitation | ET<sub>a</sub> per hectare | Net requirement | Ecological-flow deficit (Romeral) |
|---|---:|---:|---:|---:|
| 2024 | 565 mm | 929 mm | **364 mm** | 0 hm³ |
| 2023 | 347 mm | 889 mm | 542 mm | 13 hm³ |
| 2019 | 160 mm | 868 mm | 707 mm | **85 hm³** |
| 2021 | 121 mm | 865 mm | **744 mm** | 47 hm³ |

That is the structural stress of the article's title: irrigation absorbs the climatic variability, and the ecological flow pays the difference.

**Per hectare and not as basin volume, on purpose.** Although the simulator uses the perennial area observed year by year by MapBiomas Chile (class 36), the opening figure stays in intensity (mm/ha) because that is what isolates the finding without mixing per-hectare demand with changes in cover — including the 2021–2022 drop, which could be due to reclassification between perennial and annual crops. Volumes in hm³ appear in the observed-balance and scenario tabs, where the area is declared explicitly.

## How it works

Transparent accounting, not a hydrological model:

```
V_i = area_i (ha) × ETa_i (mm/year) × 10          → m³
V_net = Σ area_i × max(ETa_i − P, 0) × 10         → m³
```

`1 ha × 1 mm = 10 m³`. The result is displayed in hm³ (= Mm³).

### The levers and their real strength

Taking 2021 as the reference (the driest year, consumption 285 hm³):

| Lever | Effect on consumption |
|---|---:|
| Method's uncertainty band | **−80 / +122 hm³** |
| Dry year against wet year | +125 hm³ of net requirement |
| Reduce irrigated area by 10% | −28 hm³ |
| Take avocado from 35.5% to 10% of the area | −11 hm³ |

Species substitution is a weak lever: the ET<sub>a</sub> difference between the highest- and the lowest-consuming crop (150 to 195 mm/year depending on the year) is of the same order as the spatial variability within each crop (±110 to ±140 mm). The tool says so explicitly when you move those controls.

Note that the uncertainty band is wider than any of the levers. That does not invalidate the comparison between scenarios, for the reason in the next section, but it does prevent reading the absolute volume as a closed figure.

### Why relative figures are more reliable than absolute ones

The published uncertainty (−28%/+43%, Monte Carlo resampling of the algorithm's coefficient pair) affects the **absolute volume**. It does not affect the **ratio between two scenarios** in the same way, because both are computed with the same coefficients: if only the area changes, the percentage change is arithmetic and exact. The simulator distinguishes the two cases in every verdict.

## Design decisions that affect the honesty of the result

- **Proportions, not absolute areas.** The fruit-orchard cadastre is a *sample* (32,928 ha, 4.5% of the basin's 733,381 ha), not the productive universe. The two available sources differ by 11% in the total but agree within 3 percentage points on the proportions. Working in proportions makes the result immune to that choice.
- **Same colours across bars and map.** In the balance tab, the three main uses (natural vegetation, annual crop and perennial crop) keep a fixed order and colour across years, both in the evapotranspiration bars and in the annual MapBiomas map. The map is served as a transparent PNG with crisp edges, and the basin outline is drawn in SVG so it adapts to the light and dark themes.
- **Juxtaposition, not causality.** Agricultural consumption and the ecological-flow deficit are shown together and in the same units, but the tool does not claim that one causes the other: streamflow also depends on snow, groundwater, reservoirs and non-agricultural abstractions.

## Three tabs, three questions

| | |
|---|---|
| **1 · Explicación** (Explanation) | Where the figures come from and what they mean. The intensity chart, in millimetres per hectare, that isolates the article's finding. |
| **2 · Balance de la cuenca** (Basin balance) | What was observed: the evapotranspiration of the **whole** basin split by land use (three main uses and the remainder), the annual basin ET<sub>a</sub> map (SAFER), the complementary MapBiomas land-use map with year-on-year change (gain of natural or agricultural area), and the monthly hydrograph of the headwaters (Chacabuquito) and the valley (Romeral) against the reference ecological threshold. There is no scenario here. |
| **3 · Escenarios** (Scenarios) | The counterfactual: move the perennial area and its split between species, and compare with what actually happened. |

The tab travels in the link (`#t=balance&y=2021`), so a specific view can be linked.

## Scope: the whole basin, from the evapotranspiration side

The page no longer accounts for orchards alone. By crossing the annual MapBiomas classification with the article's ET<sub>a</sub> rasters, **100% of the basin is allocated** — 729,781 ha with data, 99.5% of the official boundary — and each class carries its measured ET<sub>a</sub>, not an assumed one.

| Land use (2021) | Area | ET<sub>a</sub> | Volume |
|---|---:|---:|---:|
| Natural vegetation | 371,283 ha | 420 mm | 1,558 hm³ |
| Perennial crop | 49,943 | **852** | 426 |
| Annual crop (19 + 21) | 36,984 | **704** | 260 |
| Other uses and bare soil | 271,571 | 155 | 422 |
| **Total** | **729,781** | | **2,666** |

Agriculture is ~26% of the basin's evapotranspiration on ~12% of its area.

**What this is not: a water balance.** It allocates the observed evapotranspiration; it does not resolve storage, runoff or recharge, and precipitation remains a single basin-mean value per year, which includes the mountain range. The ET/precipitation ratio compares two observations; it does not close an equation. The Romeral streamflow is shown as an observed reference, not as the other side of a balance.

**And even so, the ratio says something.** It goes from **0.73 in 2024**, the wettest year, to **3.02 in 2021**, the driest: that year the basin evapotranspired three times its annual precipitation, and the difference came from snow, from the subsurface and from the reservoirs. While precipitation varies by a factor of 3.5 between years (1,169 to 4,126 hm³), evapotranspiration barely moves (2,631 to 3,132 hm³, ±9%). That rigidity is the structural stress of the article's title, seen at basin scale.

## Limitations

- It is not a hydrological model: it does not resolve mass balance, does not route streamflow and does not predict future availability.
- `ETa − P` is a first-order approximation of the net irrigation requirement. It does not subtract runoff or interception, nor the time lag between precipitation and demand, and it does not account for water stored in the soil.
- The per-crop ET<sub>a</sub> values were observed under current management and at current locations. Moving a crop to where another one grows today would not reproduce exactly the same ET<sub>a</sub>.
- The MapBiomas perennial area at 30 m carries real commission and omission against urban areas, bare soil and temporary crops in a narrow, mosaic valley. The **trend** is more reliable than the absolute value.
- The monthly product of version 1 of the dataset diverges from the daily one in months with no Landsat scene. This simulator uses the annual totals, which are not affected by that defect.

## Annual series of area and land use (MapBiomas Chile)

**The data.** MapBiomas Chile, Collection 3 (1996–2025), Landsat 30 m, public asset
`projects/mapbiomas-chile/assets/LULC/COLLECTION-03/CLASSIFICATIONS/FINAL/classification-final/classification-final-4`,
clipped to the official basin boundary (`ACG.shp`) and weighted by latitude (`cos(lat)`).

In Collection 3, agriculture is no longer grouped in the old class 18: it is split into **perennial crop** (class 36: orchards and vineyards), **temporary crop** (class 19), **use mosaic** (class 21) and **pasture** (class 15). The scenarios' base area takes class 36 directly, year by year (49,017 to 52,932 ha); from the CIREN-Odepa fruit cadastre only the relative proportions between species are kept, because MapBiomas does not distinguish avocado from table grape. In tab 2, the uses are grouped into natural vegetation (3, 12, 63, 66), annual crop (19 + 21), perennial crop (36) and other uses and bare soil, with the same colour code in the bars and in the map.

## Repository contents

```
index.html                     the complete application, no dependencies
data/datos.js                  all the data, already packaged (generated)
assets/eta_2014.png … eta_2024.png         annual maps of actual ETa for the whole basin
assets/usos_2014.png … usos_2024.png       annual MapBiomas land-use maps
assets/cambios_2015.png … cambios_2024.png year-on-year land-use change
assets/social.png              link-sharing preview image
CITATION.cff                   machine-readable citation metadata (GitHub "Cite this repository")
CITATION.bib                   BibTeX entries for the article, the dataset and this tool
LICENSE                        MIT license (code)
LICENSE-DATA                   CC BY 4.0 (data and text)
```

Eight files and thirty-three images. **This repository is the communication piece, not the analysis.** The processing that produces `datos.js` and the maps — downloading MapBiomas through Earth Engine, crossing it with the ET<sub>a</sub> rasters, aggregating by land-use class — is not published here. Its traceability lies in the article and in the Zenodo dataset, both cited below, which are the sources anyone needs in order to redo or audit the figures.

### One single file, on purpose

`index.html` carries the CSS and the JavaScript inside it instead of splitting them into `css/` and `js/`. This is not carelessness: it means the page works with no server, no network and nothing installed, by downloading the repository as a zip and double-clicking. For a communication tool that may end up in a classroom without internet, that is worth more than the convention.

### Viewing the page

Open `index.html` directly in the browser, or serve it:

```
python -m http.server 8000
```

The data lives in a `.js` and not in a `.json` precisely so that opening the file by double-click works: from `file://` the browser blocks `fetch()` of local files, but `<script src>` does load.

---

## Publication

The page is static: GitHub Pages serves it as it is, compiling nothing. In *Settings → Pages*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.

> [!IMPORTANT]
> If the repository changes name or account, the absolute URLs in `index.html`
> (`canonical`, `og:url`, `og:image`) must be updated by hand: the preview meta tags do
> not accept relative paths, and a stale URL leaves the shared link without its image.

### Links to a specific scenario

The state travels in the URL fragment, so a scenario can be sent rather than a blank simulator. The «Copiar enlace» (*Copy link*) button does it for you.

```
#y=2021&a=100                              year 2021, current area
#y=2024&a=140&p=10,30,20,20,20             2024, +40% area, different mix
```

`y` is the year, `a` the percentage of the current area (10 to 200) and `p` the per-crop proportions in the order of the table, normalised to 100%. If the composition is the current one, `p` is omitted. A link carrying a scenario opens the panel directly.

---

## How to cite

This work comprises three citable objects. Please cite the **article**, and also the **dataset** or this **tool** where you use them directly.

**1. Peer-reviewed article**

> Santarosa, L. V., & Silva, C. O. F. (2026). Assessment of structural water stress in semi-arid agricultural basins using high-resolution evapotranspiration mapping. *Ecohydrology & Hydrobiology*, 26(4), 100843. https://doi.org/10.1016/j.ecohyd.2026.100843

**2. ET<sub>a</sub> dataset (Zenodo, CC BY 4.0)**

> Santarosa, L. V., & Silva, C. O. F. (2026). *High-resolution actual evapotranspiration dataset for the Aconcagua River Basin, Chile (SAFER / Landsat / ERA5-Land, 2014–2024)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.18603158

**3. This simulator (MIT)**

> Santarosa, L. V., & Silva, C. O. F. (2026). *Simulador de demanda hídrica — cuenca del río Aconcagua* [Software]. https://github.com/lvsantarosa/aconcagua-simulador

BibTeX entries for all three are provided in [`CITATION.bib`](CITATION.bib) — download the file and use **File → Import…** in Zotero, or drag it into your library. GitHub's *Cite this repository* button (powered by [`CITATION.cff`](CITATION.cff)) also exports APA and BibTeX directly.

---

## Data sources

The page opens with these same references in APA, before any control, together with the note that delimits what the tool is and is not.

* Santarosa, L. V., & Silva, C. O. F. (2026). *High-resolution actual evapotranspiration dataset for the Aconcagua River Basin, Chile (SAFER / Landsat / ERA5-Land, 2014–2024)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.18603158 (CC BY 4.0)
* Dirección General de Aguas. (n.d.). *Información hidrométrica y de caudales* [Data set]. Ministerio de Obras Públicas, Chile. https://dga.mop.gob.cl/
* Oficina de Estudios y Políticas Agrarias, & Centro de Información de Recursos Naturales. (n.d.). *Catastro frutícola CIREN-Odepa* [Data set]. Ministerio de Agricultura, Chile. https://www.odepa.gob.cl/estadisticas-del-sector/catastros-fruticolas
* MapBiomas Chile, Collection 3. https://chile.mapbiomas.org/

---

## Related repository

The Google Earth Engine workflow that produced the ET<sub>a</sub> dataset behind this simulator is published separately at [lvsantarosa/HRes_ETa_SAFER_Aconcagua](https://github.com/lvsantarosa/HRes_ETa_SAFER_Aconcagua).

---

## License

Code under [MIT](LICENSE). Data and text under [CC BY 4.0](LICENSE-DATA), citing the article.

Streamflow and ecological-flow thresholds: Dirección General de Aguas (DGA), Chile. Fruit-growing areas: ODEPA/CIREN fruit cadastre, as cited in the article.

## Contact

Lucas Vituri Santarosa — Escuela de Agronomía, Facultad de Ciencias Agronómicas y de los Alimentos, Pontificia Universidad Católica de Valparaíso, Quillota, Chile · lucas.vituri@pucv.cl
