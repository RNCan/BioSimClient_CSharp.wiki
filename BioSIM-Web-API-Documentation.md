by Mathieu Fortin, Jean-François Lavoie and Rémi Saint-Amant, Canadian Forest Service

## Host

The BioSIM Web API is hosted at http://repicea.dynu.net/biosim/ . The different routes of the API are described below. 

**Important:** Coordinates must be separated by the token %20 if there are many of them. An example is given in the main route /BioSimWeather. 

## API for Normals

Provide the normals for different periods.

##### URL

    /BioSimNormals

##### Method

    GET

##### Params

**Required:**

    lat=[double] 

The latitude of the locations. Can take up to 50 latitudes separated by a space (%20).

    long=[double]
    
The longitude of the locations. Can take up to 50 latitudes separated by a space (%20).

    period=[alphanumeric] 
  
One of the following:  1951_1980, 1961_1990, 1971_2000, 1981_2010 ,1991_2020, 2001_2030, 2011_2040, 2021_2050, 2031_2060, 2041_2070, 2051_2080, 2061_2090, 2071_2100

**Optional:**

    elev=[double]

The elevation of the locations above sea level. Can take up to 50 eleavtions separated by a space (%20). If this parameter is not provided, the elevations are estimated from a digital elevation model (DEM).

    rcp=[alphanumeric]
   
Must be one of the following: 4_5 or 8_5. By default, it is set to 4_5.

    climMod=[alphanumeric]
    
Must be one of the following: Hadley, RCM4 or GCM4. By default, it is set to RCM4.

**Note:** The rcp and climMod parameters have no effect on the periods prior to present time.

    format=[alphanumeric]
   
Must be one of the following: CSV or JSON. By default, the format is set to comma-separated (CSV). The JSON format has one key that represents the months. 


##### Success Response

        Code: 200
        
        Content: 

A character string formatted as a comma-separated file. Lines are identified by a carriage return. The first line is the header with the fieldnames. For this API, there are 12 additional lines, one for each month.

##### Sample Call

    /BioSimNormals?lat=50&long=-70&period=1951_1980
    
which returns:

~~~
Month,TMIN_MN,TMAX_MN,TMNMX_R,DEL_STD,EPS_STD,TACF_A1,TACF_A2,TACF_B1,TACF_B2,PRCP_TT,PRCP_SD,TDEW_MN,RELH_MN,RELH_SD,WNDS_MN,WNDS_SD
01,  -24.3,  -11.7, 0.6982, 9.1876, 7.7580, 0.7162,-0.0734, 0.6070,-0.0025,   58.8,  0.449, -999.0, -999.0, -999.0, -999.0, -999.0
02,  -22.5,   -8.7, 0.6522, 8.9414, 6.7368, 0.6372,-0.0748, 0.6480,-0.0892,   51.5,  0.418, -999.0, -999.0, -999.0, -999.0, -999.0
03,  -15.4,   -1.7, 0.5871, 8.0491, 5.7319, 0.6674,-0.0798, 0.6875,-0.0340,   55.4,  0.675, -999.0, -999.0, -999.0, -999.0, -999.0
04,   -5.5,    5.7, 0.3544, 5.1450, 4.3524, 0.6679,-0.0696, 0.5996,-0.0594,   55.3,  0.507, -999.0, -999.0, -999.0, -999.0, -999.0
05,    0.7,   13.3, 0.2633, 4.0336, 5.7672, 0.6040,-0.1419, 0.6414,-0.0731,   71.1,  0.444, -999.0, -999.0, -999.0, -999.0, -999.0
06,    6.8,   20.5, 0.2337, 4.1250, 4.7983, 0.5139,-0.1013, 0.5500,-0.1315,  106.3,  0.395, -999.0, -999.0, -999.0, -999.0, -999.0
07,    9.8,   22.2, 0.2735, 3.8187, 4.3471, 0.4673,-0.0364, 0.5481,-0.0501,  128.2,  0.296, -999.0, -999.0, -999.0, -999.0, -999.0
08,    8.6,   20.6, 0.3249, 3.9553, 4.3687, 0.4527, 0.0143, 0.6113,-0.0178,  108.2,  0.280, -999.0, -999.0, -999.0, -999.0, -999.0
09,    4.2,   14.9, 0.3662, 4.3322, 4.6248, 0.6088,-0.0569, 0.6199,-0.0470,  106.1,  0.304, -999.0, -999.0, -999.0, -999.0, -999.0
10,   -0.8,    7.7, 0.5082, 4.0013, 5.0335, 0.5773,-0.0127, 0.7222,-0.0769,   78.0,  0.359, -999.0, -999.0, -999.0, -999.0, -999.0
11,   -7.5,    0.0, 0.6659, 5.6432, 4.4813, 0.8171,-0.1688, 0.6685,-0.0918,   86.4,  0.421, -999.0, -999.0, -999.0, -999.0, -999.0
12,  -19.1,   -8.8, 0.7361, 8.4093, 6.7678, 0.8191,-0.1591, 0.6957,-0.1211,   69.2,  0.454, -999.0, -999.0, -999.0, -999.0, -999.0
~~~

