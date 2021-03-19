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
Finland is famous of its capability to operate airports without breaks due to weather hazards all around year and one vital factor for this result is FMI's long experience in wintery weather forecasting. FMI has now developed a family of Winter Weather forecast products.  Winter Weather Precipitation Type is an ensemble forecast for precipitation type over the Europe domain at the surface level. It don't only give the probability of precipitation, it also gives the probability of the typy of the precipitation.  
This product is easy to interpret for the users across European Airport maintenance and it will also deliver benefits airspace management including. Gridded files and if desired also point forecasts are available via a Yellow Profile Light SWIM compliant HTTP endpoint enabling interoperability with other aviation systems.

### 2. Purpose/Intended Use of the Product and Recommendations
Through providing a single view of Precipitation Type Ensemble Forecast across Europe, the product is intended to allow user to identify areas of different kind precipitation types and the probability of those types. It is also possible to get forecast only to a single point like an airport. The product consists of a set of six precipitation type forecasts and validity times ranging from 0 out to 120 hours ahed. Each forecast consists of numerical values arranged on a regular latitude/longitude grid, indicating the probability of the precipitation in percentage. The precipitation type classes are described in the table below

| Type | Form |
| --- | --- |
| snow | solid |
| sleet | solid and liquid | 
| rain | liquid |
| drizzle | liquid, small droplets |
| freezing drizzle | liquid, small drops, below freezing point |
| freezing rain | liquid, below freezing point |

### 3. Product Audience and Users
Winterly weather can be a show blocker in airport activities. It is important for airport maintenance and air traffic control to know about winter weather conditions in order to be able to schedule right kind activities in right time. Flight planners can also benefit from this kind of weather information, when they know beforehand if they need to reserve extra time for necessary activities due to wintery weather.  The information can also be used by Air Traffic Management by enabling them to better anticipate potential constraints and anticipate traffic flow; enhancing predictability.

### 4. Product Coverage




It is post-processed information from ECMWF input data and it is intended to air traffic planner, airport maintenance, air traffic control, airlines and pilots to help and prepare for Winter weather conditions. 



Precipitation type forecast is calculated from ECMWF's model-level data with calculation formulas that are developed in FMI.
Data is available in gridded (GRIB2) format as well as point forecast for any location in the European domine. Precipitation Type-forecast time step is 3h, length of the forecast is 120h and update is twice a day.




To get data for your use, you need an ApiKey. ApiKey is available by contacting ilmailu@fmi.fi and concluding an agreement with FMI.
Detailed instructions how to get data is available in FMI GitHug 
https://github.com/fmidev/smartmet-plugin-download/wiki/SmartMet-plugin-download


### 5. Product Data Source
### 6. Product Examples




