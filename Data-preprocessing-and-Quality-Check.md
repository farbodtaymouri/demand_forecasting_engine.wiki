# Input Features:
The currently available features for both training and inference tasks are as follows:

## Product features:

* <ins>Unit sale of a product per day ( $d_i$ ) </ins>: It shows the unit sale (demand) for a given product $d_i$. Note that this number is reported per each sale store from 9:00 PM of the previous day to 9:00 PM of the reported date;

* <ins> Product ID ( $p_i$ ) </ins>: Item's product ID;

* <ins> Lead time product </ins> : The available time unit the product gets expired. It is the difference between the expiration date and the time of reading;

* <ins> </ins> Product's price: The price of the product at the time of reading; __Note that if for a product a promotion is running at the time of reading, then the product's price will be adjusted accordingly__. For example, if the price of an item is \$x and the promotion rule is to buy $m$ units get $n>m$, then the adjusted price is $(x*m)/n$.
* <ins> </ins> 
* <ins> </ins>

* Store ID ($s_i$): Store's ID;

* Store's Latitude ($la_i$);

* Store's Longitude