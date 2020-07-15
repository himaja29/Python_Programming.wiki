### Deep Learning Lesson3: Word Embedding
In this ICP we worked on applying the word embedding layer to the Sequential Keras model to analyze the text.

###  Use Case: Sentiment Analysis on the IMDB dataset
## Task 1: Mistakes in the Source Code
There are three mistakes in the given source code.

* The input dimension value is missing and since we have 2000 number words, the input_dim is given as 2000.

* The output neurons should be 3 as there are three values in the target column of the dataset.

* The activation function should be Softmax as it works better for the Multiclass classification compared to Sigmoid.
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/1.1.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/1.2.PNG)



***

## Task 2: Applying the Embedding Layer
* We applied the one embedding layer and observed the Loss and Accuracy values.
* The Loss value increased from 1.05 to 1.42 and Accuracy value dropped from 0.50 to 0.48.
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/2.1.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/2.2.PNG)
***


## Task 3: Use Case : 20_newsgroup data set
* We applied the same process for the News group dataset and calculated the Accuracy and Loss values.
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/3.1.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/3.2.PNG)

***



###  Bonus:
## Task 1: Loss and Accuracy Curve
* We plotted the loss and accuracy curve for all the models.
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/Bonus_1.1.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/Bonus_1.2.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/Bonus_1.3.PNG)

***

## Task 2: Predicting the Sample data
We provided a sample test data to model and predicted the value using the predict class method, compared with the actual value.
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/Bonus_2.1.PNG)
![](https://github.com/himaja29/Python_Programming/raw/master/DL-ICP-3/Documentation/Bonus_2.2.PNG)
***


