## Converting Weights(lbs) to Kilo Grams
Step-1: Creating a list `lbs_weight_list[]` to read and store the weights from the console dynamically and The list size is the number of students which is read from the console dynamically.               
Step-2: We defined a function `lbsToKilograms(lbs_weight_list)` and created another list `kilogram_weight_list = []` to store the converted weights in kilograms.                                      
Step-3: By using a for loop ,every element in the list `lbs_weight_list[]` is stored in a `variable i` is converted to kilograms by using a `temp variable `                                                     
                                        `temp = round(i / 2.2, 2)`                                             
 Here `round( x [, n] )` is used to round the float result of the `i / 2.2` and Stored in a temp variable.The value stored in temp is append to the list `kilogram_weight_list = []` and the loop iterates again till the end of the list `lbs_weight_list[]`.
Step-4: The Converted weights stored in the list `kilogram_weight_list = []` will be printed.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP2/Screenshots/weights.png)