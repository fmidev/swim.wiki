# FMI Winter Weather
## Precipitation Type ensemble forecast 

| Information category | Description |
| --- | --- |
| Document Name | **Product Description Document for Precipitation Type Ensemble Forecast** |
| Document Objectives | This document is intended to serve as quick overview of the product and some guidelines to be able to use Precipitation Type ensemble forecast in aeronautical context |
| Document Provider | FMI |
| Document Version and Date | V 0.1, March 2021 |
| Associated Documents | Product Technical Document,Product Training Document |


| Information category | Description |
| --- | --- |
| Product Name | **Precipitation Type Ensemble Forecast** |
| Product Development Project | SESAR-IP068 |
| Product Application Domain | Weather Hazard for Aviation |
| Product Status | Forecast |
| Product Consolidator | FMI |
| Product Feedback and Contact | ilmailu@fmi.fi |

### 1. Product Summary 
Winter Weather Precipitation Type is an ensemble forecast for precipitation type over the Europe area at the surface level. It is post-processed information from ECMWF input data and it is intended to air traffic planner, airport maintenance, air traffic control, airlines and pilots to help and prepare for Winter weather conditions. 

### Data
Precipitation type forecast is calculated from ECMWF's model-level data with calculation formulas that are developed in FMI.
Data is available in gridded (GRIB2) format as well as point forecast for any location in the European domine. Precipitation Type-forecast time step is 3h, length of the forecast is 120h and update is twice a day.

### Data availability
To get data for your use, you need an ApiKey. ApiKey is available by contacting ilmailu@fmi.fi and concluding an agreement with FMI.
Detailed instructions how to get data is available in FMI GitHug 
https://github.com/fmidev/smartmet-plugin-download/wiki/SmartMet-plugin-download

### Parameters
Ensemble forecast has 6 classes for precipitation: 
* snow (solid) 
* sleet (solid and liquid)
* rain (liquid) 
* drizzle (liquid, small droplets)
* freezing drizzle (liquid, small drops, below freezing point)
* freezing rain (liquid, below freezing point)

The probability of precipitation is expressed as a percentage


