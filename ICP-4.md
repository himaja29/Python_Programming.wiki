## 1.The correlation between ‘survived’ (target column) and ‘sex’ column for the Titanic use case in class.
Code and output:
![](https://github.com/himaja29/Python_Programming/blob/master/ICP-4/Documentation/Correlation_code.png)
Step-1: In the above code ,We have read the both datasets train and test using `read_csv` and comibed both the data sets.
`combine = [train_df, test_df]`                                                                   
Step-2: The both columns sex and survived are grouped using sex and the mean of the survived is calculated after sorting them. so that the correlation is calculated.                                                     
output shows correlation values of females survived as 0.74(>0.5)

***


## 2. Implement Naïve Bayes method using scikit-learn library and Use train_test_split to create training and testing part
Code:
![](https://github.com/himaja29/Python_Programming/blob/master/ICP-4/Documentation/Naive_bayes_code.png)
Step-1: The dataset from the local system is read using `read_csv` and the data is preprocessed                         
Step-2: The processed data is split into training data and testing data using `train_test_split`                              
`X_train,X_test,Y_train,Y_test=model_selection.train_test_split(X,Y,test_size=0.2,random_state=20)`                       
Step-3: Classifier is created by using GaussianNB() and trained by using the training data.                             
Step-4: Predict the class label by using the testing data.                      
Output:                       
![](https://github.com/himaja29/Python_Programming/blob/master/ICP-4/Documentation/Naivebayes_output.PNG)


***
## 3.Implement linear SVM method using scikit library
Code:
![](https://github.com/himaja29/Python_Programming/blob/master/ICP-4/Documentation/Svm_code.png)
Step-1: The dataset from the local system is read using `read_csv` and the data is preprocessed    
Step-2: The processed data is split into training data and testing data using `train_test_split` 
`X_train, X_test,Y_train, Y_test = train_test_split(X, Y, test_size=0.2,random_state=20) `
Step-3: Linear SVM Classifier is created by using SVC(kernel = 'linear').Classifier is then trained by feeding it with training data.                                                                                       
Step-4: Predict the class label by using the testing data.  
Step-5: The accuracy and classification are calculated using the following code                                     
`print("accuracy score:", metrics.accuracy_score(Y_test, Y_pred))`
`print("classification_report\n", metrics.classification_report(Y_test, Y_pred))`
OUTPUT:
![](https://github.com/himaja29/Python_Programming/blob/master/ICP-4/Documentation/svm_output.PNG)