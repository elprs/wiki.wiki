Arithmetic Functions
To accompany the arithmetic operators, JavaScript comes with a library of arithmetic functions you can call on, as follows (the initial uppercase M in Math is necessary because JavaScript is case-sensitive):

Math.abs(a) Returns a as a positive number (or 0 if a is 0).

Math.acos(a) Returns the arccosine of a.

Math.asin(a)Returns the arcsine of a.

Math.atan(a)Returns the arctangent of a.

Math.atan2(a,b)Returns the arctangent of a / b.

Math.ceil(a)Rounds up to return the integer closest to a.

Math.cos(a)Returns the cosine of a.

Math.exp(a)Returns the exponent of a (Math.E to the power a).

Math.floor(a)Rounds down to return the integer closest to a.

Math.log(a)Returns the log of a base e.

Math.max(a,b)Returns the maximum of a and b.

Math.min(a,b)Returns the minimum of a and b.

Math.pow(a,b)Returns a to the power b.

Math.random()Returns a floating point random number greater than or equal to 0, but less than 1 (from 0 to 0.999…).

Math.round(a)Rounds up or down to return the integer closest to a.

Math.sin(a)Returns the sine of a.

Math.sqrt(a)Returns the square root of a.

Math.tan(a)Returns the tangent of a.

You should be familiar with most of these. For example, to return the square root of 64, you use the following:

Math.sqrt(64) // Returns 8

But there are a couple that need a little more explaining, such as Math.abs(). What this does is take any value (negative, zero, or positive), and if it is negative, turn it into a positive value, like this:


The other function needing extra explanation is Math.random(). This returns a floating point value with a statistically random value (although not truly random) between 0 and 1. Therefore, for example, if you have to emulate a 12-sided dice, you must multiply the result of the function call and turn it into an integer, like this:

Math.floor(Math.random() * 12) // Returns 0 – 11

This expression returns a value between 0 and 11.999 recurring, which is first turned into an integer, by dropping the floating point part of the number using the Math.floor() function. The result is a value between 0 and 11.

Note 	
If, for example, you need your random number to be a value between 1 and 12 (rather than 0 through 11), simply add 1 to this result.