## Differences between Python 2 and Python 3 version

* In python 2 , print is a statement but in python 3 print statement is replaced with print().
* The result from the division of any two numbers is rounded to the nearest integer in python2 whereas python 3 gives the expected result.
* In python2 strings are stored as ASCII but in python3 text strings are Unicode by default.

****
## Deleting any two characters and reversing the resultant string

Step-1: Reading the string dynamically from the console and storing it in a variable called var2     
Step-2: We are deleting the first two characters and reversing the string using python slicing concept.        
                                   `var2[:1:-1]`              
Here we are deleting the characters with indices 0 and 1. Later the resultant string is reversed using step operator.

![](https://github.com/himaja29/Python_Programming/raw/master/ICP1/Screenshots/deleteReverse.png)

****
## Taking two numbers from user and performing arithmetic operations on them

Step-1 : Reading two numbers from the console dynamically      
Step-2 : We defined a function called `arithmeticOperations()` and created a dictionary data type called switcher in it for performing arithmetic operations where 1 represents addition, 2 represents subtraction, 3 represents multiplication and 4 represents division.        
Step-3 : This function takes corresponding number as input and performs the corresponding arithmetic operation and displays the resultant output.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP1/Screenshots/Basic_Operations.png)

****

##  Replacing each occurrence of ‘python’ with ‘pythons’ without using regex

Reading input sentence from the console and storing in variable named "sentence". Here we used an built-in function called replace() which replaces a specified phrase with another specified phrase.

`string.replace(oldvalue, newvalue, count)`

![](https://github.com/himaja29/Python_Programming/raw/master/ICP1/Screenshots/reverseString.png)




