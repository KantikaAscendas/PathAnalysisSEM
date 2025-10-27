
<a id="TMP_127b"></a>

# Regression analysis
<!-- Begin Toc -->

## Table of Contents
&emsp;[STEP 0: Load Example Data (same variables as SPSS) AMOS IBM software](#TMP_1d76)
 
&emsp;[Model Structure](#TMP_1065)
 
&emsp;[STEP 1: Model 1 – Predict Interest from Perfgoal, Mastery, Anxiety](#TMP_2fe1)
 
&emsp;[STEP 2: Model 2 – Predict Achievement from Interest](#TMP_8ee8)
 
&emsp;[STEP 3: Combine Results in a Summary Table](#TMP_13c9)
 
&emsp;[STEP 4: Path Diagram Visualization](#TMP_8045)
 
<!-- End Toc -->
<a id="TMP_1d76"></a>

# STEP 0: Load Example Data (same variables as SPSS) AMOS IBM software

Suppose we imported the SPSS .sav file into MATLAB as a table named Data 


Columns: perfgoal, achieve, mastery, interest, anxiety


For demo purposes, we simulate with sample values (you can replace with real SPSS data)


[https://www.youtube.com/watch?v=roWTULimNPk](https://www.youtube.com/watch?v=roWTULimNPk)


[https://www.youtube.com/watch?v=xAVHnSMxW0c&t=450s](https://www.youtube.com/watch?v=xAVHnSMxW0c&t=450s)


[https://www.youtube.com/watch?v=ZhsuNbC43w0](https://www.youtube.com/watch?v=ZhsuNbC43w0)


[https://www.youtube.com/watch?v=0N4Q8zZijcI](https://www.youtube.com/watch?v=0N4Q8zZijcI)


![image_0.png](./README_media/image_0.png)

<a id="TMP_1065"></a>

# Model Structure

Observed variables:

-  **perfgoal** (Performance goal) 
-  **mastery** (Mastery goal) 
-  **anxiety** 
-  **interest** (Outcome / dependent variable) 
-  **achieve** (Another outcome not yet connected) 

**Error terms:**

-  **e1** → residual/error for *interest* 
-  **e2** → residual/error for *achieve* 
```matlab
perfgoal = [99.90 32.26 24.98 58.09 26.74 3.95 43.72 22.23 24.44 32.69 47.51 37.80 67.72 42.56 37.46 27.98 32.66 65.63 18.39 43.06 99.90 11.57 15.58 27.80 30.26 38.03 19.52 49.25 38.71 37.00 14.93 43.06 54.72 58.01 32.41]';
achieve  = [6.13 1.63 2.28 2.38 5.13 4.13 3.50 3.38 1.38 2.88 1.88 2.25 2.75 3.00 3.38 3.00 3.38 2.75 2.63 3.25 4.13 3.00 5.50 4.00 5.50 1.63 2.38 5.00 3.50 2.88 4.88 3.25 2.63 2.00 3.38]';
mastery  = [5.71 1.43 2.29 2.29 4.57 3.00 3.43 3.14 2.14 1.14 3.57 2.43 1.86 2.86 4.71 1.71 1.86 1.00 1.43 6.00 5.00 6.00 1.86 3.71 3.86 2.14 3.00 4.71 3.57 3.00 6.86 2.86 1.00 1.29 3.00]';
interest = [6.00 4.00 2.00 4.00 5.00 4.00 5.00 4.50 4.00 3.00 3.00 2.00 3.00 3.00 2.50 1.00 1.50 1.50 5.00 7.00 7.00 5.50 5.50 5.50 6.00 6.00 3.00 5.50 7.00 6.00 6.00 3.00 1.00 2.00 3.00]';
anxiety  = [1.67 6.33 3.67 4.67 3.33 4.33 7.00 2.67 4.67 5.67 3.00 3.00 5.00 3.33 5.00 5.67 4.00 4.33 3.33 4.67 4.33 2.67 6.33 3.33 4.00 4.67 3.00 6.33 2.67 1.33 5.00 4.67 6.33 6.00 6.33]';

T = table(perfgoal, mastery, anxiety, interest, achieve);
```
<a id="TMP_2fe1"></a>

# STEP 1: Model 1 – Predict Interest from Perfgoal, Mastery, Anxiety

Amos model structure:

 $$ \textrm{interest}=\beta_1 \left(\textrm{perfgoal}\right)+\beta_2 \left(\textrm{mastery}\right)+\beta_3 \left(\textrm{anxiety}\right)+\epsilon_1 $$ 

 $$ \textrm{achieve}=\beta_4 \left(\textrm{interest}\right)+\epsilon_2 $$ 

**You can use Regression Learner App**


![image_1.png](./README_media/image_1.png)


 **Select Data set** variable name : T 


 **and select "Response"** is interest 


![image_2.png](./README_media/image_2.png)

```matlab
mdl1 = fitlm(T, 'interest ~ perfgoal + mastery + anxiety');
disp('--- Model 1: Predicting Interest ---');
```

```matlabTextOutput
--- Model 1: Predicting Interest ---
```

```matlab
disp(mdl1);
```

```matlabTextOutput
Linear regression model:
    interest ~ 1 + perfgoal + mastery + anxiety

Estimated Coefficients:
                    Estimate         SE         tStat        pValue  
                   ___________    ________    _________    __________

    (Intercept)         2.3058       1.174        1.964      0.058555
    perfgoal       -0.00020163    0.011758    -0.017148       0.98643
    mastery            0.70975     0.16869       4.2075    0.00020453
    anxiety          -0.094437     0.18263     -0.51709       0.60876

Number of observations: 35, Error degrees of freedom: 31
Root Mean Squared Error: 1.46
R-squared: 0.406,  Adjusted R-Squared: 0.348
F-statistic vs. constant model: 7.05, p-value = 0.000951
```


The model display also shows the estimated coefficient information, which is stored in the `Coefficients` property. Display the `Coefficients` property.

```matlab
mdl1.Coefficients
```


| |Estimate|SE|tStat|pValue|
|:--:|:--:|:--:|:--:|:--:|
|1 (Intercept)|2.3058|1.1740|1.9640|0.0586|
|2 perfgoal|-2.0163e-04|0.0118|-0.0171|0.9864|
|3 mastery|0.7097|0.1687|4.2075|2.0453e-04|
|4 anxiety|-0.0944|0.1826|-0.5171|0.6088|



You can find these statistics in the model properties (`NumObservations`, `DFE`, `RMSE`, and `Rsquared`) and by using the `anova` function.

```matlab
anova(mdl1,'summary')
```


| |SumSq|DF|MeanSq|F|pValue|
|:--:|:--:|:--:|:--:|:--:|:--:|
|1 Total|110.7429|34|3.2571|NaN|NaN|
|2 Model|44.9173|3|14.9724|7.0511|9.5138e-04|
|3 Residual|65.8256|31|2.1234|NaN|NaN|


```matlab
corrplot(T)
```

![figure_0.png](./README_media/figure_0.png)


Use [`plot`](https://www.mathworks.com/help/releases/R2025b/stats/linearmodel.plot.html) to create an added variable plot (partial regression leverage plot) for the whole model except the constant (intercept) term.

```matlab
plot(mdl1)
```

![figure_1.png](./README_media/figure_1.png)

**Residuals — Model Quality for Training Data**

```matlab
plotResiduals(mdl1)
```

![figure_2.png](./README_media/figure_2.png)

```matlab
plotResiduals(mdl1,'probability')
```

![figure_3.png](./README_media/figure_3.png)

**Plots to Understand Predictor Effects**


This example shows how to understand the effect each predictor has on a regression model using a variety of available plots.


Examine a slice plot of the responses. This displays the effect of each predictor separately.

```matlab
plotSlice(mdl1)
```

![figure_4.png](./README_media/figure_4.png)
<a id="TMP_8ee8"></a>

# STEP 2: Model 2 – Predict Achievement from Interest

![image_3.png](./README_media/image_3.png)

```matlab
mdl2 = fitlm(T, 'achieve ~ interest');
disp('--- Model 2: Predicting Achievement ---');
```

```matlabTextOutput
--- Model 2: Predicting Achievement ---
```

```matlab
disp(mdl2);
```

```matlabTextOutput
Linear regression model:
    achieve ~ 1 + interest

Estimated Coefficients:
                   Estimate      SE       tStat       pValue  
                   ________    _______    ______    __________

    (Intercept)     2.0176     0.44698    4.5138    7.6691e-05
    interest       0.30864     0.10031    3.0769     0.0041863

Number of observations: 35, Error degrees of freedom: 33
Root Mean Squared Error: 1.06
R-squared: 0.223,  Adjusted R-Squared: 0.199
F-statistic vs. constant model: 9.47, p-value = 0.00419
```


From Regression App we export trainedModel

```matlab
[trainedModel, validationRMSE] = trainRegressionModel(T)
```

```matlabTextOutput
trainedModel = struct with fields:
           predictFcn: @(x)linearModelPredictFcn(predictorExtractionFcn(x))
    RequiredVariables: {'perfgoal'  'mastery'  'anxiety'  'interest'}
          LinearModel: [1x1 LinearModel]
                About: 'This struct is a trained model exported from Regression Learner R2025b.'
         HowToPredict: 'To make predictions on a new table, T, use: ↵  yfit = c.predictFcn(T) ↵replace 'c' with the name of the variable that is this struct, e.g. 'trainedModel'. ↵ ↵The table, T, must contain the variables returned by: ↵  c.RequiredVariables ↵Variable formats (e.g. matrix/vector, datatype) must match the original training data. ↵Additional variables are ignored. ↵ ↵For more information, see How to predict using an exported model.'

validationRMSE = 0.9349
```

<a id="TMP_13c9"></a>

# STEP 3: Combine Results in a Summary Table

manual

```matlab
results = table(["Perfgoal→Interest";"Mastery→Interest";"Anxiety→Interest";"Interest→Achieve"], ...
                [mdl1.Coefficients.Estimate(2:4); mdl2.Coefficients.Estimate(2)], ...
                [mdl1.Coefficients.pValue(2:4); mdl2.Coefficients.pValue(2)], ...
                'VariableNames', {'Path','Coefficient','pValue'});
disp(results);
```

```matlabTextOutput
           Path            Coefficient      pValue  
    ___________________    ___________    __________

    "Perfgoal→Interest"    -0.00020163       0.98643
    "Mastery→Interest"         0.70975    0.00020453
    "Anxiety→Interest"       -0.094437       0.60876
    "Interest→Achieve"         0.30864     0.0041863
```

<a id="TMP_8045"></a>

# STEP 4: Path Diagram Visualization
```matlab
nodes = {'Perfgoal','Mastery','Anxiety','Interest','Achieve'};
edges = {'Perfgoal','Interest'; 'Mastery','Interest'; 'Anxiety','Interest'; 'Interest','Achieve'};
weights = [mdl1.Coefficients.Estimate(2:4); mdl2.Coefficients.Estimate(2)];
G = digraph(edges(:,1), edges(:,2), weights);
figure;
plot(G,'Layout','layered','EdgeLabel',string(round(G.Edges.Weight,2)),'ArrowSize',12);
title('Path Diagram: Amos Model Replicated in MATLAB');
```

![figure_5.png](./README_media/figure_5.png)

**Summary**

-  **Mastery (+)** and **Perfgoal (+)** significantly increase Interest. 
-  **Anxiety (−)** significantly decreases Interest. 
-  40.6% of the variance in Interest is explained — same as Amos’s R². 

You can obtain the **same numerical results in MATLAB** using:

-  `fitlm` for regression paths 
-  `corrplot` to check inter\-variable correlations 
-  `digraph` to draw the path diagram 

https://www.mathworks.com/help/stats/fitlm.html?s\_tid=srchtitle\_support\_results\_1\_fitlm


https://www.mathworks.com/help/matlab/ref/digraph.html

