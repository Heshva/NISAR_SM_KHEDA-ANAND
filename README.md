# NISAR Soil Moisture Change Analysis: Anand and Kheda

![Data](https://img.shields.io/badge/Data-NISAR%20L4%20Soil%20Moisture-blue)
![Software](https://img.shields.io/badge/Software-QGIS-green)
![Resolution](https://img.shields.io/badge/Resolution-100%20m-orange)
![Region](https://img.shields.io/badge/Region-Gujarat%2C%20India-lightgrey)

A QGIS workflow that compares monsoon (22 August 2026) and post-monsoon (14 November 2026) surface soil moisture in Anand and Kheda districts, using the NISAR L4 Operational Soil Moisture product.

![Soil moisture change](NISAR_SM_KHEDA-ANAND/maps/Soil_Moisture_Change.png)

## Overview

NISAR (NASA-ISRO Synthetic Aperture Radar) is a joint L-band and S-band radar mission. Its L4 soil moisture product gives 100 m estimates of water in the soil surface, produced by NRSC, ISRO.

This project asks:

1. How did surface soil moisture differ between the two dates?
2. How much of each district became drier or wetter?


## Workflow

```
NISAR L4 soil moisture          District boundaries
     (Bhoonidhi)                       |
          |                            |
          +-------------+--------------+
                        |
            Clip to districts, reproject
                        |
            Clean NoData, align grids
                        |
          +-------------+--------------+
          |                            |
     Change map                  District means
  (November - August)                  |
          |                            |
 Drier / wetter classes                |
          |                            |
          +-------------+--------------+
                        |
               Maps and statistics
```

## Key results

| Metric | Anand | Kheda |
|---|---|---|
| August mean (m³/m³) | 0.372 | 0.298 |
| November mean (m³/m³) | 0.215 | 0.175 |
| Mean change (m³/m³) | -0.157 | -0.123 |
| Median change (m³/m³) | -0.190 | -0.104 |
| Drier (%) | 75.5 | 71.3 |
| Little change (%) | 18.8 | 23.4 |
| Wetter (%) | 5.7 | 5.3 |
| District area compared (%) | 80.3 | 80.7 |

- Both districts were drier in November, with a relative fall of about 41-42% in mean soil moisture.
- Anand was wetter on both dates and had the larger absolute drop.
- The transition out of the monsoon is a likely explanation, but rainfall and irrigation were not analysed.

Full table: [result_stats.csv](NISAR_SM_KHEDA-ANAND/results/result_stats.csv)

## Maps

| Monsoon: 22 August 2026 | Post-monsoon: 14 November 2026 |
|---|---|
| ![August](NISAR_SM_KHEDA-ANAND/maps/Soil_Moisture_22ndAug.png) | ![November](NISAR_SM_KHEDA-ANAND/maps/Soil_moisture_14thNov.png) |

## Data

| Dataset | Description | Source |
|---|---|---|
| NISAR L4 Operational Soil Moisture | 100 m raster | [Bhoonidhi, NRSC/ISRO](https://bhoonidhi.nrsc.gov.in/bhoonidhi/home.html) |
| District boundaries | Gujarat, 2011 | [HindustanTimesLabs](https://github.com/HindustanTimesLabs/shapefiles/tree/master/state_ut/gujarat/district) |
| Basemap | OpenStreetMap | [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) |

Scenes used:

- August: `NISAR_S4_PR_VSSM_028_135_D_077_2500_CRNA_A_20260822T134949_20260822T135025_P00500_M_F_I_001_100m`
- November: `NISAR_S4_PR_VSSM_035_135_D_077_3700_CRNA_A_20261114T134950_20261114T135026_P00500_M_F_I_001_100m`

Source data are not included in this repository.

## Repository structure

```
├── README.md
└── NISAR_SM_KHEDA-ANAND/
    ├── maps/       Exported maps
    ├── qgis/       QGIS project file
    └── results/    District statistics (CSV)
```

## Quick start

1. Clone or download this repository.
2. Download the two NISAR scenes from Bhoonidhi (free registration or login may be needed) and obtain the district boundaries.
3. Follow the processing steps above.
4. Open the project in `NISAR_SM_KHEDA-ANAND/qgis/` and point any missing layers to your files.

## Conventions

- **Units:** volumetric soil moisture, m³/m³.
- **Change:** November minus August. Negative means drier.
- **Little change:** within ±0.05 m³/m³.
- **CRS:** WGS 84 / UTM zone 43N (EPSG:32643).

## Limitations

- Two single-date observations are compared, not seasonal averages.
- About 20% of each district lacks data on both dates and is excluded.
- The August data has a straight-edged discontinuity that may affect the west-east contrast.
- Results have not been validated with ground measurements.

## Citation and acknowledgements

If you use this work, please cite:

> Heshva (2026). NISAR Soil Moisture Change Analysis: Anand and Kheda. GitHub. https://github.com/Heshva/NISAR_SM_KHEDA-ANAND

NISAR is a joint NASA-ISRO mission. Soil moisture data courtesy of NRSC/ISRO.

## Feedback

This is a beginner learning project. Suggestions and corrections are welcome through the repository's Issues tab.
