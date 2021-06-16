## Product Description Document

| Information category | Description |
| --- | --- |
| Document Name | **Product Description Document for Winter Weather Index for Aircrafts with the de icing systems** |
| Document Objectives | This document is intended to serve as quick overview of the product and some guidelines to be able to use Winter weather Index forecast for aviation (airplanes with the de-icing systems)|
| Document Provider | FMI |
| Document Version and Date | V. 01 2021-06-15 |
| Associated Documents | Technical Document for Winter Weather Index for Winter Weather Index for Aircrafts with the de-icing systems |



| Information category | Description |
| --- | --- |
| Product Name | **Winter Weather Index for Winter Weather Index for Aircrafts with the de-icing systems** |
| Product Development Project | SESAR-IP068 |
| Product Application Domain | Weather Hazard for Aviation |
| Product Status | Forecast |
| Product Consolidator | FMI |
| Product Feedback and Contact | ilmailu@fmi.fi |

### 1. Product Summary 
Finland is famous for its capability to operate airports throughout the year without disruptions due to weather. One of the key factors behind this achievement is FMI’s long experience on winter weather forecasting. FMI has now developed a family of Winter Weather forecast products. A member of this family, Winter Weather Index for Winter Weather Index for Aircrafts with the de icing systems, is a forecast for the potential impact of winter weather conditions on air traffic. Especially related to icing and need for de-icing for aircrafts with the de-icing systems. 

Extremely beneficial, easily interpretable forecast for users across Europe, especially to support airport maintenance and ATM operations. The information is available in grid files as well as point data and it’s provided via a Yellow Profile SWIM compliant HTTP endpoint enabling interoperability with other aviation systems.

### 2. Purpose/Intended Use of the Product and Recommendations
Through providing a single view of Winter Weather Index across Europe, the product is intended to allow user to identify areas of icing conditions. It is also possible to get forecast only to a single point like an airport. The product has three categories of severity of icing - light, moderate and heavy. The forecast and validity times ranging from 0 out to 168 hours ahed. The forecast consists of numerical values arranged on a regular latitude/longitude grid and it indicate the severity of icing aircrafts with the de-icing systems. 
The effecting conditions for icing are described below
* Precipitation type
* Snowfall intensity
* Freezing rain intensity
* Visibility
* Cloud base

### 3. Product Audience and Users
Winterly weather can be a show blocker in airport activities. It is important for airport maintenance and air traffic control to know about winter weather conditions in order to be able to schedule right kind activities in right time. Flight planners can also benefit from this kind of weather information, when they know beforehand if they need to reserve extra time for necessary activities due to icing weather.  The information can also be used by Air Traffic Management by enabling them to better anticipate potential constraints and anticipate traffic flow, enhancing predictability.

### 4. Product Coverage
#### **Area - Domain and Horizontal resolution**
The product covers the area between 22.00° N to 70.00° N and 25.00° W to 45.00° E, with a horizontal resolution 16 km x 16 km. This includes Europe and Part of North Atlantic and northern Africa. The data coverage area is illustrated in Figure 1.


![Data coverage area](https://user-images.githubusercontent.com/79456363/111999119-57eaf980-8b25-11eb-8858-cb9a5234d4be.jpg)

Figure 1. The data coverage area
#### **Timesteps**
Winter Weather Index -forecast time step is one hour, length of the forecast is 168 hours and forecast will update twice a day.

### 5. Product Data Source
Winter Weather Index Forecast is post-processed information from ECMWF's model data. The FMI has developed the equations needed for post processing over the years.

### 6. Product Examples
Examples of a forecast from the product is shown in Figure 2 and Figure 3


![WW Index over an area](https://user-images.githubusercontent.com/79456363/122206091-a6503000-cea9-11eb-9730-528354e73a98.png)

Figure 2. Map example of a Winter Weather Index for Aircrafts with the de-icing systems 


![image](https://user-images.githubusercontent.com/79456363/122206963-49a14500-ceaa-11eb-9b10-894a4a74d883.png)

Figure 3. Point forecast example of a Winter Weather Index 


## Product Technical Document 

| Information category | Description |
| --- | --- |
| Document Name | **Technical Document for Winter Weather Index for Aircrafts with the de icing systems** |
| Document Objectives | This document provides the information needed to set-up the integration of the Winter Weather Index for Aircrafts with the de icing systems in some working platforms |
| Document Targeted Readers | Technical IT services or users that will do the installation of the system |
| Document Provider | FMI |
| Document Version and Date | V.01 2021-06-15|
| Associated Documents | Product Description Document for Winter Weather Index for General Aviation and Helicopters |

| Information category | Description |
| --- | --- |
| Product Name | **Winter Weather Index for Aircrafts with the de-icing systems** |
| Product Development Project | SESAR-IP068 |
| Product Application Domain | Weather Hazard for Aviation |
| Product Status | Forecast |
| Product Consolidator | FMI |
| Product Feedback and Contact | ilmailu@fmi.fi |


### 1. Product Summary 
Finland is famous of its capability to operate airports without breaks due to weather hazards all around year and one vital factor for this result is FMI's long experience in wintery weather forecasting. FMI has now developed a family of Winter Weather forecast products.  Winter Weather Index for Aircrafts with the de icing systems is forecast for the potential impact of winter weather conditions on air traffic. Especially related to icing and need for de-icing for aircrafts with the de-icing systems.
  
This product is easy to interpret for the users across European Airport maintenance and it will also deliver benefits airspace management including. Gridded files and if desired also point forecasts are available via a Yellow Profile Light SWIM compliant HTTP endpoint enabling interoperability with other aviation systems.

### 2. Product Filenames, Attributes, File Sizes and Frequencies

* Access URL for the product over on area forecast: https://data.fmi.fi/fmi-apikey/APIKEY/download?producer=wwi&timestep=data&param=TopLinkIndex2&format=GRIB2
* Access URL for the product to a point forecast: https://data.fmi.fi/fmi-apikey/APIKEY/timeseries?producer=wwi&param=TopLinkIndex2,latitude,longitude,utctime&latlon=62,24&format=json&timestep=data&starttime=data&endtime=data
* Approximate file size 80MB per model run. 
* The model run is updated twice per day, at 00 UTC and 12 UTC.
** The forecast will become available at approximately 09 and 21 EEST.

### 3. Product Formats and Conventions

* Format is GRIB2
* There are 168 timesteps at 1h interval.

### 4. Product Availability, History and Evolutions

* The product is based on the ECMWF model, but the actual parameters are created using [FMI HIMAN](https://github.com/fmidev/himan) postprocessing software. Note: these parameters do not have a GRIB2 id match.

### 5. Product Access and Archive

* The products will be available to SWIM end consumer users to collect at any time. The files collected will always be the current file; that is the latest file to be available successfully at the endpoint.
* Users will need to request an API key to access the data by requesting access to the service: send an e-mail to ilmailu@fmi.fi
* Previous eight model runs are available for access. These can be requested by using the [origintime](https://github.com/fmidev/smartmet-plugin-download/wiki/SmartMet-plugin-download#origintime) request parameter.

### 6. Product Related Documents and References - onko olemassa?

* [Full documentation for download service API](https://github.com/fmidev/smartmet-plugin-download/wiki/SmartMet-plugin-download)