## API for Model List

Return the list of models avaiable on the server.

##### URL

    /BioSimModelList

##### Method

    GET

##### Params

**Optional:**

    format=[alphanumeric]
   
If set to JSON, the output is provided in the JSON format. Otherwise, the output is a character string.

##### Success Response

        Code: 200
        
        Content: 

A list of models that can be used in the weather generation.

##### Sample Call

    /BioSimModelList
    
which returns:

~~~
ASCE_ETc_Daily
ASCE_ETcEx_Daily
ASCE_ETsz_Daily
BlueStainVariables
BudBurst
CCBio_Annual
CCBio_Monthly
Climate_Moisture_Index_Monthly
Climate_Mosture_Index_Annual
Climatic_Annual
Climatic_Daily
Climatic_Monthly
ClimaticEx_Daily
ClimaticQc_Annual
ClimaticWind_Annual
ClimaticWind_Monthly
DegreeDay_Annual
DegreeDay_Daily
DegreeDay_Monthly
EmeraldAshBorer
EmeraldAshBorerColdHardiness_Annual
EuropeanElmScale
FallCankerworms
FWI_Annual
FWI_Daily
FWI_Monthly
FWI_Drought_Code_Daily
FWI_Drought_Code_Monthly
FWI_Drought_Code_Fixe_Daily
FWI_Drought_Code_Fixe_Monthly
GrowingSeason
Gypsy_Moth_Seasonality
HemlockLooper
HemlockLooperRemi
HemlockWoollyAdelgid_Annual
HemlockWoollyAdelgid_Daily
Jackpine_Budworm
LaricobiusNigrinus
MPB_Cold_Tolerance_Annual
MPB_Cold_Tolerance_Daily
MPB_SLR
ObliqueBandedLeafroller
PlantHardinessCanada
PlantHardinessUSA
Potential_Evapotranspiration_Annual
Potential_Evapotranspiration_Daily
Potential_Evapotranspiration_Monthly
Potential_Evapotranspiration_Ex_Annual
Potential_Evapotranspiration_Ex_Daily
Potential_Evapotranspiration_Ex_Monthly
ReverseDegreeDay_Annual
SnowMelt_Monthly
Soil_Moisture_Index_Annual
Soil_Moisture_Index_Daily
Soil_Moisture_Index_Monthly
Soil_Moisture_Index_QL_Annual
Soil_Moisture_Index_QL_Daily
Soil_Moisture_Index_QL_Monthly
SpringCankerworms
Spruce_Budworm_Biology_Annual
Spruce_Budworm_Biology
Spruce_Budworm_Manitoba
SpruceBeetle
Standardised_Precipitation_Evapotranspiration_Index
TminTairTmax_Daily
Tranosema_OBL_SBW_daily
VaporPressureDeficit_Annual
VaporPressureDeficit_Daily
VaporPressureDeficit_Monthly
Western_Spruce_Budworm_annual
Western_Spruce_Budworm
WhitemarkedTussockMoth
WhitePineWeevil
Yellowheaded_Spruce_Sawfly
~~~

## API for Model Help

Provide information about a particular model.

##### URL

    /BioSimModelHelp

##### Method

    GET

##### Params

**Required:**

    model=[alphanumeric]
    
