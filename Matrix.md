# Matrix
## Constructor
### Columns
the number of columns this matrix will have.
### ...indicies
the values in the matrix in reading order. can be Numbers, BigInts, or Rationals. they all get converted to Rationals.

    let A = new Matrix(2,1,2,3,4);
## toLatex 
returns a Latex string representing the Matrix.

    let A = new Matrix(2,1, 2, new Rational(2n,3n), 10);
    console.log(A.toLatex()); // "\begin{bmatrix}1 & 2 // \frac{2}{3} & 10 \end{bmatrix}"
A = ![](https://latex.codecogs.com/svg.image?\begin{bmatrix}1&2\\\\\frac{2}{3}&10\end{bmatrix})

the Latex of a Matrix is not easy to follow, so I'll use codecogs Latex renderer to show matrices after the code runs.

## clone
