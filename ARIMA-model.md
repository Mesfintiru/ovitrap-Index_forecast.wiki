Example code file: [`src/model/ARIMA_OI_Model.R`](https://github.com/Mesfintiru/ovitrap_forecast/blob/master/src/model/ARIMA_OI_Model.R)

### Library dependencies
* `forecast`
* `lmtest`
* `astsa`
* `tseries`
* `TSA`
* `openxlsx`

### Data file dependencies
* [`data/monthly_data_KL_3lagged.csv`](https://github.com/Mesfintiru/ovitrap_forecast/blob/master/data/monthly_data_KL_3lagged.csv)

# **`ts()`**
The function ts is used to create time-series objects.

ts(data,frequency = 1)
* data => a vector or matrix of the observed time-series values. A data frame will be coerced to a numeric matrix via data.matrix.
* frequency => the number of observations per unit of time.












