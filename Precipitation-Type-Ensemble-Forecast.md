
## Product Description Document

| Information category | Description |
| --- | --- |
| Document Name | **Product Description Document for Precipitation Type Ensemble Forecast** |
| Document Objectives | This document is intended to serve as quick overview of the product and some guidelines to be able to use Precipitation Type ensemble forecast in aeronautical context |
| Document Provider | FMI |
| Document Version and Date | V. 01 2021-03-31 |
| Associated Documents | Technical Document for Winter Weather Precipitation Type Ensemble Forecast |



| Information category | Description |
| --- | --- |
| Product Name | **Precipitation Type Ensemble Forecast** |
| Product Development Project | SESAR-IP068 |
| Product Application Domain | Weather Hazard for Aviation |
| Product Status | Forecast |
| Product Consolidator | FMI |
| Product Feedback and Contact | ilmailu@fmi.fi |

### 1. Product Summary 
Finland is famous for its capability to operate airports throughout the year without disruptions due to weather. One of the key factors behind this achievement is FMI’s long experience on winter weather forecasting. FMI has now developed a family of Winter Weather forecast products. A member of this family, Winter Weather Precipitation Type, is an ensemble forecast for precipitation type over Europe at the surface level. In addition to the probability of precipitation, it also includes forecasts on the probability of the type of the precipitation.

Extremely beneficial, easily interpretable forecast for users across Europe, especially to support airport maintenance and ATM operations. The information is available in grid files as well as point data and it’s provided via a Yellow Profile SWIM compliant HTTP endpoint enabling interoperability with other aviation systems.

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
Winterly weather can be a show blocker in airport activities. It is important for airport maintenance and air traffic control to know about winter weather conditions in order to be able to schedule right kind activities in right time. Flight planners can also benefit from this kind of weather information, when they know beforehand if they need to reserve extra time for necessary activities due to wintery weather.  The information can also be used by Air Traffic Management by enabling them to better anticipate potential constraints and anticipate traffic flow, enhancing predictability.

### 4. Product Coverage
#### **Area - Domain and Horizontal resolution**
The product covers the area between 22.00° N to 70.00° N and 25.00° W to 45.00° E, with a horizontal resolution 16 km x 16 km. This includes Europe and Part of North Atlantic and northern Africa. The data coverage area is illustrated in Figure 1.


![Data coverage area](https://user-images.githubusercontent.com/79456363/111999119-57eaf980-8b25-11eb-8858-cb9a5234d4be.jpg)

Figure 1. The data coverage area
#### **Timesteps**
Precipitation Type -forecast time step is three hours, length of the forecast is 120 hours and forecast will update twice a day.

### 5. Product Data Source
Precipitation Type Ensemble Forecast is post-processed information from ECMWF's model-level data. The FMI has developed the equations needed for post processing over the years.

### 6. Product Examples
Examples of a forecast from the product is shown in Figure 2 and Figure 3


![](https://user-images.githubusercontent.com/79456363/111767526-82cc1800-88af-11eb-8f32-af8021f3f58f.jpg)

Figure 2. Map example of a Precipitation Type Ensemble Forecast (rain and snow)




![Poin forecast example](https://user-images.githubusercontent.com/79456363/111771138-fbcd6e80-88b3-11eb-8f7f-00a1517beba4.jpg)

Figure 3. Point forecast example of a Precipitation Type Ensemble Forecast


## Product Technical Document 

| Information category | Description |
| --- | --- |
| Document Name | **Technical Document for Winter Weather Precipitation Type Ensemble Forecast** |
| Document Objectives | This document provides the information needed to set-up the integration of the Precipitation Type Ensemble Forecast in some working platforms |
| Document Targeted Readers | Technical IT services or users that will do the installation of the system |
| Document Provider | FMI |
| Document Version and Date | V.01 2021-03-31 |
| Associated Documents | Product Description Document for Precipitation Type Ensemble Forecast |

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

### 2. Product Filenames, Attributes, File Sizes and Frequencies

* Access URL for the product over an area: https://data.fmi.fi/fmi-apikey/APIKEY/download?producer=wwi&timestep=data&param=ProbabilityOfPrecFormDrizzle,ProbabilityOfPrecFormRain,ProbabilityOfPrecFormSleet,ProbabilityOfPrecFormSnow,ProbabilityOfPrecFormFreezingDrizzle,ProbabilityOfPrecFormFreezingRain&format=GRIB2
* Access URL for the product to a point: https://data.fmi.fi/fmi-apikey/APIKEY/timeseries?producer=wwi&param=ProbabilityOfPrecFormDrizzle,ProbabilityOfPrecFormRain,ProbabilityOfPrecFormSleet,ProbabilityOfPrecFormSnow,ProbabilityOfPrecFormFreezingDrizzle,ProbabilityOfPrecFormFreezingRain,latitude,longitude,utctime&latlon=62,24&format=json&timestep=data&starttime=data&endtime=data. 
* The model run is updated twice per day, at 00 UTC and 12 UTC.
** The forecast will become available at approximately 09 and 21 EEST.

### 3. Product Formats and Conventions

* Format is GRIB2
* There are 41 timesteps at 3h interval.

### 4. Product Availability, History and Evolutions

* The product is based on the ECMWF model, but the actual parameters are created using [FMI HIMAN](https://github.com/fmidev/himan) postprocessing software. Note: these parameters do not have a GRIB2 id match.

### 5. Product Access and Archive

* The products will be available to SWIM end consumer users to collect at any time. The files collected will always be the current file; that is the latest file to be available successfully at the endpoint.
* Users will need to request an API key to access the data by requesting access to the service: send an e-mail to ilmailu@fmi.fi
* Previous eight model runs are available for access. These can be requested by using the [origintime](https://github.com/fmidev/smartmet-plugin-download/wiki/SmartMet-plugin-download#origintime) request parameter.

### 6. Product Related Documents and References - onko olemassa?

* [Full documentation for download service API](https://github.com/fmidev/smartmet-plugin-download/wiki/SmartMet-plugin-download)
