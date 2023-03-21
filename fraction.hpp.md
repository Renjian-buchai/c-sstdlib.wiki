# Introduction 

Header for fraction handling.

This header is focused on 'pure' fractions. This means the following:
- No floating point inputs on the quotient,
- No arithmetic with floating point numbers, and
- Avoid mixed numbers

This is a way to increase accuracy of integral calculations on rational numbers. The aim of this header is for precise yet flexible integral calculations.

However, since not all calculations can be done on integrals, this header does provide the functionality to:
- Convert fractions to long doubles.

List of utility included:
- Character output in fractional (and improper fractional) form,
- Character output in mixed form, and
- Simplification of fractions.

Operations included:
- Adding      (fraction to fraction, int to fraction, fraction to int),
- Subtracting (fraction from fraction, int from fraction, fraction from int),
- Multiplying (fraction by fraction, fraction by int, int by fraction), and
- Dividing    (Fraction by fraction, fraction by int, int by fraction).
Of the above, fractions are simplified automatically by default.

Things to implement in the future: 
- Conversion of floating point numbers to fractions 
- A way to disable simplification of fractions 
- Add equivalent methods into the class itself 
- Make a fraction type that is not externally mutable 

# Table of contents 

## Classes
- Fraction 

## Functions 
- fractionAdd 
- fractionSub
- fractionMult
- fractionDiv

# Classes 

## sstd::fraction 

`class fraction;` 

Fractions are rational numbers. They are comprised of a numerator, and a denominator, where the denominator cannot be 0. The fraction's value is equal to the numerator divided by the denominator. This allows for more precise rational calculations, because fractions are not subject to the fuzzy arithmetic of floating point numbers. The tradeoff of which would be that you can only use rational numbers, and can only multiply integers and fractions to each other. 

Note: Fractions are, by default, in fractional form. They are occasionally coined improper fractions when the fraction's numerator is greater than the fraction's denominator. The umbrella term: 'fractional form' refers to all fractions, improper or not. 

### Properties

Precise non-integral calculations 
- Mentioned above. Calculations are more accurate due to fewer floating point calculations. 

Slower calculations 
- Not a primitive type, so calculations are naturally slower. 

Externally mutable 
- Attributes of the class can be modified and accessed externally. 

### Methods 
| Method name | Actions | 
|---|---| 
| [(Constructor)](https://github.com/Renjian-buchai/c-sstdlib/wiki/fraction.hpp#stdfractionfraction) | Constructs fraction | 
| toFraction | Converts mixed number to fractional form | 
| toMixed | Converts fraction to mixed number | 
| toDec | Converts fraction to a floating point number | 
| printMixed | Prints fraction as a mixed number | 
| printFraction | Prints fraction in fractional form | 
| simplify | Simplifies fraction | 

### std::fraction::fraction 

(1): `fraction \<object-name\>;`<br>
(2): `fraction \<object-name\>(long long numr, long long denr);`<br>
     `fraction \<object-name\> = fraction(long long numr, long long denr);` <br> 
(3): `fraction \<object-name\>(long long quot, long long numr, long long denr);`<br>
     `fraction \<object-name\> = fraction(long long quot, long long numr, long long denr);` 

(1): Empty fraction constructor. Numerator is initialised as 0, denominator is initialised at 1. <br>
(2): Fraction constructor. Numerator is initialised to numr, denominator is initialised to denr. <br> 
(3): Mixed number constructor. Quotient is initialised to quot, numerator is initialised to numr, denominator is initiialised to denr. 

Example: 

```
#include <fraction.hpp> 

int main() {
    sstd::fraction one;             // Constructor (1) 
    sstd::fraction two(1, 2);       // Constructor (2) 
    sstd::fraction three(1, 1, 2);  // Constructor (3) 

    // Print each fraction as a fraction 
    one.printFraction(); 
    two.printFraction(); 
    there.printFraction(); 

    std::cout << "\n";  // Buffer 

    // Print each fraction as a mixed number 
    one.printMixed(); 
    two.printMixed(); 
    three.printMixed(); 

    return 0; 
}
```

Output: 

```
0 / 1 
1 / 2 
3 / 2 

0, 0 / 1 
0, 1 / 2 
1, 1 / 2 
```

Exceptions: 

Throws std::invalid_argument exception "DivideBy0Error" when denominator is 0 when created with constructor. 