## 1.Apply K means clustering in this data set provided below:
 * Remove any null values by the mean.
 * Use the elbow method to find a good number of clusters with the KMeans algorithm
In the code,we first import the data file
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/Kmeans_code1.png)
* We will find and print the values of the tenure column from the data.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/output1.png)
* Find All the null values sum them up and sort it.  These null values are replaced with the mean values of that column.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/output2.png)
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/output3.png)
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/Kmeans_code2.png)
* The elbow method is used to know the number of clusters by setting range from 1 to 7.
* append the kmeans inertia to the array wcss and plot it as the y axis on the plot x axis being the number of clusters
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/elbow_method1.png)

***
## 2.Calculate the silhouette score for the above clustering
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/Kmeans_code2.png)
* from the graph we get the optimized clusters and apply that to the kmeans clusters value
* Using kmeans classifier fit the data and get the predicted data
* find the score using the method silhouette_score(x,y_cluster_kmeans) parameters being data and predicted data
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/output4.png)

***
## 3.Try feature scaling to see if it will improve the Silhouette score
## 4.Apply PCA on the same dataset.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/Kmeans_code3.png)
* create an instance for the Standardscaler() method later fit the data into the instance and transform the data using transform() method and save to a data variable for further use.
* use the kmeans classifier predict the cluster for each data point and predict the cluster for each data point
* we get the score after scale data now we create a instance for PCA
* transform scaled data to PCA with transform() method.
### Bonus Points
## 1.Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/Kmeans_code4.png)
* By using the kmeans classifier predict the cluster for each data point and predict the cluster for each data point for the PCA applied data
get the score after applying scaler, PCA and Kmeans
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/output4.png)
# 2.Visualize the clustering of first bonus question
* Use Scatter plot to visualize                                                                                                                    
![](https://github.com/himaja29/Python_Programming/raw/master/ICP6/Documentation/Visual_of_clusters.png)