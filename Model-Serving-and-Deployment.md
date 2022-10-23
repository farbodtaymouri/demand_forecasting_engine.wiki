# Training and Serving Deployment

Deployment for training is done via several AWS services which allows CI/CD. In more detail:

![deployment](https://github.com/farbodtaymouri/demand_forecasting_engine/blob/main/gitimage/deployment.png)

* The input data for training is located in Training Amazon S3;
* AWS Lambda starts training whenever any updates happen in the Training Amazon S3. In addition, Lambda can be configured to initiate retraining in response to a variety of events. For instance, retraining every month on the first day of the month;

