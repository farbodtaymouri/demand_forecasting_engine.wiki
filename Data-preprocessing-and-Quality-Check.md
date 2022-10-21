# Data Gathering and ETL
![Data pipeline architecture ](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/input_data_pipeline.png "High-level data pipeline architecture")

The ETL process for the demand forecasting engine is depicted here. Two AWS Task Runners are responsible for gathering the required data for training and serving (inference) tasks. Two Task Runners have the same responsibility, i.e., running AWS Data PipeLine to gather the required data from different sources.
The main difference between Task Runners is their frequencies. For serving, the corresponding Task Runner runs at a specific time of the day (e.g., 9 PM) whereas for training the Task Runner runs every 40 days (configurable). Both tasks, load the results into AWS S3 buckets in CSV or Parquet formats for the downstream tasks.

# Data Aggregation and Granularity Level

![ ](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/granulariy_level.png "Granularity level of data")

The above picture shows the structure and different granularity levels of the data that can be used for point estimates in demand forecasting. 
* __Finest granularity level__: It happens when the demand for each item/store can be considered as a timeseries. Thus, if we have $m$ unique items and $n$ unique stores across Australia then $m*n$ separate timeseries are available. The two extreme cases are as follows: 

* __The most coarse level of granularity__: It is the case when we only consider the total sale across Australia per day which results in a single timeseries.

Any aggregation level between the mentioned cases are possible. For example, one can use the unit sales of all products, aggregated for each state.

# Input Features:
The currently available features for both training and inference tasks are as follows. It must be noted that some features are static, e.g., Store's suburb, meaning that their values do not change over time. Also, note that, if the downstream demand forecasting needs to be done at an aggregation level, then derived features can be used as well. For example, if one wants to forecast the demand at the category/suburb level (i.e., unit sale of all products aggregated for each category per suburb) then the average, sum, and standard deviation of some features can be used as additional features.


## Product Features:

* <ins>Date</ins> : The date in a “y-m-d” format.

* <ins>Unit sale of a product per day ( $d_i$ ) </ins>: It shows the unit sale (demand) for a given product $d_i$. Note that this number is reported per each sale store from 9:00 PM of the previous day to 9:00 PM of the reported date;

* <ins> Item ID  </ins>: Item's product ID;

* <ins> Lead time product </ins> : The available time unit the product gets expired. It is the difference between the expiration date and the time of reading; It must be greater than 1.


* <ins> Product's price </ins>: The price of the product at the time of reading; __Note that if for a product promotion is running at the time of reading, then the product's price will be adjusted accordingly__. For example, if the price of an item is $x$ and the promotion rule is to buy $m$ units get $n>m$, then the adjusted price is $(x*m)/n$. Add new business roles here. This feature must be non-negative.

* <ins> Product range </ins> : Variations of a single product that are made in order to create similar yet distinctly different products. It should be greater than 1;


* <ins> Average of competitors' price </ins> The average price of other retailers that sell the same product or one of the product range items. This number is based on the corresponding web scraping of retailers' online shopping websites 24 hours prior to 9:00 PM of the reported date. If there aren't any competitors, then the price of the supplier will be used instead and it must be a non-negative number.

* <ins> Category ID </ins> The product's category. Such categories segment the products into groups.

## Store's Features:

* <ins> Store ID </ins>: The id of the store where the product is sold.

* <ins> Store's Latitude </ins>: The latitude of the store where the product is sold. It must be in $[-90, 90]$.

* <ins> Store's Longitude </ins>: The latitude of the store where the product is sold. It must be in $[-180, 80]$.

* <ins> Store's suburb </ins>: The suburb of the store where the product is sold. The value must be available in the suburb dictionary.

* <ins> Store's state </ins>: The state of the store where the product is sold. The valid values are WA, VIC, NSW, NT, and QLD.

## Events Features:

* <ins> wday </ins>: The id of the weekday, starting from Saturday = 1.

* <ins> month </ins>: The month of the date, starting from January = 1.

* <ins> seasonality </ins>: The seasonality of sale of each product category. Expected categories, 'L', 'H', 'E';

* <ins> special event </ins>: The name of special event, i.e., 'Easter Holiday'. The valid values are from the input data dictionary.



# Feature Engineering and Encoding:

![ ](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/data_normalization.png "Feature engineering")

To make the input data in the right format for the machine learning models the input dataset needs to be preprocessed.

## Imputing Missing Value:
This application uses backward filling to impute missing values regardless of the aggregation level of the timeseries data. The window length determines how many past observations must be considered in order to impute the missing value in the backward-filling algorithm. It is based on a weighted average of past observations.

## Feature Encoding:
The following transformations are in the pipeline to make the input features readable for the machine learning models:
* Continuous features: Such features are normalized using min-max normalization or using mean/std;
* Categorical features: Such features are transformed into one-hot encoding;
* Ordinary features: Such features, e.g., wday and month, are transformed using [Fourier transform](https://en.wikipedia.org/wiki/Fourier_transform)

# Integration and Unit Tests:
![ ](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/test_pipeline.png "Testing Pipeline")


Several tests need to be done. 

## Structural Unit Test:
Any changes to each individual function must pass the existing structural or white box unit tests. A simple unit test could be to check the output format of data after preprocessing, and the location of input and output data in S3.

## Data Quality test:
Such tests must be run every time for both the ETL process to check the quality of data such as validation of input feature values, input data format, etc.

## Integration Test: 
It is necessary to perform such a test before a new commit or a merge is made to the code repository. An example of the integration test is to check the required steps in the preprocessing pipeline are executed in the right order.  




