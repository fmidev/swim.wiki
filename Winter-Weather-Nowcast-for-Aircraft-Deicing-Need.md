
## Product Description Document

| Information category | Description |
| --- | --- |
| Document Name | **Product Description Document for Winter Weather Nowcast for Aircraft De-Icing Need** |
| Document Objectives | This document is intended to serve as quick overview of the product and some guidelines to be able to use Winter Weather Nowcast for Aircraft De-Icing Need in aeronautical context |
| Document Provider | FMI |
| Document Version and Date | V. 01 2022-03-01 |
| Associated Documents | Technical Document for Winter Weather Nowcast for Aircraft De-Icing Need |



| Information category | Description |
| --- | --- |
| Product Name | **Winter Weather Nowcast for Aircraft De-Icing Need** |
| Product Development Project | SESAR-IP068 |
| Product Application Domain | Weather Hazard for Aviation |
| Product Status | Forecast |
| Product Consolidator | FMI |
| Product Feedback and Contact | ilmailu@fmi.fi |

### 1. Product Summary 
Finland is famous for its capability to operate airports throughout the year without disruptions due to weather. One of the key factors behind this achievement is FMI’s long experience on winter weather forecasting. FMI has now developed a family of Winter Weather forecast products. A member of this family, Winter Weather Nowcast for Aircraft De-Icing Need, is a nowcast-type forecast of aircraft de-icing needs in the coming hours. 

Extremely beneficial, easily interpretable forecast for users across Europe, especially to support airport maintenance and ATM operations. The information is available in grid files as well as point data and it’s provided via a Yellow Profile SWIM compliant HTTP endpoint enabling interoperability with other aviation systems.

### 2. Purpose/Intended Use of the Product and Recommendations
Through providing a single view of Winter Weather Nowcast for Aircraft De-Icing Need across Europe, the product is intended to allow user to identify areas of icing conditions and where de-icing is needed. It is also possible to get forecast only to a single point like an airport. The product has four categories of severity of de-icing need - No need, Light need, Moderate need and Severe need. The forecast and validity times ranging from zero to three hours ahed. The forecast consists of numerical values (percentage) arranged on a regular latitude/longitude grid and it indicate the severity of de-icing need. 
The effecting conditions for de-icing need are described below
* Precipitation type
* Precipitation intensity
* Visibility
* Temperature
* Relative humidity

### 3. Product Audience and Users
Winterly weather can be a show blocker in airport activities. It is important for airport maintenance and air traffic control to know about winter weather conditions in order to be able to schedule right kind activities in right time. Flight planners can also benefit from this kind of weather information, when they know beforehand if they need to reserve extra time for necessary activities due to icing weather.  The information can also be used by Air Traffic Management by enabling them to better anticipate potential constraints and anticipate traffic flow, enhancing predictability.

### 4. Product Coverage
#### **Area - Domain and Horizontal resolution**
The product covers the area between 22.00° N to 70.00° N and 25.00° W to 45.00° E, with a horizontal resolution 16 km x 16 km. This includes Europe and Part of North Atlantic and northern Africa. The data coverage area is illustrated in Figure 1.


![Data coverage area](https://user-images.githubusercontent.com/79456363/111999119-57eaf980-8b25-11eb-8858-cb9a5234d4be.jpg)

Figure 1. The data coverage area
#### **Timesteps**
Winter Weather Nowcast for De-Icing Need time step is 15 minutes, length of the forecast is three hours and forecast will update 15 minutes interval.

### 5. Product Data Source
Winter Weather Nowcast for De-Icing Need is post-processed information from ECMWF's model data and European radar network (OPERA) information. The FMI has developed the needed algorithm over the years.

### 6. Product Examples
Examples of a forecast from the product is shown in Figure 2 and Figure 3


![image](https://user-images.githubusercontent.com/79456363/122215728-3abf9000-ceb4-11eb-860b-ebbfc92fa080.png)

Figure 2. Map example of a Winter Weather Nowcast for De-Icing Need


![image](https://user-images.githubusercontent.com/79456363/154256041-0642582d-c515-4196-a1e8-33a14f4e2365.png)

Figure 3. Point forecast example of a Winter Weather Nowcast for De-Icing Need


## Product Technical Document 

| Information category | Description |
| --- | --- |
| Document Name | **Technical Document for Winter Weather Nowcast for De-Icing Need** |
| Document Objectives | This document provides the information needed to set-up the integration of the Winter Weather Nowcast for De-Icing Need in some working platforms |
| Document Targeted Readers | Technical IT services or users that will do the installation of the system |
| Document Provider | FMI |
| Document Version and Date | V.01 2022-03-01|
| Associated Documents | Product Description Document for Winter Weather Nowcast for De-Icing Need |

| Information category | Description |
| --- | --- |
| Product Name | **Winter Weather Nowcast for De-Icing Need** |
| Product Development Project | SESAR-IP068 |
| Product Application Domain | Weather Hazard for Aviation |
| Product Status | Forecast |
| Product Consolidator | FMI |
| Product Feedback and Contact | ilmailu@fmi.fi |


### 1. Product Summary 
Finland is famous of its capability to operate airports without breaks due to weather hazards all around year and one vital factor for this result is FMI's long experience in wintery weather forecasting. FMI has now developed a family of Winter Weather forecast products.  Winter Weather Nowcast for De-Icing Need is a nowcast-type forecast of aircraft de-icing needs in the coming hours. .
  
This product is easy to interpret for the users across European Airport maintenance and it will also deliver benefits airspace management including. Gridded files and if desired also point forecasts are available via a Yellow Profile Light SWIM compliant HTTP endpoint enabling interoperability with other aviation systems.

### 2. Product Filenames, Attributes, File Sizes and Frequencies

* Access URL for the product over on area forecast: https://data.fmi.fi/fmi-apikey/APIKEY/download?xxxxxxxxxx
* Access URL for the product to a point forecast: https://data.fmi.fi/fmi-apikey/APIKEY/timeseries?param=utctime,DeIcingClass0Probability,DeIcingClass1Probability,DeIcingClass2Probability,DeIcingClass3Probability&timestep=data&producer=deicingweather&lonlat=XX,YY&format=wxml
* Note that the user must set the apikey into the url at place APIKEY and latitude longitude information at place XX,YY
* Approximate file size 80MB per model run. 
* The model run is updated 15 minutes interval.
* The forecast will become available at approximately 09 and 21 EEST.

### 3. Product Formats and Conventions

* Format is GRIB2
* There are 12 time steps at 15 minutes interval.

### 4. Product Availability, History and Evolutions

* The product is based on the ECMWF model and European radar network (OPERA) information. The actual parameters are created using [FMI HIMAN](https://github.com/fmidev/himan) post processing software. Note: these parameters do not have a GRIB2 id match.

### 5. Product Access and Archive

* The products will be available to SWIM end consumer users to collect at any time. The files collected will always be the current file; that is the latest file to be available successfully at the endpoint.
* Users will need to request an API key to access the data by requesting access to the service: send an e-mail to ilmailu@fmi.fi
* Previous eight model runs are available for access. These can be requested by using the [origintime](https://github.com/fmidev/smartmet-plugin-download/wiki/SmartMet-plugin-download#origintime) request parameter.

### 6. Product Related Documents and References 

* [Full documentation for download service API](https://github.com/fmidev/smartmet-plugin-download/wiki/SmartMet-plugin-download)