A model name. One of the character strings returned by the [API for Model List](https://sourceforge.net/p/mrnfforesttools/biosimclient/wiki/BioSIM%20Web%20API%20Documentation/#api-for-model-list).


##### Success Response

        Code: 200
        
        Content: 

A character string that contains some information about the model.

##### Sample Call

    /BioSimModelHelp?model=DegreeDay_Annual
    
which returns:

~~~
Documentation for model:	Degree-Day
Copyright:	
Model input extension:	.dd
Description:
Versatile degree-day model

Weather Input Variables:	TN T TX

Input:
	Method:	Method of degree-day computation.See documentation.
	LowerThreshold:	The temperature below which accumulation stops.
	UpperThreshold:	The temperature above which the rate of growth or development begins to decrease or stop as determined by the cutoff method.
	Cutoff:	A modification in relation to the threshold. See documentation.
	FirstDate:	First date (mm/dd) of accumlation for each years
	LastDate:	Last date (mm/dd) of accumlation for each years
	SummationType:	Cumulative or not.
	DDSummation:	For reverse degree-day compatibility

Output type:	Annual

Output:
	DD (Â°CÂ·d):	Degree-day. See documentation. []

Credit:

~~~

## API for Model Default Parameters

Provide the default parameters of a particular model.

##### URL

    /BioSimModelDefaultParameters

##### Method

    GET

##### Params

**Required:**

    model=[alphanumeric]
    
A model name. One of the character strings returned by the [API for Model List](https://sourceforge.net/p/mrnfforesttools/biosimclient/wiki/BioSIM%20Web%20API%20Documentation/#api-for-model-list).


##### Success Response

        Code: 200
        
        Content: 

A character string similar to JSON format, with the parameter names before the colon and its value after the colon.

##### Sample Call

    /BioSimModelDefaultParameters?model=DegreeDay_Annual
    
which returns:

~~~
Method:0*LowerThreshold:0*UpperThreshold:999*Cutoff:0*FirstDate:01/01*LastDate:12/31*SummationType:1*DDSummation:0
~~~

## API for Model Output (Deprecated)

Generate the weather for a particular time interval and apply a model on the generated climate. 

Important: This route is deprecated. Use the [BioSimWeather](https://github.com/RNCan/BioSimClient_CSharp/wiki/BioSIM-Web-API-Documentation#api-for-biosim-weather-generation-and-model-analysis-main-route) route instead.


##### URL

    /BioSimModelEphemeral

##### Method

    GET

##### Params

**Required:**

    lat=[double] 

The latitude of the locations. Can take up to 10 latitudes separated by a space (%20).

    long=[double]
    
The longitude of the locations. Can take up to 10 latitudes separated by a space (%20).

    from=[integer] 
  
The initial year for the weather generation (e.g. 1971).

    to=[integer]

The initial year for the weather generation (e.g. 1991).

    model=[alphanumeric]
    
A model name. One of the character strings returned by the [API for Model List](https://sourceforge.net/p/mrnfforesttools/biosimclient/wiki/BioSIM%20Web%20API%20Documentation/#api-for-model-list).

**Optional:**

    elev=[double]

The elevation of the locations above sea level. Can take up to 10 elevations separated by a space (%20). If this parameter is not provided, the elevations are estimated from a digital elevation model (DEM).

    source=[alphanumeric]
    
Either FromObservation or FromNormals. The default value is FromObservation until the end of the forecast period (usually 16 days after present time) and FromNormals for future time. If the user wants to reproduce the variability of past dates, then this parameter should be set to FromNormals. 

     rep=[integer]
     
 A positive integer. Indicates the number of replications when generating the climates. If the source parameter was set to FromObservation, the series until present time will be similar across the replicates. By default, the rep parameter is set to 1. 

    Parameters=[alphanumeric]
    
 A series of parameters specific to the model. The default parameters can be obtained through the [API for Model Default Parameters](https://sourceforge.net/p/mrnfforesttools/biosimclient/wiki/BioSIM%20Web%20API%20Documentation/#api-for-model-default-parameters).
 
    nb_nearest_neighbor=[integer]
    
An integer between 1 and 35. This parameter sets the number of climate stations to be used in the Local Gradient Inverse Distance Square (LGIDS) estimation of the climate variables for a particular location. By default, it is set to 4.

    rcp=[alphanumeric]
   
Must be one of the following: 4_5 or 8_5. By default, it is set to 4_5.

    climMod=[alphanumeric]
    
Must be one of the following: Hadley, RCM4 or GCM4. By default, it is set to RCM4.

**Note:** The rcp and climMod parameters have no effect on the weather generation until the present time.

    format=[alphanumeric]
   
Must be one of the following: CSV or JSON. By default, the format is set to comma-separated (CSV). The JSON format has two keys. The first one is an integer that stands for the locations. "0" is the first location, "1" the second and so on. The second key is also an integer and it stands for the replicate id.  


##### Success Response

        Code: 200
        
        Content: 

A character string formatted as a comma-separated file. Lines are identified by a carriage return. The first line is the header with the fieldnames. The number of lines is variable depending on the model. 

##### Sample Call

    /BioSimModelEphemeral?lat=50&long=-70&from=1971&to=1991&model=DegreeDay_Annual
    
which returns:

~~~
Rep,Year,DD,DataType
0,1971,1867.1,Real_Data
0,1972,1732.35,Real_Data
0,1973,2074.5,Real_Data
0,1974,1679.8,Real_Data
0,1975,2129,Real_Data
0,1976,1935.9,Real_Data
0,1977,1843.7,Real_Data
0,1978,1863.7,Real_Data
0,1979,2011.75,Real_Data
0,1980,1785.05,Real_Data
0,1981,1947.4,Real_Data
0,1982,1888.45,Real_Data
0,1983,2042.25,Real_Data
0,1984,1963.55,Real_Data
0,1985,1885.05,Real_Data
0,1986,1779,Real_Data
0,1987,2059.95,Real_Data
0,1988,1995.7,Real_Data
0,1989,2136.6,Real_Data
0,1990,2055.8,Real_Data
0,1991,2042.4,Real_Data
~~~

## API for BioSIM weather generation and model analysis (main route)

Generate the weather for a particular time interval and apply one or several models on the generated climate.

##### URL

    /BioSimWeather

##### Method

    GET

##### Params

**Required:**

    lat=[double] 

The latitude of the locations. Can take up to 10 latitudes separated by a space (%20).

    long=[double]
    
The longitude of the locations. Can take up to 10 latitudes separated by a space (%20).

    from=[integer] 
  
The initial year for the weather generation (e.g. 1971).

    to=[integer]

The initial year for the weather generation (e.g. 1991).

    model=[alphanumeric]
    
One or several model names within the list returned by the [API for Model List](https://sourceforge.net/p/mrnfforesttools/biosimclient/wiki/BioSIM%20Web%20API%20Documentation/#api-for-model-list).

**Optional:**

    elev=[double]

The elevation of the locations above sea level. Can take up to 10 elevations separated by a space (%20). If this parameter is not provided, the elevations are estimated from a digital elevation model (DEM).

    source=[alphanumeric]
    
Either FromObservation or FromNormals. The default value is FromObservation until the end of the forecast period (usually 16 days after present time) and FromNormals for future time. If the user wants to reproduce the variability of past dates, then this parameter should be set to FromNormals. 

     rep=[integer]
     
 A positive integer. Indicates the number of replications when generating the climates. If the source parameter was set to FromObservation, the series until present time will be similar across the replicates. By default, the rep parameter is set to 1. 

    Parameters=[alphanumeric]
    
 A series of parameters specific to the model. The default parameters can be obtained through the [API for Model Default Parameters](https://sourceforge.net/p/mrnfforesttools/biosimclient/wiki/BioSIM%20Web%20API%20Documentation/#api-for-model-default-parameters).
 
    nb_nearest_neighbor=[integer]
    
An integer between 1 and 35. This parameter sets the number of climate stations to be used in the Local Gradient Inverse Distance Square (LGIDS) estimation of the climate variables for a particular location. By default, it is set to 4.

    rcp=[alphanumeric]
   
Must be one of the following: 4_5 or 8_5. By default, it is set to 4_5.

    climMod=[alphanumeric]
    
Must be one of the following: Hadley, RCM4 or GCM4. By default, it is set to RCM4.

**Note:** The rcp and climMod parameters have no effect on the weather generation until the present time.

    format=[alphanumeric]
   
Must be one of the following: CSV or JSON. By default, the format is set to comma-separated (CSV). The JSON format has two keys. The first one is an integer that stands for the locations. "0" is the first location, "1" the second and so on. The second key is also an integer and it stands for the replicate id.  


##### Success Response

        Code: 200
        
        Content: 

A character string formatted as a comma-separated file. Lines are identified by a carriage return. The first line is the header with the fieldnames. The number of lines is variable depending on the model. 

##### Sample Call

    /BioSimWeather?lat=50%2051&long=-70%20-71&from=1971&to=1991&model=DegreeDay_Annual+GrowingSeason
    
which returns:

~~~
DegreeDay_Annual
Rep,Year,DD,DataType
0,1971,1867.1,Real_Data
0,1972,1732.35,Real_Data
0,1973,2074.5,Real_Data
0,1974,1679.8,Real_Data
0,1975,2126.45,Real_Data
0,1976,1935.9,Real_Data
0,1977,1843.7,Real_Data
0,1978,1863.7,Real_Data
0,1979,2011.75,Real_Data
0,1980,1785.05,Real_Data
0,1981,1947.4,Real_Data
0,1982,1888.45,Real_Data
0,1983,2042.25,Real_Data
0,1984,1963.55,Real_Data
0,1985,1885.05,Real_Data
0,1986,1779,Real_Data
0,1987,2059.95,Real_Data
0,1988,1995.7,Real_Data
0,1989,2136.6,Real_Data
0,1990,2055.8,Real_Data
0,1991,2042.4,Real_Data
Rep,Year,DD,DataType
0,1971,1696.55,Real_Data
0,1972,1495.75,Real_Data
0,1973,1855.8,Real_Data
0,1974,1519,Real_Data
0,1975,1827.85,Real_Data
0,1976,1723.4,Real_Data
0,1977,1622.45,Real_Data
0,1978,1583.65,Real_Data
0,1979,1748.6,Real_Data
0,1980,1602.95,Real_Data
0,1981,1725.7,Real_Data
0,1982,1620.35,Real_Data
0,1983,1712.45,Real_Data
0,1984,1713.55,Real_Data
0,1985,1620.55,Real_Data
0,1986,1547.9,Real_Data
0,1987,1805.8,Real_Data
0,1988,1777.4,Real_Data
0,1989,1914.4,Real_Data
0,1990,1786.65,Real_Data
0,1991,1770.1,Real_Data
GrowingSeason
Rep,Year,Begin,End,Length,DataType
0,1971,719675,719790,116,Real_Data
0,1972,720057,720151,95,Real_Data
0,1973,720394,720520,127,Real_Data
0,1974,720774,720867,94,Real_Data
0,1975,721122,721253,132,Real_Data
0,1976,721509,721620,112,Real_Data
0,1977,721869,721981,113,Real_Data
0,1978,722212,722363,152,Real_Data
0,1979,722595,722712,118,Real_Data
0,1980,722977,723083,107,Real_Data
0,1981,723323,723437,115,Real_Data
0,1982,723689,723823,135,Real_Data
0,1983,724066,724165,100,Real_Data
0,1984,724414,724544,131,Real_Data
0,1985,724785,724923,139,Real_Data
0,1986,725160,725267,108,Real_Data
0,1987,725511,725638,128,Real_Data
0,1988,725883,726012,130,Real_Data
0,1989,726222,726368,147,Real_Data
0,1990,726618,726740,123,Real_Data
0,1991,726972,727102,131,Real_Data
Rep,Year,Begin,End,Length,DataType
0,1971,719684,719790,107,Real_Data
0,1972,720055,720143,89,Real_Data
0,1973,720394,720518,125,Real_Data
0,1974,720774,720867,94,Real_Data
0,1975,721126,721253,128,Real_Data
0,1976,721508,721617,110,Real_Data
0,1977,721869,721980,112,Real_Data
0,1978,722251,722342,92,Real_Data
0,1979,722595,722709,115,Real_Data
0,1980,722978,723070,93,Real_Data
0,1981,723328,723437,110,Real_Data
0,1982,723689,723823,135,Real_Data
0,1983,724066,724165,100,Real_Data
0,1984,724425,724544,120,Real_Data
0,1985,724799,724923,125,Real_Data
0,1986,725164,725274,111,Real_Data
0,1987,725511,725632,122,Real_Data
0,1988,725883,726011,129,Real_Data
0,1989,726234,726376,143,Real_Data
0,1990,726618,726745,128,Real_Data
0,1991,726972,727102,131,Real_Data
~~~

A line starting with "Rep,Year,..." indicates a new coordinate. For instance, under "DegreeDay_Annual" there are two headers "Rep,Year,...". The results associated with the first coordinate (50°N, 70°W) are shown under the first header, whereas the results of the second coordinate (51°N, 71°W) are shown under the second header.   