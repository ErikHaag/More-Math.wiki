# MathJS
MathJS is an object that has some functions used internally. But you can use them too! All functions are compatible with [BigInts](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt).
## Functions
### gcd (greatest common divisor)
Takes 2 arguments and returns the greatest integer that divides into them both.
> `console.log(MathJS.gcd(5n,3n));
> // 1n \n
> console.log(MathJS.gcd(10n,4n));
> // 4n`
### abs (absolute value)
A version of [`Math.abs();`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/abs) that accepts BigInts
