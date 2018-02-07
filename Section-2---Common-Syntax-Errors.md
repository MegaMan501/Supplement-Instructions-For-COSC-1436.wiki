
## Syntax Error 
* **Easiest Error to find because the program will not compile with a syntax error.**<br>
  * Syntax is the vocabulary used to write a program's: 
  * Reserved words (Keywords) - int, double, etc..
  * Identifies (variables, functions, classes, enums, structures)
  * Example: 
  ```c++
  int number; // correct 
  intnumber; // incorrect
  ```
## Run-Time Error
* Run-Time errors occurs when the program attempts to carry out a operation that is impossible to do.
* Invalid memory access
* Example: 
```c++
int a = 5, b = 0, c; 
c = a / b; // incorrect, divided by zero
```

## Logical Errors
* Usually caused by incorrect sequence of statements
* Very difficult to find logical errors because the code will compile and run but will produce incorrect results
* **Most Commonly Due to an incorrect boolean expression**

More Info: [https://www.geeksforgeeks.org/errors-in-cc/](https://www.geeksforgeeks.org/errors-in-cc/)