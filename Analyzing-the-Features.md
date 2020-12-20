## Understanding the Features

As we have seen various features were developed and hence to analyze and understand the following techniques were used:
* Bruteforce plots- These are the variable combination plots that help us understand the relationship between two variables
* Difference with Mean of Response plots
* Correlation matrix- To understand which variables are highly correlated and may cause problems in model building
* Response vs Predictor plots
* Ranking and Variable Importance

## Difference with Mean of Response plots

Below is some mean of response plots I got:

Total Averages
![image](https://user-images.githubusercontent.com/25752026/102705027-d6977880-4250-11eb-9255-044a0a898f65.png)
Extra bases on long hits_diff
![image](https://user-images.githubusercontent.com/25752026/102705046-0b0b3480-4251-11eb-8b9b-67a5156892ad.png)
total_bases_diff
![image](https://user-images.githubusercontent.com/25752026/102705062-37bf4c00-4251-11eb-81d8-8324ff64fcfe.png)
Batting Average Difference
![image](https://user-images.githubusercontent.com/25752026/102705089-8371f580-4251-11eb-8ded-bf741107c707.png)

## BruteForce 3-d plots
By making the difference in mean calculations for 2 predictors/independent variables the BruteForce plots are generated.  These are then plotted against each other to see whether there is an essential relationship between the variables. Below are some of the plots that are:

![image](https://user-images.githubusercontent.com/25752026/102705236-27a86c00-4253-11eb-9629-bc5628b9263f.png)
![image](https://user-images.githubusercontent.com/25752026/102705239-31ca6a80-4253-11eb-9196-2f24c002bd6a.png)


## Correlation Matrix

![image](https://user-images.githubusercontent.com/25752026/102705141-1579fe00-4252-11eb-85ee-b34ed0cd2a9b.png)

## Response vs Predictor

Based on the type of response and the type of predictor, the response vs Predictor relationship is plotted. It typically implies some particular form of relationship or trend between the two. 

![image](https://user-images.githubusercontent.com/25752026/102705255-76560600-4253-11eb-959b-7cfb12272491.png)

## Ranking plots
![image](https://user-images.githubusercontent.com/25752026/102705223-09db0700-4253-11eb-95cc-5123c06d67ce.png)

All the above plots did not significantly help to determine the relationship, hence we will include all the predictors for model building. The next step is model building and their analysis.

Next:[Model Building](https://github.com/vbihare/BDA696_MachineLearningEngineering/wiki/Model-Building-and-Results)

