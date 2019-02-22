It occurs when we aren't careful distinguishing training data from validation data. For example, this happens if we run pre-processing (e.g. fitting the selected feature/data column for missing values) before invoking the train_test_split processes. Validation is meant to be a measure of how the model does on data it hasn't considered before. In other words, validation are 
* Aims to measure the performance of a trained model, and
* Performed with data, which should be an unseen data.

Precaution for this type of data leakage, perform the following actions:
* Distinguish training data from validation data.
* Exclude any validation data from any type of fitting, e.g. pre-processing (in fitting missing values).

Check out the case study [here](Case-study-of-Data-Leakage).