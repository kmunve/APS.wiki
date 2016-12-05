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
