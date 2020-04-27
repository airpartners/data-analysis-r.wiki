We use meteorological data in our analysis in order to help provide contextualizing information to the readout from the CPC sensor--temperature, wind speed and direction, humidity, etc. are all factors that can impact the particle count (e.g., for most of East Boston, winds coming from the east will increase particle counts due to the airport.

## Downloading the Data

You can access the meteorological data ![here](https://mesonet.agron.iastate.edu/request/download.phtml?network=MA_ASOS). Under section 1), select the `BOS` station. Under section 2), you can select all the available variables if you want, but the most relevant variables are air temperature, humidity, and wind speed. For section 3), select the date range corresponding to the CPC data you wish to analyze. Make sure the time zone is EST, and under the download options, select "Save result data to file on computer." Click "Get Data."

## Loading Meteorological Data in R

The meteorological data is formatted such that data points are taken every 5 minutes, so every row represents a new 5-minute interval. However, some of the variables (such as temperature and relative humidity) are only recorded every hour, so they will mostly appear as 'NA' values.

To load the downloaded CSV file in R, you can run:
```
metdata <- read.csv(path_to_file,header=T,na.strings="M")
```
Here, `na.strings` should be set to whatever you chose as the null string on the website (the default is "M"). This will correctly set NA values in the data frame when you load it in R, but it doesn't remove them. In order to remove the rows that have NA values, you should run 
```
metdata_clean <- na.omit(metdata)
```

Now the meteorological data is cleaned and ready to use.