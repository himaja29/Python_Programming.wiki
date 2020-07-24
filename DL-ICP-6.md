## Task 1&2:
* Add one more hidden layer to the autoencoder
 * Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

# Implementation:
* Importing the required libraries.
* Creating the encoding model. Adding one more hidden layer with relu activation.
* Creating the decoder model.
* Compiling the autoencoder model.
* Creating train and test data and splitting it.
* Fitting the autoencoder model and creating the history object with 5 epochs. Then using autoencoder to predict the data on test data.
* Plotting 10 images of original and reconstruction ones.                                                                                                 
**Code and output:**
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/1.1.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/1.2.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/1.3.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/1.4.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/1.5.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/1.6.PNG)


***
## Task 3: Repeat the question 2 on the denoisening autoencoder

# Implementation:
* Adding noise factor of 0.5 to the train and test data.
* Creating the decoder model.
* Compiling the autoencoder model.
* Creating train and test data and splitting it.
* Fitting the autoencoder model and creating the history object with 5 epochs. Then using autoencoder to predict the data on test data.                       
**Code and output:**
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/2.1.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/2.2.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/2.3.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/2.4.PNG)
![](https://github.com/himaja29/Python_Programming/blob/master/DL-ICP-6/Documentation/2.5.PNG)