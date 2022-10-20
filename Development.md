# Data Modeling and Problem Formulation

As mentioned in [Data Aggregation and Granularity Level](https://github.com/farbodtaymouri/demand_forecasting_engine/wiki/Data-preprocessing-and-Quality-Check#data-aggregation-and-granularity-level), the points estimate of the demand can be done at different granularity levels. Thus, regardless of the underlying algorithm, the point estimate of the demand at an arbitrary aggregation level is defined as follows:

$$
d_i = f(d_{i-1},..., d_{i-k}) + g(x_1,...,x_n) + \epsilon
$$

Where $d_i$ is the demand at the day $i$ in the sequence for an item per store at the finest granularity level.
$x_1,...x_n$ are the features or appropriate aggregation of them defined in [Input Features](https://github.com/farbodtaymouri/demand_forecasting_engine/wiki/Data-preprocessing-and-Quality-Check#input-features). Two functions $f()$ and $g()$ are nonlinear mappings where the former maps the contribution of the __sequence__ of the past $k$ previous demand values, and the latter maps the contribution of other input features related to $d_{i-1}$ to $d_i$. In that formula, $\epsilon$ is the error that can not be captured by the model.

__Important Note__: Although from the theoretical perspective, a point estimate of demand at the finest granularity level is possible, it is not recommended in practice due to data sparsity, adding more variables to the model, increasing the overfitting effect.

