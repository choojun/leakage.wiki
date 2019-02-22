### Credit card applications

Upon completion of this exercise, you will be able
* to manipulate a data-set with a specific classifier, i.e. **RandomForest (RF)**, with WEKA
* to understand the concept of data pre-processing - feature selection, which reflects the data leakage scenario in data-based learning model

### Requirements:
1. A computer installed with WEKA (Please refer to the setup details in Hands_on 0.1)
2. Refer to some references, e.g.
   * Wikipedia at URLs https://en.wikipedia.org/wiki/Data_pre-processing and https://en.wikipedia.org/wiki/Data_preparation
   * Coursera at URLs:
      * Pre-Processing Data: https://www.coursera.org/lecture/big-data-introduction/step-2-b-pre-processing-data-0RK1t
      * Importance of Data Preprocessing: https://www.coursera.org/lecture/data-genes-medicine/importance-of-data-preprocessing-0Qo23
      * Data Preprocessing Tasks: https://www.coursera.org/lecture/data-genes-medicine/data-preprocessing-tasks-Zdg0l
      * Data Preprocessing: https://www.coursera.org/lecture/advanced-manufacturing-process-analysis/data-preprocessing-3PByv



### Step 1: Locating a data set in WEKA
1. In the WEKA Explorer, locate the data set file, i.e. [creditCardData.csv](https://raw.githubusercontent.com/choojun/2018workshop_mlkl/master/arff/creditCardData.csv), using the **Open file...** in the **Preprocess** tab. 
![](https://github.com/choojun/2018workshop_mlkl/blob/master/webimages/1_creditcard_data.png)
Suppose that we should see the statistical information of dataset as follows.
![](https://github.com/choojun/2018workshop_mlkl/blob/master/webimages/1_creditcard2_data.png)

2. The data summary, which can be found under the data tab, is as follows.
   * **card**: Dummy variable, 1 if application for credit card is accepted, 0 if not
   * **reports**: Number of major derogatory reports
   * **age**: Age n years plus twelfths of a year
   * **income**: Yearly income (divided by 10,000)
   * **share**: Ratio of monthly credit card expenditure to yearly income
   * **expenditure**: Average monthly credit card expenditure
   * **owner**: 1 if owns their home, 0 if rent
   * **selfempl**: 1 if self employed, 0 if not.
   * **dependents**: 1 + number of dependents
   * **months**: Months living at current address
   * **majorcards**: Number of major credit cards held
   * **active**: Number of active credit accounts


### Step 2: Executing the RF model
1. To create the model with the WEKA Explore, click on the Classify tab. This step allows users to select the required model, i.e. RF. Note that the data set is small, with 1319 instances. As such, we adopts the cross-validation method (10-fold) to ensure accurate evaluation of machine learning model. 
    * Click the Choose button, then expand the **trees** branch.
    * Select the **RandomForest** leaf. 

2. Wow... we are able to obtain an accuracy rate of 98% (after clicking on Start)! It is a rare case, as follows. 
![](https://github.com/choojun/2018workshop_mlkl/blob/master/webimages/1_creditcard3_data.png)

### Step 3: Inspecting leakage and re-executing the RF model
1. Inspect the data closely to see if there is a target leakage. 
   * A few attributes look suspicious. As an example, does **expenditure** mean expenditure on this card or on cards used before application? Everyone with card == False had no **expenditures**, while only a few of those with card == True had no **expenditures**. It is not surprising that the RF model is able to produce a high accuracy rate. It seems to be a data leak scenario, where **expenditures** probably means **expenditures on the card they applied for.**.
   * Attributes **share**, **active** and **majorcards** are suspicious too!

2. We run the RF model without leakage by excluding the above-mentioned attributes. Check those attributes at the **Preprocess** tab, and proceed by clicking **Remove** for excluding the selected attributes.
![](https://github.com/choojun/2018workshop_mlkl/blob/master/webimages/1_creditcard4_data.png)

Note that we should have a total of 8 attributes after removing the selected attributes, as follows.
![](https://github.com/choojun/2018workshop_mlkl/blob/master/webimages/1_creditcard5_data.png)

3. Click on the Classify tab, and re-execute with the defined setting by clicking **Start**. Note that the attribute **card** should be used as the target class before executing the RF model.
![](https://github.com/choojun/2018workshop_mlkl/blob/master/webimages/1_creditcard6_data.png)

As can be observed, the accuracy rate is a bit lower now. However, we can expect the model to be right about 82% when it is used for processing new applications. The leaky model would likely do worse than that (even in spite of its higher apparent score in cross-validation).

