# GEN2007 Fieldwork

## Introduction

In our field monitoring work, we organized our dataset in a systematic and reusable way so that future cohorts can understand the dataset, repeat the analysis, and extend the work if needed.

<p align="center">
  <img src="images/restored-site.png" alt="Restored Site" width="700">
</p>

<p align="center"><em>(Fig 1. Restored Site)</em></p>

Each site is 20 m x 20 m. The site is divided using transects to form a regular sampling grid. For canopy cover, soil measurements, and herbaceous cover, each recorded point represents a position along a transect. For DBH measurements, the data are organized by plots. Each plot may contain multiple trees, and each tree may contain one or more stems.

<p align="center">
  <img src="images/site-formulation.png" alt="Site formulation" width="400">
</p>

<p align="center"><em>(Fig. 2 Site formulation)</em></p>

The site formulation diagram (Fig. 2) shows how each 20 m x 20 m site was divided into transects and sampling points. Coordinates are recorded using x_m and y_m, where values represent the position of each sampling point within the site.

### Canopy Cover

The canopy cover sheet records canopy readings at each sampling point along the transects. Each point has four canopy readings, and the mean canopy cover is calculated as canopy_mean_pct. These data can be used to compare canopy cover between sites and to create spatial heatmaps of canopy structure.

| Column name       | Description                                                       |
| ----------------- | ----------------------------------------------------------------- |
| site_id           | Site identifier, such as Site 3 or Site 6                         |
| cover_type        | Type of cover recorded; in this sheet, this is canopy             |
| recorded_point_id | Point ID combining transect number and point number, such as T1.1 |
| transect_no       | Transect number within the site                                   |
| recorded_point_no | Sampling point number along the transect                          |
| x_m               | X-coordinate of the sampling point in metres                      |
| y_m               | Y-coordinate of the sampling point in metres                      |
| canopy_r1_pct     | First canopy cover reading, in percent                            |
| canopy_r2_pct     | Second canopy cover reading, in percent                           |
| canopy_r3_pct     | Third canopy cover reading, in percent                            |
| canopy_r4_pct     | Fourth canopy cover reading, in percent                           |
| canopy_mean_pct   | Mean canopy cover percentage calculated from the readings         |
| notes             | Additional notes about the record                                 |

### Soil Measurement

The soil sheet records soil moisture and soil temperature at each sampling point. Two sets of readings are included: standard readings and high-clay readings. These variables can be compared between sites and mapped spatially using the sampling coordinates.

| Column name             | Description                                                              |
| ----------------------- | ------------------------------------------------------------------------ |
| site_id                 | Site identifier                                                          |
| transect_no             | Transect number within the site                                          |
| recorded_point_no       | Sampling point number along the transect                                 |
| x_m                     | X-coordinate of the sampling point in metres                             |
| y_m                     | Y-coordinate of the sampling point in metres                             |
| standard_moisture_pct   | Soil moisture reading using the standard setting, in percent             |
| standard_temperature_c  | Soil temperature reading using the standard setting, in degrees Celsius  |
| high_clay_moisture_pct  | Soil moisture reading using the high-clay setting, in percent            |
| high_clay_temperature_c | Soil temperature reading using the high-clay setting, in degrees Celsius |
| notes                   | Additional notes about the record                                        |

### DBH

The DBH sheet records tree and stem-level measurements. Each row represents one measured stem. The treeid column allows stems belonging to the same tree to be grouped together, while stemid identifies each individual stem. The average DBH value is stored in avg and is used in later analysis to calculate basal area and vegetation structure.

| Column name | Description                                                |
| ----------- | ---------------------------------------------------------- |
| site        | Site identifier                                            |
| plot        | Plot number within the site                                |
| stemid      | Unique stem identifier                                     |
| treeid      | Tree identifier; multiple stems may share the same tree ID |
| tree_nr     | Tree number within the plot                                |
| species     | Recorded species name                                      |
| d1 (mm)     | First DBH measurement, in millimetres                      |
| d2 (mm)     | Second DBH measurement, in millimetres, where available    |
| avg         | Average DBH value, in millimetres                          |
| notes       | Additional notes about the record                          |

### Herbaceous Cover

The herbaceous cover sheet records ground vegetation cover at intervals along each transect. Several readings may be taken at each interval, and the average cover is stored in avg. This sheet can be used to compare ground-layer vegetation between sites.

| Column name | Description                                                                |
| ----------- | -------------------------------------------------------------------------- |
| site        | Site identifier                                                            |
| transact    | Transect number; this column likely refers to transect                     |
| interval    | Sampling interval along the transect                                       |
| reading1    | First herbaceous cover reading, in percent                                 |
| reading2    | Second herbaceous cover reading, in percent                                |
| reading3    | Third herbaceous cover reading, in percent, where available                |
| reading4    | Fourth herbaceous cover reading, in percent, where available               |
| avg         | Average herbaceous cover percentage calculated from the available readings |
| id          | Unique record ID                                                           |
| notes       | Additional notes about the record                                          |

## Data Analysis

The analysis in this project is mainly conducted using Python, but the dataset is also suitable for analysis in R or other statistical software. The Python notebook reads the Excel sheets, cleans column names, standardizes site labels, converts measurement columns into numeric values, and calculates summary variables for comparison between sites.

For canopy and soil data, the analysis uses the recorded x_m and y_m coordinates to produce spatial heatmaps and site-level summaries. For DBH data, the notebook calculates DBH-based structural metrics, including basal area, stem density, tree density, DBH class distribution, and species diversity. For herbaceous cover, the average cover values can be summarized by site or visualized spatially in a similar way to the canopy and soil data.

## Futurework

One advantage of using Python for this project is that the workflow can be extended beyond basic data cleaning and visualization. Because Python has strong support for machine learning libraries, in this project, we ran out of time to train a machine learning model (can utilise Streamlit to deploy the machine learning model for instant demonstration to the local communities). Having said that, we sincerely hope future cohorts can build on this dataset to develop machine learning models that make the analysis more efficient and provide more practical feedback for restoration communities. 😊

Feel free to ama on the GitHub repo for this project!

<p align="center"><em>Enjoy your Sabah Trip!</em></p>
