![](UTA-DataScience-Logo.png)

# Binary Rainfall Prediction Using XGBoost

* **Summary**
This repository holds an attempt to apply XGBoost to predict the probability of rainfall using meteorological features using data from the "Binary Prediction with a Rainfall Dataset" (https://www.kaggle.com/competitions/playground-series-s5e3/overview).

## Overview

**Definition of the tasks / challenge**

This problem was a straightforward binary classification problem with the goal of predicting whether rain will occur given ample meteorological data. In this binary classification problem, "1" represents the rain output, and "0" represents the no-rain output. However, the Kaggle problem expects probabilities, not only 0/1 predictions, and requires the usage of ROC-AUC curves and statistics as a competition assessment metric. 

**My Approach** 
The approach in this repository follows inital exploratory data analysis on both the training and testing datasets; utalization of normalized graphs/charts to compare features and datapoints to study feature relationships; selection of XGBoost as the main model; creating training-validation-test subsets (70%/15%/15% split); analsyising inital perforamnce via ROC-AUC; and training and outputting the model on the training data to acertain perdicted probablities on Kaggle's provided test.csv. 

**Summary of the performance achieved**

Validation Results: 
- ROC-AUC: 0.842
- Accuracy: 85.0%
- Precision: 87.2%
- Recall: 93.9%
- F1: 90.4%

Internal Test Results: 
- ROC-AUC: 0.891
- Accuracy: 85.4%
- Precision: 87.6%
- Recall: 94.0%
- F1: 90.7%

In summary, the XGBoost model performed consistently across both the validation and internal test sets. The Kaggle problem is graded through an ROC-AUC metric, which resulted in about the same across the datasets as well (84% for validation and 89% for internal tests). Overall the results were very similar between the two datasets, which shows that the model was able to maintain consistent performance on unseen data. 

## Summary of Workdone

### Data

In the begnning, I started with analysiing the CSV-based input data. The offical Kaggle training dataset had 2,190 observations, 11 input features (after removing the id), and 1 target variable (rainfall). The offical Kaggle test data included 730 observations. To train/optimize the model, I utalized a 70% training, 15% validation, 15% internal testing split for the subset. Then, I trained that model, after achiving optimal results, on the entntire training dataset before generating the Kaggle predictions.

#### Preprocessing / Clean up

The only modification that were made to the dataset was removing the "id" feature from the model inputs and fixing up one missing value in the test dataset. The official Kaggle dataset had no missing values, but the offical Kaggle test set had one missing "winddirection" feature value.

To improve upon this, the missing value was replected with the median from the training data because medians are less affected by extreme values. As for the outliers, that was determined using IQR, and I decided not to remove the outlier because unusual weather obserbations may be legitmate conditions to consider. No one-hot encoding was needed and no scaling was needed thanks to XGBoost (a tree-based model that does not require feature scaling). 

#### Data Visualization

The exploratory analysis showed that cloud coverage, sunshine, and humidity appeared to provide some of the clearest separation between rainfall and no-rainfall observations.

## Cloud Coverage
![Cloud Distribution](images/cloud_distribution.png)

Rainfall observations generally showed higher cloud coverage compared with no-rainfall observations.

## Sunshine
![Sunshine Distribution](images/sunshine_distribution.png)

Rainfall observations were generally associated with lower amounts of sunshine.

## Humidity
![Humidity Distribution](images/humidity_distribution.png)

Rainfall observations generally occurred at higher humidity levels compared with no-rainfall observations.

## Feature Pairplot
![Pairplot](images/pairplot.png)

The pairplot showed that combinations of cloud coverage, sunshine, humidity, and windspeed provide some separation between rainfall and no-rainfall observations.

### Problem Formulation

The dataset had 11 numerical meterological features and the output was the probability between 0 and 1 representing the likelihood of rainfall. For the model that was used, XGBoost was utalized because it works well with numerial tabular data, handles non-linear relationships, interactions between features, and does not require feature scaling. As for the hyperparameters that were utalized: 

- learning_rate = 0.1
- max_depth = 12
- gamma = 0
- colsample_bytree = 0.4
- reg_alpha = 0.00001
- reg_lambda = 0.01
- objective = binary:logistic
- eval_metric = auc
- random_state = 42

These paramaters were inspired and informed by a research paper called "Harnessing LSTM and XGBoost algorithms for storm prediction" by Frifra A, Maanan M, Maanan M, Rhinane H. This is not a claim saying that these hyperparaters are optimal for this Kaggle dataset, it is what was used during the model configuration and directly correlates to the performance. ROC-AUC was used for evaluation. 

### Training

The model was trained in Python through Jupyter Notebook on a Macbook Air. The training split contained 70% of the labeled dataset, and the validation and internal test sets were kept separate. The model was evaluated on the validation data first, and then the internal test set. This was done and compared agasint eachother to see if the perforamnce correlated and were similar. After that, the final XGBoost model was trained on the complete labeled training dataset. 

### Performance Comparison

* Clearly define the key performance metric(s).
* Show/compare results in one table.
* Show one (or few) visualization(s) of results, for example ROC curves.

| Dataset | ROC-AUC | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|---:|
| Validation | 0.842 | 0.851 | 0.872 | 0.939 | 0.904 |
| Internal Test | 0.891 | 0.854 | 0.876 | 0.940 | 0.907 |

The results between the validation and the internal test were rather similar, even down to the ROC-AUC scores. One thing to call out is the recall score, which was about 94% for both subsets, which means that the model was able to correctly identify most of the observations where rainfall actually occurred. The other metrics measured, such as the F1 scores, recall, precision, and accuracy, show that the model performed consistently on unseen data. 

## Internal Test ROC Curve

![Internal Test ROC Curve](images/test_roc_curve.png)

The internal test ROC curve achieved an AUC of 0.891, showing that the XGBoost model was able to distinguish between rainfall and no-rainfall observations reasonably well.

Validation Confusion Matrix:
47, 34
15, 232

Internal Test Confusion Matrix:
48, 33
15, 233

The interesting score here is the high recall, which shows that the model correctly identified most of the observations where rainfall occurred. 

As for the confusion matrix for the validation result, this shows that the model was able to correctly classify 47 no-rainfall observations and 232 rainfall observations; however, it did not do well for 34 observations, as it misclassified them and missed 15 actual rainfall observations. 

As for the confusion matrix for the internal test, the model correctly classified 48 no-rainfall observations and 233 rainfall observations. However, it misclassified 33 no-rainfall observations as rainfall and missed 15 actual rainfall observations.

### Conclusions

In conclusion, early data exploration showcases that features such as cloud, sunshine, and humidity were promising predictors for the model to utilize to see if rainfall would occur on a day. As for the ML model used, XGBoost successfully learned meaningful rainfall patterns, and it proved to be an effective model for this task. Looking at the performance, the validation and internal-test metrics were consistent with each other, and there was a high recall value for both, meaning that the model was able to identify most rainy observations within the split. However, according to the confusion matrices that were generated, it shows that the model still had the potential to produce false positives for rainfail, although that count compared to the successes is rather low. 

### Future Work

In the future, I would like to use more ML models and compare the results with XGBoost to see which model yields the best performance. Couple models that I look forward to using would be logistic regression, random forest, and gradient boosting. Another method I would like to use for the next time would be using hyperparameter tuning through GridSearchCV or RandomizedSearchCV. These tools are part of the scikit-learn library and assist in hyperparameter tuning to find the optimal configuration settings for a machine learning tool. This will assist in performance, and if I were to use it for all the different models, then I can better maximise performance. 

Other studies that can be done starting from here can be, for example, comparing rainfall models trained on different geographic regions. This can help to see how well the relationships between weather variables and rainfall generalise. If this is done to its full extent, a model can be created to generalise rainfall prediction internationally, idealistically. 

## How to reproduce results

To reproduce the results, you need to start by cloning the GitHub repository, downloading the Kaggle competition data (train.csv, test.csv, and sample_submission.csv), gathering all the files in the same notebook, installing required packages, opening the notebook in Jupyter Notebook or JupyterLab, and then running all the cells from top to bottom. 

The notebook performs initial data exploration, preprocessing, train/validation/test splitting, XGBoost training, evaluation, final training, Kaggle test prediction, and submission formatting and output (submission.csv). 


### Overview of files in repository

* Rainfall_Prediction_Implementation.ipynb: Main notebook containing Data Exploration, preprocessing, visualization, model training, evaluation, and Kaggle predictions.
* images: a folder that includes all the images used within the README (diagrams, graphs, etc.)
* README.md: Project overview and reproduction instructions.

### Software Setup

Packages Utalized:
* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* xgboost

PIP Install Command: 
* pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter

### Data

The data is available from Kaggle's Binary Prediction with a Rainfall Dataset competition (https://www.kaggle.com/competitions/playground-series-s5e3/data). The files that are included within this folder include: train.csv, test.csv, sample_submission.csv. 

As for preprocessing, the train.csv includes all the labels, inclduing the rainfall labels. The test.csv includes all the features expect the rainfall labels (used to predict the rainfall). Test.csv includes 1 missing numerical value within the "winddirection" feature. To process this, fill the value in with the median. 

### Training

In order to train the model, you need to ran the main jupyter notebook. The training dat is split into 70/15/15 of the trainng data for model development. The performance is checked based on the validation and interal test data. Later, XGBoost is fitted on X_train and y_train using the entire labeled training dataset. This is done before the Kaggle prediction. 

#### Performance Evaluation

The performance evaluation is done through the ROC-AUC metric. The perforance is based on its accuracy, precison, recall, F1-score, confusion matrix, and the curve. 


## Citations

* Frifra A, Maanan M, Maanan M, Rhinane H. Harnessing LSTM and XGBoost algorithms for storm prediction. Sci Rep. 2024 May 18;14(1):11381. doi: 10.1038/s41598-024-62182-0. PMID: 38762598; PMCID: PMC11102452.
* Walter Reade and Elizabeth Park. Binary Prediction with a Rainfall Dataset. https://www.kaggle.com/competitions/playground-series-s5e3, 2025. Kaggle.








