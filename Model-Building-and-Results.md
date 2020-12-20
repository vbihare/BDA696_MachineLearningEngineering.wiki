## Data Preprocessing

Not a lot of preprocessing was required, checking for NA and removing some useless and not related columns- game_id, home_team_id, and away_team_id. The next step was to split the data into training and testing data. This split was performed using the [train-test-split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html) method. The data was divided into 85% training and 15% testing. 

After the split was performed, the next step was to build models on the training data. Various Classification models were used to get the best result. Following are techniques we have used:

1. LDA Classifier
2. Logistic Regression
3. Random Forest
4. SVM

Below are the confusion matrix and performance of each model:

## LDA CLassifier

Confusion Matrix for LDA
	Reference

Pred	1	0
1	[19]	[902]
0	[15]	[1039]

#### The accuracy of the LDA Classifier was 0.5357

## Random Forest
Confusion Matrix for RF
	        Reference
        Pred	1	0
       1	[88]	[833]
       0	[88]	[966]

#### The accuracy of the RF Classifier was 0.5337

Below is the Classification for Random Forest
                precision    recall  f1-score   support
           0       0.50      0.10      0.16       921
           1       0.54      0.92      0.68      1054
    
    accuracy                           0.53      1975
   macro avg       0.52      0.51      0.42      1975
weighted avg       0.52      0.53      0.44      1975


## Logistic Regression
Confusion Matrix for Logistic Regression
	Reference
Pred	1	0
1	[87]	[837]
0	[84]	[962]

#### The accuracy of the Logistic Regression was 0.55

Below is the Classification for Logistic Regression
                precision    recall  f1-score   support
           0       0.56      0.12      0.20       921
           1       0.54      0.92      0.68      1054
    
    accuracy                           0.55      1975
   macro avg       0.55      0.52      0.44      1975
weighted avg       0.55      0.55      0.46      1975

## Support Vector Machine
Confusion Matrix for SVM
	Reference
Pred	1	0
1	[89]	[832]
0	[84]	[970]

#### The accuracy of the SVM was 0.54

Below is the Classification for SVM

                precision    recall  f1-score   support
           0       0.51      0.10      0.16       921
           1       0.54      0.92      0.68      1054

    accuracy                           0.54      1975
   macro avg       0.53      0.51      0.42      1975
weighted avg       0.53      0.54      0.44      1975


![ROC](https://user-images.githubusercontent.com/25752026/102705738-bff51f80-4258-11eb-8e09-e6336b07bbb8.png)

## Summary Results
We can see that none of the models performed well. Based on their Accuracy I would say all of them almost performed similarly.

Model                 Accuracy
LDA                   0.5357
Random Forest         0.5337
Logistic Regression   0.55
SVM                   0.54

Next: [Conclusion](https://github.com/vbihare/BDA696_MachineLearningEngineering/wiki/Conclusion)
