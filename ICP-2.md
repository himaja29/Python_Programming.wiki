## Converting Weights(lbs) to Kilo Grams
Step-1: Creating a list `lbs_weight_list[]` to read and store the weights from the console dynamically and The list size is the number of students which is read from the console dynamically.               
Step-2: We defined a function `lbsToKilograms(lbs_weight_list)` and created another list `kilogram_weight_list = []` to store the converted weights in kilograms.                                      
Step-3: By using a for loop ,every element in the list `lbs_weight_list[]` is stored in a `variable i` is converted to kilograms by using a `temp variable `                                                     
                                        `temp = round(i / 2.2, 2)`                                             
 Here `round( x [, n] )` is used to round the float result of the `i / 2.2` and Stored in a temp variable.The value stored in temp is append to the list `kilogram_weight_list = []` and the loop iterates again till the end of the list `lbs_weight_list[]`.
Step-4: The Converted weights stored in the list `kilogram_weight_list = []` will be printed.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP2/Screenshots/weights.png)
***
## A program that returns every other char of a given string starting with first using a function named “string_alternative”
Step-1: Reading A String from the console Dynamically.
Step-2: We Defined a function `String_alternative` and By using a For loop with Variable i upto the range of the length of the string.                                            
`if(i%2)==0:`
            `temp = temp+str[i] `
The Character stored in the temp will be printed and loop iterates till the end of the string.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP2/Screenshots/String_Alternative.png)
***

## Finding the wordcount in a file for each line and store in another output file
Step-1: A Text file is created and Some data is written to it.
Step-2: We created a dictionary to stored the words from the text file.By using a for loop ,The words in the file a splited and stored to a `Variable str` and Every word stored in it is verified with the words in the dictionary.If Word is not written to the dictionary,Temp value will be set to 1 and if its already present ,then temp value will be incrimented.
Step-3:All the words count will be written to a new file.
`print(wordcount, file=open("output.txt", "w"))`
![](https://github.com/himaja29/Python_Programming/raw/master/ICP2/Screenshots/wordcount.png)
The sample txt file:
![](https://github.com/himaja29/Python_Programming/raw/master/ICP2/Screenshots/sample.png)
The output text file 
![](https://github.com/himaja29/Python_Programming/raw/master/ICP2/Screenshots/output.png)
