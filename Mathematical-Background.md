# Introduction of Matrix concept
## Brief overview of Matrix and computations

vector: **v** = [a1 a2 ... an]

Matrix (_nxm_) (n rows and m columns):  
**A**=  

<ul>
<p>|a11 ..... a1n|</p>  
<p>|...................|</p>  
<p>|an1 .....  anm|</p>  
</ul>
Usuals computations (A, and B are nxm Matrix, and **v** is a vector):  
* A*B  
* A.\*B (element-wise multiplication)  
* A* **v** (results in vector)  
* <a href="http://www.codecogs.com/eqnedit.php?latex=A^{-1}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?A^{-1}" title="A^{-1}" /></a> (inverse of matrix. usually not computed)  
* A+B  
* A' (transpose of A)
* com(A) (Commatrix of A)
* det(A) (determinant of A)

## Important properties
### determinant
It is a value associated with squarred matrix It carries important informations about matrix.  
For _2x2_ matrix with values :  
A =  
<ul>
<p>|a b|</p>
<p>|c d|</p>
</ul>
It is: _ad_ - _cb_  

For _3x3_ matrix with values :  
A =  
<ul>
<p>|a b c|</p>
<p>|d e f|</p>
<p>|g h i|</p>
</ul>
It is: (_aei_ + _bfg_ + _cdh_) - (_ceg_ + _bdi_ + _afh_)  

For more than _2x2_ matrix, the matrix needs to be divided into smaller _2x2_ matrix and the determinant of each sub-matrix has to be computed.  

There is several methods to compute in faster way the determinant of a matrix. Usually using eigenvalues and matrix factorization.

### eigenvalues \& eigenvectors

An eigenvector **v**  of a matrix A is a vector such as:  
A **v** = s **v**  
Where s is called eigenvalue of A.  
Note that det(A) = Product of eigevalues of A.  
An other way of finding the eigenvalues of A is to solve the equation:  
det(A-sI) = 0  
where I is the identity matrix (zero everywhere 1 one the diagonal).  


## Factorizations
### SVD
### EVD
A = X*S*inv(X)  
S containing the eignevalues of A on its diagonal
### LU
A = LU  
L: Lower triangular  
U :Upper triangular
### Choleski
A = LL'
## Solving Ax = b

Let's take the equation : Ax = b (1)  
The easiest way to see a solution is x = b<a href="http://www.codecogs.com/eqnedit.php?latex=A^{-1}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?A^{-1}" title="A^{-1}" /></a>  

However, we usually don't compute the inverse of a regular Matrix. It's too much time consuming. There is other solutions. The one CIFM uses is : the Jacobi Algorithm.  

## Jacobi algorithm

The algorithm is only working for diagonally dominant matrix (that means: |A[i,i]| >= sum(|A[i,j]|)).  

First, A is decomposed as: A = D+R, where D is only the diagonal of A.  
Then, we build the following sequence:  

x(k+1) = inv(D)(b-Rx(k))  

This is done until convergence (spectral radius of inv(D)*R < 1, spectral radius being the supremum of the absolute values). 

# Links
Here is everything needed to know in order to understand CIFM.
Some intersesting links to take a look:

http://en.wikipedia.org/wiki/Matrix_(mathematics)
http://en.wikipedia.org/wiki/Determinant
http://www.netlib.org/utk/papers/autoblock/node2.html
http://rosettacode.org/wiki/Cholesky_decomposition#C
https://www3.nd.edu/~zxu2/acms40390F12/Lec-7.3.pdf