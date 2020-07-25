Welcome to the GTSFutur wiki!
==============================
Summary
-------
* [GSFutur object](#gsfutur-object) </br>
* [Example use case ](#example-use-case ) </br>
* [Requirements](#quick-methods-explanation ) </br>
* [Quick methods explanation ](#requirements) </br>
* [Why decomposition ?](#why-decomposition-?)</br>


GTSPredictor object
--------------

This object simplify prediction by hidding all the paramaters for the user.
Let's focus on the most important methods : </br>
-fit()  </br>
-predict() </br>
-retrain() </br>
-prediction_eval() </br>
-load_models() </br>

Install
-------
```
pip install GTSFutur
```


Use
---

**Example use case (The dataframe need to have a columns named "time" and one named "y" in order to work)** </br>
my dataframe (df) is like below and have a 200 points seasonal pattern :</br>
"time","y"</br>
"1749-01",58.0</br>
"1749-02",62.6</br>
"1749-03",70.0</br>
...</br>
**Code for prediction 365 steps ahead**
```
from GTSFutur.GTSPredictor import GTSPredictor
model=GTSPredictor()
model.fit(df,look_back=400,freq_period=200,directory="My_directory_name")
prediction,lower,upper=model.predict(steps=365)
```

**Code for prediction 365 steps ahead using the user interface**
```
from GTSFutur.GTSPredictor import GTSPredictor
model=GTSPredictor()
model.fit_with_UI(df,directory="My_directory_name")
prediction,lower,upper=model.predict(steps=365)
```
This will open a matplotlib figure and you will be able to select the seasonal pattern with the mouse


**plot**
```
model.plot_prediction(df,prediction,lower,upper)
```
**reuse a saved model**
```
model=model.reuse(df,directory="My_directory_name")
```
**Retrain the model (on new data for example in order to do incremental learning)**
```
model=model.retrain(df)
```


 Requirements 
------------
pandas </br>
numpy </br>
statsmodels</br>
tensorflow</br>
matplotlib</br>
scipy</br>
sklearn</br>
pickle</br>


Quick methods explanation 
----------------------
**fit needs only three inputs** </br>
  -df : dataframe </br>
     with a time columns (string) and y the columns with the values to forecast. </br>
  -look_back : int </br>
     size of inputs (generaly freq_period *2 but always more than freq_period). </br>
  -freq_period : int </br>
     size in point of the seasonal pattern (ex 24 if daily seasonality for a signal sampled at 1h frequency). </br>
  -directory : str </br> optionnal
     Directory where the models are going to be saved, by default at the root (r".").</br>
     
**Once the model fitted it can by used by applying the predict function which need only two inputs**: </br>
  -steps : int</br>
    number of points you want to forecast, by default 1.</br>
  -frame : Bool</br>
    *If frame == True , compute an 95% intervalle and retruns 3 arrays* | if frame == False return an array with the predicted values </br>
    
**Retrain allows your model to do incremental learning by retraining yours models with new data :**</br>
  -df : dataframe </br>
     with a time columns (string) and y the columns with the values to forecast. </br>
  -look_back : int </br>
     size of inputs (generaly freq_period *2 but always more than freq_period). </br>
  -freq_period : int </br>
     size in point of the seasonal pattern (ex 24 if daily seasonality for a signal sampled at 1h frequency). </br>
  
 **load_models allows to reuse saved model by loading it in the class** : </br>
   -directory : str </br>
     name of directory contaning trend.h5,seasonal.h5,residual.h5 by default (r".") ie root of project</br>
      
**prediction_eval : once the prediction made**</br>
This function compute and print four differents metrics (mse ,mae ,r2 and median) to evaluate accuracy of the model prediction and real_data need to have the same size</br>
   -prediction : array</br>
        predicted values.</br>
   -real_data : array</br>
        real data.</br>
      

