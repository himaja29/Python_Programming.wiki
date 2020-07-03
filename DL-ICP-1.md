## 1.Use the use case in the class:
# a.Add more Dense layers to the existing code and check how the accuracy changes.
Code:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-1/Documentation/1_code.PNG)
* Load the dataset using pandas
* Split the data into train and test using train_test_split() method
* Create a Sequential model by creating a classifier for sequential()                                                                   
`my_first_nn = Sequential()`
* Add the hidden and output layers to classifier
* Compile the classifier to define the loss function, the optimizer and the metrics.                                                             
`y_first_nn.compile(loss='binary_crossentropy', optimizer='adam', metrics=['acc'])`
* Fit the data into model using the classifier                                                                                                    
`my_first_nn_fitted = my_first_nn.fit(X_train, Y_train, epochs=100,verbose=0,initial_epoch=0)`
* Get the summary and Evaluate the model by applying summary() and evaluate()                                                                      
Output:                                                                                                                                                  
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-1/Documentation/1_output.PNG)

***

## 2.Change the data source to Breast Cancer dataset available in the source folder and make required changes                                          
Code:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-1/Documentation/2_code.PNG)
* Load the dataset using pandas
* slice the data into x and y
* Fit label encoder and return encoded labels
* Split the data into train and test using train_test_split() method
* Create a Sequential model by creating a classifier for sequential()
* Add the hidden and output layers to classifier
* Compile the classifier to define the loss function, the optimizer and the metrics.
* Fit the data into model using the classifier
* Get the summary and Evaluate the`` model by applying summary() and evaluate()
Output:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-1/Documentation/2_output.PNG)
## 3.Normalize the data before feeding the data to the model and check how the normalization change your accuracy
Code:
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-1/Documentation/3_code.PNG)
* Create a classifier for StandardScaler() to normalize the data
`sc = StandardScaler()`
* Fit transform the data
* Create a Sequential model by creating a classifier for sequential()                                                            
`my_first_nn1 = Sequential() `
* Add the hidden and output layers to classifier
* Compile the classifier to define the loss function, the optimizer and the metrics.
* Fit the data into model using the classifier
* Get the summary and Evaluate the model by applying summary() and evaluate()
Output:                                                                                                              
https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-1/Documentation/3_output.PNG