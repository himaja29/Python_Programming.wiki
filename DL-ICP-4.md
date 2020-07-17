
## 1.Follow the instruction given in the ICP doc and then report how the performance changed. (apply all at once)

Implementation:
Reading the cifar10 data                                                                                                                                   
Splitting the data into train and test data                                                                                                               
Changing to float type and dividing it by 255 to normalize the data.                                                                                 
Change the categorical data to numerical data with encoding.                                                                                       
Creating the Sequential model.                                                                                                                           
Adding Conv2D layer and activation: Relu output-shape 64 feature maps with a size of 3×3.                                                                  
Adding dropout layer 0.2.                                                                                                                                  
Adding Conv2D layer and activation: Relu output-shape 128 feature maps with a size of 3×3.                                                                  
Adding MaxPooling2D layer of pool size (2,2).                                                                                                               
Applying Flattening on the layer                                                                                                                               
Adding a final layer of softmax to generate the predicted outputs.                                                                                                  
Compiling the model.                                                                                                                                    
Fitting the model.                                                                                                                                           
Evaluating the model                                                                                                                          
Save the .h5 model.                                                                                                                                                                                                                                                      
Code and output:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-4/Documentation/1.1.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-4/Documentation/1.2.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-4/Documentation/1.3.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-4/Documentation/1.4.PNG)
**Observation:**
After adding the required layers given in the ICP, the accuracy has reduced to 48.21% which means that adding extra layers with different features, the complexity of the model increases, and the accuracy decreases.

## 2: Predict the first 4 images of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

Implementation:
* Finding the predicated value using the model. predict bypassing the test image
* Applying predict_classes to the same test image
* Looping to get the 4 images.
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-4/Documentation/2.1.PNG)


***
## 3: Visualize Loss and Accuracy using the history object

Implementation:
* Applying the train and test object to model.fit() to get a history object.
* Finding accuracy and validation accuracy using history objects and plotting the graph.
* Finding loss and validation loss using history object and plotting the graph.
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-4/Documentation/3.1.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-4/Documentation/3.2.PNG)

***


## Bonus: Program the question 2 using the saved model (.h5 model)

Implementation:
* Using saved the model from question 1
* Finding the predicated value using model.predict by passing the test image
* Applying predict_classes to the same test image
* Looping to get the 4 images.
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-4/Documentation/2.2.PNG)