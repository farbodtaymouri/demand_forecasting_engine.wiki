# Data gathering and ETL
![Data pipeline architecture \label{mylabel}](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/input_data_pipeline.png "High-level data pipeline architecture")

The high-level architecture in See figure \ref{mylabel}.




# Input Features:
The currently available features for both training and inference tasks are as follows. It must be noted that some features are static, e.g., Store's suburb, meaning that their values do not change overtime.

## Product features:

* <ins>Date</ins> : The date in a “y-m-d” format.

* <ins>Unit sale of a product per day ( $d_i$ ) </ins>: It shows the unit sale (demand) for a given product $d_i$. Note that this number is reported per each sale store from 9:00 PM of the previous day to 9:00 PM of the reported date;

* <ins> Product ID ( $p_i$ ) </ins>: Item's product ID;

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

