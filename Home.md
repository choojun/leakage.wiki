## Machine Learning and Data Leakage


### What is Machine Learning?
Machine learning (ML) addresses the question of how to build computers that improve automatically through experience. The adoption of data-intensive ML methods can be found throughout science, technology and commerce, leading to more evidence-based decision-making in our daily life, which is not limited to health care, manufacturing, education, financial modeling, policing, and marketing. ML is having a substantial effect on many areas of technology and science, see more examples of recent applied success stories as reported in the [_Science_](https://doi.org/10.1126/science.aaa8415) article.


### Data leakage on data-based ML models
More specifically, ML is a computerized systems/models that are able to perform certain tasks with improved performance over time based on _experience_. ML algorithms acquire structural descriptions from examples, e.g. data, rules, etc. Structural descriptions represent patterns explicitly, which can be used 
* to predict an outcome in a new situation
* to understand and explain how a prediction is derived

A challenge occurs on data-based learning model:
* accurate during training, however
* inaccurate during operation

We define this occasion as data leakage, and categorizes into
1. [Leaky Predictors](Leaky-Predictors)
2. [Leaky Validation Strategies](Leaky-Validation-Strategies)

Data leakage occurs in many data science applications. Careful separation of training and validation data is a first step. Leaking predictors are a more frequent issue. A combination of caution, common sense and data exploration are useful in identifying leaking predictors in data-based learning models.


![](https://3qeqpr26caki16dnhd19sv6by6v-wpengine.netdna-ssl.com/wp-content/uploads/2016/07/Data-Leakage-in-Machine-Learning.jpg)

Photo by [DaveBleasdale](https://www.flickr.com/photos/sidelong/20147524535/), some rights reserved.



