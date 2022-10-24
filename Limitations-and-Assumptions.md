There are a few assumptions and limitations associated with the demand forecast engine in this repository, as follows:

* Amazon's ETL task runners assume that fresh data is being fed into the data lake or other sources such that it can run queries or parse them for the desired data aggregate in the next step. In the event that such an assumption does not hold for the defined entities, data inconsistency in demand forecasting may occur. 

* To calculate the forecasting uncertainty using the Inductive Conformal Prediction method, it is assumed that the data in the validation set can be exchanged. Despite the fact that we utilize observations in chronological order, this condition does not hold for data that are collected over time. It must be noted that many empirical studies have shown that despite such limitations, ICP can quantify the forecasting uncertainty.

* In comparison to traditional machine learning models, the training and serving processing costs of this repository architecture are more expensive. In spite of this, it is a cost that is paid for by improved forecasting performance accuracy.

* Training a single end-to-end model for demand forecasting limits the explainability of the model.

* As a single end-to-end model, retraining for concept drift can be costly, as retraining is required for the entire model even if only a few timeseries data (model) drifts occur.