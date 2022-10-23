# Training and Serving Deployment

Deployment for training is done via several AWS services which allows CI/CD. In more detail:

![deployment](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/deployment.png)

## Training Pipeline

* The input data for training is located in Training Amazon S3;
* AWS Lambda starts training whenever any updates happen in the Training Amazon S3. In addition, Lambda can be configured to initiate retraining in response to a variety of events. For instance, retraining every month on the first day of the month;

* As soon as Lambda triggers the training task, SageMaker runs the training container image. If this is the first time training, the model artifact will be sent to the model registry for tracking and serving. In the event that SageMaker is called for retraining, the challenger artifact (the most recently trained model) will be compared with the champion artifact (the previous best model). The best performing model will then be deployed as an endpoint.

## Serving (Inference) Pipeline

* Every time a new batch of data is added to the Serving Amazon S3, inference or serving is initiated. SageMaker runs inference on the deployment server using the input file or its location. The demand forecasting values are provided in another S3 bucket. Depending on the downstream application, the output format can be configured (CSV, Parquet, JSON, etc.). 

* __Data drift__ prediction: Data drift occurs when the distribution of input data for serving differs from that of the training S3 bucket. In such a case, the event handler (lambda function) triggers the retraining process for all input features.

* __Model drift__ : The detection of model drift is achieved by comparing the number of ground truth values that fall outside of the provided confidence bands over a given period of time, such as 10 days. AWS Lambda triggers a retraining task if the total number of such predictions exceeds a certain threshold value.

