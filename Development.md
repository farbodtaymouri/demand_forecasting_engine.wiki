# Data Modeling and Forecasting Architecture

As mentioned in [Data Aggregation and Granularity Level](https://github.com/farbodtaymouri/demand_forecasting_engine/wiki/Data-preprocessing-and-Quality-Check#data-aggregation-and-granularity-level), the points estimate of the demand can be done at different granularity levels. Thus, regardless of the underlying algorithm, the point estimate of the demand at an arbitrary aggregation level is defined as follows:

$$
d_i^{j} = f(d_{i-1}^{j},..., d_{i-k}^{j}) + g(x^{j}_1,...,x^{j}_n) + \epsilon^{j}
$$

Where $d_i^{j}$ is the demand at the day $i$ in the sequence for item $j$ per store at the finest granularity level.
$x_1,...x_n$ are the features or appropriate aggregation of them defined in [Input Features](https://github.com/farbodtaymouri/demand_forecasting_engine/wiki/Data-preprocessing-and-Quality-Check#input-features). Two functions $f()$ and $g()$ are nonlinear mappings where the former maps the contribution of the __sequence__ of the past $k$ previous demand values, and the latter maps the contribution of other input features related to $d_{i-1}^{j}$ to $d_i^{j}$. In that formula, $\epsilon^{j}$ is the error that can not be captured by the model.

__Important Note__: Although from the theoretical perspective, a point estimate of demand at the finest granularity level is possible, it is not recommended in practice due to data sparsity, adding more variables to the model, increasing training and serving times, and might increasing the overfitting effect.

The matrix formulation of the above equation for all $m$ entities (item or aggregated ones) is as follows:

$$
\left(\begin{array}{cc} 
d_i^{1} \\
d_i^{2} \\ 
...     \\
d_i^{m} \\
\end{array}\right)=
f( \left(\begin{array}{cc} 
d_{i-1}^{1} & ... & d_{i-k}^{1} \\
d_{i-1}^{2} & ... & d_{i-k}^{2}\\ 
...     & ... & ...\\
d_{i-1}^{m} & ... & d_{i-k}^{m}\\
\end{array}\right) ) +
g( \left(\begin{array}{cc} 
x_1^{1} & ... & x_n^{1} \\
x_1^{2} & ... & x_n^{2} \\ 
...     & ... & ...\\
x_1^{m} & ... & x_n^{m} \\
\end{array}\right) ) +
\left(\begin{array}{cc} 
\epsilon_i^{1} \\
\epsilon_i^{2} \\ 
...     \\
\epsilon_i^{m} \\
\end{array}\right)
$$ 

In the above formula, the vector of timeseries on the right-hand side of the equation is denoted by **$\mathbf{d}_i$** $\in R^{m* 1}$, the matrix of timeseries on the left-hand side is denoted by **$\mathbf{D}_{i-1}$** $\in R^{m* k}$ the matrix of features is shown by **$\mathbf{X}_{i}$** $\in R^{m* n}$, and the error vector is shown by **$\mathbf{\epsilon}_{i}$** $\in R^{m* 1}$.
 Using the above formulation the goal is to estimate non-linear mappings $f()$ and $g()$ using historical data that give use a demand forecast vector given preivouis observed demands and other input (contextual features). 

## Unit Cell Architecture of Demand Forecasting Engine

The following shows the unit cell architecture used in the demand forecasting engine. The output of the cell, **$\hat{\mathbf{d}}_i$** is the forecasting for **$\mathbf{d}_i$**.

![Demand Forecasting Engine Unit Cell](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/demand_forecasting_cell.png)

* The combination of LSTM cells capture the long short-term demand dependencies through time based only previously observed demands. Such LSTM cells are constitute $f()$
* The contextual feature **$\mathbf{X_i}$** at time stamp $i$ is mapped into an embedding feature space using a dense fully connected layer. This mapping, $g()$,  allows us to capture any association between contextual features such as the association between seasonality and the product range.

* The last layer combine the prediction of LSTM which is purely based on previous demands with the embedded contextual features to correct the forecasting value. 

Note that the FC layer on top of the cell is equpied with __ReLU__ unit to ensure that the demand is always non-negative.

## Demand Forecasting Engine Architecture
Given the unit cell defined in the previous section, the training architecture and the serving architecture are depicted as follow:
 
![Training Inference ](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/closed_loop_training.png)

* For training, we feed each unit cell with the observed demand and the contextual feature matrices and we get the forecasting vector which then can be compared with the corresponding ground truth vector to calculate the error and backpropagate it to update the cell weights.

* For inference, since we do not have the ground truth demand values, the demand matrix at each step is based on the predictions from the previous steps. Although this way provides both long and short-term forecasting, it cascades the error from one step to the other step. 


# Training, Tuning, and Calibration

* Training the above demand forecasting architecture is done by considering the first $70 \\%$ observed demand values for the training, the next $10 \\%$ for the tuning hyperparameters, and the remaining for the testing. __Note that all training, tuning, and testing are in chronological order.__
Such values can be changed from the input configuration file.

* In order to train and evaluate the performance more accurately, it is highly recommended to use a dataset that provides enough observations to account for periodic or seasonal effects.

* To understand which parameters of the architecture can be configured (e.g., the batch size, epochs, weight initialization method, etc.), see the configuration file.

* Tuning the model's parameters is done using reinforcement learning. If the parameters for tuning are not specified, the default values in the configuration file will be used.

* [Inductive Conformal Prediction (ICP)](https://jmlr.csail.mit.edu/papers/volume9/shafer08a/shafer08a.pdf) is used to calibrate the model for __quantifying forecasting uncertainty__. Based on the defined training metric, the conformity score will be calculated. As a result of such calibration, we are able to generate a confidence interval rather than a point estimate.



## Training Metric

Several metrics can be considered for evaluating a forecasted timeseries against the corresponding ground truth timeseries. For this development, __Root Mean Squared Scaled Error (RMSSE)__ is used. 

Let's assume that the unit sold (or variants of its aggregation) for item $j$ at time $i$ is $d_i^j$, and the corresponding prediction is $\hat{d}_i^j$,
then if the demand forecasting is done for a window of length $h$, the RMSSE value is calculated as follows:



![image](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/RMSSE.png )

In that formula:
*  The numerator shows the squared sum of error of demand forecasting for the window of length $h$.
*  The denominator shows the mean squared error for guessing the demand value from its previous observation in the training data.

The smaller the RMSSE value shows the greater the predictability provided by the model. RMSSE value close to one shows that the demand forecasting provided by the model is close to guessing it from the previous demand value.

Note that, given the aggregation level, the RMSSE value must be computed for all timeseries demands. Let's say we are estimating demand for 10 timeseries then the __Weighted RMSSE (WRMSSE)__ is defined as follows:


$$
WRMSSE = \sum_{i=1}^{10} w_i* RMSSE_i
$$  

Where $w_i$ is the weight for RMSSE of item $i$. It is important to note that such weights can be set differently in the input configuration file. However, the default value is based on the revenue generated for each timeseries.


