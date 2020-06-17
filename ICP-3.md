## 1. Create a class Employee, count the number of Employees, inherit properties into class Full time Employee class
Step-1:Here we create a class name Employee with parameterized constructor as employee details.

Step-2:Define function to calculate Total employees and average salary of employees.

Step-3:Create `fulltimeEmployee class` and inherit the properties of the `Employee class`.

Step-4:In the main function Create an object for the Employee class by adding employees and object for the `fulltimeemployee class` and call the member functions in `Employee class` for results.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP3/Outputs/Employee.png)

***
## 2. Web scraping                                                                                
Step-1:Using the code we open the url and parse the html file importing `beautifulsouptitle`.                 
Step-2:string is used to get the title of the page.                                                 
`print("\nTitle of web page:",soup.title.string)  `                                                       
Step-3:Using `find_all` method to collect all `<a> tags` and save the `href `of each link into the output file using `writelines()`.
![](https://github.com/himaja29/Python_Programming/raw/master/ICP3/Outputs/Webscraping.png)

***
## 3. Numpy
Step-1:In The code we used numpy to generate random list with dimensions 20 between 1-20 and reshape the list into an array[4][5]
`array1 = list1.reshape((4, 5))`
Step-2:To change the value of highest value of each row to zero, first save all the indexes of max values into list using arange() and argmax()                                                                                            
`indexes = np.arange(array1.shape[0]), np.argmax(array1, axis=1)  `                                                                                                        and the change the values of that array index into 0.                                                               
`array1[indexes] = 0`                                                                                                
![](https://github.com/himaja29/Python_Programming/raw/master/ICP3/Outputs/Replacemaxvalue.png)
