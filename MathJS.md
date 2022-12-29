# MathJS
MathJS is an object that has some functions used internally. But you can use them too! All functions are compatible with [BigInts](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt).
## Functions
### gcd (greatest common divisor)
Takes 2 arguments and returns the greatest integer that divides into them both.

`MathJS.gcd(5n,3n); // 1n`

`MathJS.gcd(10n,4n); // 2n`

### abs (absolute value)
A version of [`Math.abs();`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/abs) that accepts BigInts

`MathJS.abs(-1n); // 1n`

`Math.abs(-1n); // Cannot convert a BigInt value to a number`

### defactor
divides the second argument into the first argument until it can't do the division, then returns the quotient.

`MathJS.defactor(128, 2); // 1`

`MathJS.defactor(128,3); // 128`

### bigFactorial
returns a BigInt equating to the argument [factorial](https://en.wikipedia.org/wiki/Factorial), because why not.

`MathJS.bigFactorial(7); // 5040n`

`MathJS.bigFactorial(5n); // 120n`

### calculateConstants
computes rational approximations of [e](https://en.wikipedia.org/wiki/E_(mathematical_constant)) and [pi](https://en.wikipedia.org/wiki/Pi) and the argument determines the number of terms. default is 50 terms of the series.

`MathJS.constants.calculateConstants();`

`MathJS.constants.calculateConstants(100);`

## constants
### pi
The ratio of a circles circumference to its diameter. Well, a rational approximation anyways.

`MathJS.constants.pi.value(); // 3.1214754032892937`

### e
Eulers constant, no surprises.

`MathJS.constants.e.value(); // 2.718281828459045`