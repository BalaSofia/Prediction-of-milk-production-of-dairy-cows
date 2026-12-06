# Ridge Regression with KNN Residual Correction

## 1. Data preparation

### Loading data

The dataset was loaded for further processing and analysis. The data contains the variables required to develop the Ridge Regression model, including milk yield measurements and relevant explanatory variables.

### Splitting data into different groups

To investigate whether model performance differs between groups of animals, the dataset was divided into three subgroups: all cows, heifers, and multiparous cows. This allows the predictive performance of the model to be evaluated both across the entire population and within specific animal groups.

## 2. Ridge Regression

### Splitting the data into training and test sets

The dataset was divided into training and test sets to evaluate the predictive performance of the Ridge Regression model on previously unseen observations. The training set was used for model development and parameter optimisation, whereas the test set was reserved for the final model evaluation.

### Splitting the training data into training and validation sets

The training data were further divided into training and validation sets. The training subset was used to fit the models, while the validation subset was used to assess their performance and identify the optimal regularisation parameter (alpha). This approach allowed model tuning without using the independent test set.

#### All cows

The training and validation sets were created using all available cows, allowing the model to be developed and evaluated across the entire population.

#### Heifers

The same procedure was applied to the heifer subgroup to evaluate the model's ability to predict milk yield in first-parity animals.

#### Other cows

The procedure was repeated for cows with parity greater than one to assess model performance in animals that had previously completed at least one lactation.

### One-hot encoding of categorical variables and scaling of numerical features

Categorical variables were transformed into numerical representations using one-hot encoding. 
Numerical features were standardised using feature scaling to ensure that variables with different measurement scales contributed appropriately to the model. 

### Validation on the training data using different alpha values

Ridge Regression models were fitted using different alpha values to investigate the effect of regularisation strength on predictive performance. The alpha parameter controls the degree of coefficient shrinkage: higher values impose stronger regularisation, reducing the magnitude of the regression coefficients.

#### Milk yield metrics in cows with parity  >  1

The predictive performance of the models was evaluated in cows with parity greater than on. This provided insight into how different regularisation strengths affected the accuracy of predictions in multiparous cows.

#### Milk yield metrics in all cows

The evaluation was also performed using all cows to determine the overall predictive performance of the models across the entire population.

#### Milk yield metrics in heifers

Finally, model performance was evaluated in heifers to investigate whether the choice of regularisation parameter influenced prediction accuracy in first-parity animals.

### Predictions on the test set using Ridge(alpha = 100)

Following the validation procedure, a Ridge Regression model with alpha = 100 was used to generate predictions for the unseen test set. The test data had not been used during model training or parameter selection, providing an independent assessment of the model's generalisation ability.

#### Metrics in all cows

The predictive performance of the final model was evaluated across all cows using the selected milk yield evaluation metrics.

#### Metrics in cows with parity > 1

The model's predictive performance was assessed separately in cows with parity greater than one to determine its ability to predict milk yield in multiparous animals.

#### Metrics in heifers

The same evaluation metrics were calculated for heifers to assess the model's predictive performance in first-parity animals.

## 3. Ridge Regression with KNN Residual Correction

To investigate whether the predictive performance of the Ridge Regression model could be further improved, a combined modelling approach was developed. This approach incorporated a K-Nearest Neighbours (KNN) regression model to correct the residual errors produced by the Ridge Regression model.

### Explanatory description of how the combined model works

The combined model consists of two sequential modelling steps. First, Ridge Regression (alpha = 100) is used to generate the initial predictions of milk yield based on the explanatory variables. The residuals, representing the differences between the observed and predicted milk yield values, are then calculated.

In the second step, a K-Nearest Neighbours (KNN) regression model is trained to predict these residuals based on the explanatory variables. The KNN model identifies observations with similar characteristics and uses their residual values to estimate the prediction error for a given observation.

The predicted residuals are subsequently added to the initial Ridge Regression predictions to obtain the final corrected milk yield predictions.

This approach aims to combine the strengths of both methods: Ridge Regression captures the overall linear relationships between the explanatory variables and milk yield, while KNN residual correction can account for additional local patterns and nonlinear relationships that may not be fully captured by the linear model.

The final prediction is therefore obtained by adding the predicted residual correction to the original Ridge Regression prediction.

### Metrics in all cows

The predictive performance of the combined Ridge Regression and KNN residual correction model was evaluated across all cows.

### Metrics in multiparous cows

The combined model was also evaluated separately in cows with parity greater than one. 

### Metrics in heifers

Finally, the predictive performance of the combined model was assessed in heifers. 
