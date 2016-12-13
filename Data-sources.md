### RegObs

regObs is the observational database of the Norwegian Avalanche Warning Service. It is open access. Everybody can submit or view all observations. Data can be accessed via an API, a website, or an app.
URL: [regObs](http://www.regobs.no) / [regObs-api](http://api.nve.no)


### Xgeo

Xgeo is a map-centric web portal that provides access to gridded data on weather, soil and snow information over Norway and parts of Sweden. It is an interface to RegObs data, data from automatic weather stations, web cams and other sources relevant for geohazard monitoring. The portal is public and provides on open API.
URL: [xgeo.no](http://www.xgeo.no) / [chart server](http://h-web01.nve.no/chartserver/) / [map server](http://gis3.nve.no/map/rest/services/Mapservices/XgeoDynamic/MapServer/0)


### AROME-MEPS

The MetCoop version of the Arome numerical weather prediction model, ran by a collaboration between the Norwegian and Swedish meteorological services, provides a prognosis of atmospheric variables over most parts of Scandinavia. Data is publicly available via an API or a thredds-server.
URL: [thredds](http://thredds.met.no/thredds/metno.html)


### eKlima

[eKlima](http://www.eklima.no) is a web portal which gives free access to the climate database of the Norwegian Meteorological Institute, for all. The climate database contains data from all present and past weather stations of the Norwegian Meteorological institute, as well as data from other institutions (owners) that are allowed distributed. 
We access the data through the [chartserver API](http://www.api.nve.no), which is part of XGeo.

## Observations

### regObs

### eklima via chartserver


## Prognosis
Weather forecasting data for APS is derived from the MetCoOp-Ensemble Prediction System ([MEPS](http://thredds.met.no/thredds/dodsC/meps25files/meps_det_pp_2_5km_latest.nc.html)).

The following variables are currently used:
#### Temperature:
* _air_temperature_2m_: Screen level temperature (T2M); units: K

#### Precipitation:
* _precipitation_amount_acc_: Accumulated total precipitation; units: kg/m^2
* _precipitation_amount_high_estimate_: Post-processed precipitation high percentile
* _precipitation_amount_middle_estimate_: Post-processed precipitation middle percentile
* _precipitation_amount_low_estimate_: Post-processed precipitation low percentile
* _precipitation_amount_prob_low_: Post-processed precipitation low probability

#### Wind:
* _x_wind_10m_: Zonal 10 metre wind (U10M); units: m/s
* _y_wind_10m_: Meridional 10 metre wind (V10M); units m/s

From where we derive _wind speed_ and _wind direction_.




## Others
