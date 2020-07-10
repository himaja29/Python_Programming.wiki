## 1.using the history object in the source code, plot the loss and accuracy for both training data and validation data.
* Scale the data and change the labels from integer to one-hot encoding

* Create a network using the hidden layers

* Evaluate the model to get the loss and accuracy
Code:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-2/Documentation/1_1.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-2/Documentation/1_2.PNG)
* Using the history object get the accuracy of both train and validation data

* Using the history object get the loss of both the train and validation data

* Plot the above data using matplotlib
Output:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-2/Documentation/1_output.PNG)

***

## 2.plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data
* Select an image index to be displayed

* Display it using imshow() giving image index as a parameter

* Apply inference on the model and display the image again.

* Get the predicted value with pred.argmax()
Code:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-2/Documentation/2_code.PNG)
Output:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-2/Documentation/2_output.PNG)
***
## 3.We had used 2 hidden layers and Relu activation. Try to change the number of hidden layers and the activation to tanh or sigmoid and see what happens
* Change the hidden layers Activation to sigmoid and calculate the accuracy

* There is a decrease in the value of loss calculated.
Code:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-2/Documentation/3_code.PNG)
Output:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-2/Documentation/3_output.PNG)

***

## 4.Run the same code without scaling the images, how the accuracy changes?
* Checking the accuracy changes by not scaling the data before applying the model and predicting the values

* The accuracy has decreased and the loss has increased when we did not scale the data
Code:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-2/Documentation/4_code.PNG)
Output:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-2/Documentation/4_output.PNG)