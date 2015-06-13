# Overview

The project is divided in different .cpp and .hpp files.  

* **main.cpp** : Launch the shell Daemon
* **CMatrix.cpp/.hpp**: matrix object and functions for mathematics.
* **CShell.cpp/.hpp**: contains every function that is needed for the shell. It also contains the analyzeString function that decode and executes what the user have enter.  
* **CStats.cpp/.hpp**: very simple statistics functions (mean, median ...)  

# CMatrix

First thing that came to mind by taking a look at the file: there's a lot of functions.  
There is the CMatrux class that contains:  

* **width** Number of columns
* **height** Number of lines
* **data** What contians the matrix (the nxm numbers)
* **name** A name for the matrix, if the user wants one. 

Then among the functions you'll find the usual:

* **Additions** (matrix + matrix but also matrix + scalar (yes, it does not makes sense in a mathematical point of view. It was just a way for testing and debugging thing. It works like : A[i,j] = A[i,j]+scalar))
* **Multiplications** (matrix x matrix, matrix x scalar, matrix x vector, vector x vector)
* **Transpose**
* **Cholesky** decomposition
* **Jacob**i algorithm (to solve Ax = b)
* **Norm** of a vector
* **LU** decomposition

Of course, you'll also find getters and setters for the CMatrix object.

# CShell

A shell is a CShell object containing:  

* **data** a string containing the commands, or computations wanted by the user
* **nameSession** Name of a session (in order to differenciate several sessions)
* **lineNumber** number of entries in the session  

Important functions are:  

* **analyzeString** Decode character by character the string. In order to executes the actions
* **isOperator** returns if the current character is an operator (*,+,-,/, ...) or not
* **getString/setString**  getters/setters
* **DaemonLaunch** Daemon of the shell (infinite loop, where the user enters the commands)

# CStats

Very, very, very basic operations : 
* Expected value
* mean
* standard deviation
* median

that's all (at least for now, probably forever).
