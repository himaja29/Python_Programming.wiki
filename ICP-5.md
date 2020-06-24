## 1. Delete all the outlier data for the GarageArea field 
![](https://github.com/himaja29/Python_Programming/raw/master/ICP-5/Documentation/Scatterplot_code.png)
Step-1: First aquire the data and create environment and save the columns which are required Garagearea and Saleprice.                                   
Step-2: Plot the data with anamolies using Scatter from matplotlib.                                   
![](https://github.com/himaja29/Python_Programming/raw/master/ICP-5/Documentation/Scatterplot_output1.png)                                    
Step-3: Now find out the outliers in the data using Z-score and Threshold value.Here The data which has threshold value greater than 3 is considered as outliers and Those points should be dropped.                                                                                                          
`z = np.abs(stats.zscore(data))`                                                                                                              
`threshold = 3`                                                                                                                                 
`modified_data = data[(z < 3).all(axis=1)]`                                                                                                        
Step-4:The modified data after deleting the outliers will be plotted.                                                                                 
![](https://github.com/himaja29/Python_Programming/raw/master/ICP-5/Documentation/Scatterplot_output2.png)          

***
## 2.Create Multiple Regression for the “wine quality” dataset.In this data set “quality” is the target label.
Code: ![](https://github.com/himaja29/Python_Programming/raw/master/ICP-5/Documentation/Task-2_code.png)
Step-1: Import the data set                                                                                                                        
Step-2:Using the dataframe from pandas find the null values and sum them.Give the columns name to the new data.Fill the missing values with average values.                                                                                                                                                                                                                                                                      
`nulls = pd.DataFrame(data.isnull().sum().sort_values(ascending=False)[:25])`                                                                               
Step-3: save the numerical values and pass it to the method called corr().  Filter and sort the output to print.                                                                                   
`corr = numeric_features.corr()`                                                                                                         
Step-4:Drop the columns which are having less correlation value with target class and store remaining data to new variable `train_dt`           
`train_dt = data.select_dtypes(include=[np.number]).interpolate().dropna()`                                                                                                                                                      
Step-5:Now split the data using `train_test_split`.                                                                                                   
Step-6:Build a linear model and  Create a classifer for linear model regression and fit the data to classifer and predict the target value.                    
Step-7:r-squared value is a measure of how close the data are to the fitted regression line using model.score() method                                      
`MSE = mean_squared_error(y_test, predict)`                                                                                                             
Step-8:The RMSE measures the distance between our predicted values and actual values using model.mean_squared_error() method                                     
`r2_score = r2_score(y_test,predict)`                                                                                                                            
Output: ![](https://github.com/himaja29/Python_Programming/raw/master/ICP-5/Documentation/Multiple_regre_output.png)