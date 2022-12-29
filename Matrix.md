# Matrix
## Constructor
### Columns
the number of columns this matrix will have.
### ...indicies
the values in the matrix in reading order. can be Numbers, BigInts, or Rationals. they all get converted to Rationals.

    let A = new Matrix(2,1,2,3,4);
## Methods
### toLatex 
returns a Latex string representing the Matrix.

    let A = new Matrix(2,1, 2, new Rational(2n,3n), 10);
    console.log(A.toLatex()); // "\begin{bmatrix}1 & 2 // \frac{2}{3} & 10 \end{bmatrix}"
A = ![](https://latex.codecogs.com/svg.image?\begin{bmatrix}1&2\\\\\frac{2}{3}&10\end{bmatrix})

the Latex of a Matrix is not easy to follow, so I'll use codecogs Latex renderer to show matrices after the code runs.
Unfortunately the renderer doesn't allow me to color the background, so you might want to change to light mode as black on grey isn't the easiest to read.
### clone
returns a copy of the matrix so you can manipulate it without affecting the original.

    let A = new Matrix(2,1,2,3,4);
    let copy = A.clone();
    copy.gaussianElimination();
A = ![](https://latex.codecogs.com/svg.image?\\begin{bmatrix}1&2\\\\3&4\\end{bmatrix})

copy = ![](https://latex.codecogs.com/svg.image?\\begin{bmatrix}3&4\\\\0&\frac{2}{3}\\end{bmatrix})

### swapRows
swaps 2 rows of a matrix, where the top row is row 0

     A = new matrix(2,1,2,3,4,5,6);
     A.swapRows(0,2);

A = ![](https://latex.codecogs.com/svg.image?\\begin{bmatrix}5&6\\\\3&4\\\\1&2\\end{bmatrix})

### addRow
adds one a multiple of one row to another

    let A = new Matrix(3,1,2,3,4,5,6);
    let B = A.clone();
    A.addRow(0,1,new Rational(-1n));
    B.addRow(0,1);

A = ![](https://latex.codecogs.com/svg.image?\\begin{bmatrix}1&2&3\\\\3&3&3\\end{bmatrix})

B = ![](https://latex.codecogs.com/svg.image?\\begin{bmatrix}1&2&3\\\\5&7&9\\end{bmatrix})



