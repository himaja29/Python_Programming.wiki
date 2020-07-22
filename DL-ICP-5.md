## 1.Save the model and use the saved model to predict on new text data
ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”
* Saved the model as model.h5 
* Used the saved model on the new text data i.e, **A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump**
* The sentiment of the data is predicted as **positive**
* Calculated the accuracy of the model.
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/1.1.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/1.2.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/1.3.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/1.4.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/1.5.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/1.6.PNG)
***
## 2.Apply GridSearchCV on the source code provided in the class
* sequential model is created and labelencoder is also created and data is fitted into the model.
* GridSearchCV is applied on the code
`grid  = GridSearchCV(estimator=model, param_grid=param_grid, n_jobs=1)`
* The best result is calculated as 0.67 using epchos :2 
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/2.1.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/2.2.PNG)


***
## Apply the code on spam data set available in the source code
* First spam.csv is loaded and The code is applied on the data.
* The accuracy is predicted as 0.97.
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/3.1.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/3.2.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/3.3.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-5/Documentation/3.4.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-5/Documentation/3.5.PNG)