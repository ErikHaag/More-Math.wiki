# Matrix
## Constructor
### Columns
the number of columns this matrix will have.
### indices
The values in the matrix in reading order of LTR. can be Numbers, BigInts, or Rationals. They all get converted to Rationals.

    let A = new Matrix(2, [1, 2, 3, 4]);

If indices is the string "identity", creates an identity matrix of given size.
## Methods
### add
adds argument to `this` element-wise

    let A = new Matrix(2, [1n, 3n, 4n, new Rational(5n, 2n)]);
    let B = new Matrix(2, [new Rational(1n, 2n), 1n, 4n, -1n]);
    A.add(B);

A=![](https://latex.codecogs.com/svg.image?\\begin{bmatrix}\\frac{3}{2}&4\\\\8&\\frac{3}{2}\\end{bmatrix})

### addRow
adds a scaled copy of one row to another
#### arguments
1. source (BigInt): the row to add
1. destination (BigInt): the row added to
1. scale (BigInt/Rational): a row multiplier before adding (defaults to 1)

[//]: # (list end)

    let A = new Matrix(3, [1n, 2n, 3n, 2n, 5n, 1n, 2n, 3n, 0n]);
    A.addRow(0n, 1n, -2n);
    A.addRow(0n, 2n, new Rational(1n, 3n));

A=![](https://latex.codecogs.com/svg.image?\\begin{bmatrix}1&2&3\\\\0&1&-5\\\\\\frac{7}{3}&\\frac{11}{3}&1\\end{bmatrix})
### augment
appends the colums of argument to the right of `this`

    let A = new Matrix(2, [1n, 2n, 4n, 5n, 7n, 8n]);
    let B = new Matrix(1, [3n, 6n, 9n]);
    A.augment(B);

A=![](https://latex.codecogs.com/svg.image?\\begin{bmatrix}1&2&3\\\\4&5&6\\\\7&8&9\\end{bmatrix})
### clone

### dotProduct

### gaussianElimination

### hadamardProduct

### inverse

### isSquare

### kroneckerProduct

### outerProduct

### product
the standard matrix product

    let A = new Matrix(1, [1n, 2n, 3n, 4n]);
    let B = new Matrix(4, [2n, 3n, 5n, 2n]);
    A.product(B);
A=![](https://latex.codecogs.com/svg.image?\\begin{bmatrix}2&3&5&2\\\\4&6&10&4\\\\6&9&15&6\\\\8&12&20&8\\end{bmatrix})
### swapRows

### toLatex
returns the LaTeX code corresponding to `this`

    let A = new Matrix(2, [1, 2, new Rational(2n,3n), 10]);
    console.log(A.toLatex()); // "\begin{bmatrix}1&2\\\frac{2}{3}&10\end{bmatrix}"

### transpose
flips the entries of `this`