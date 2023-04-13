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
- Conversion of floating point numbers to fractions 
- Methods that mutate the individual fractions 

Operations included:
- Adding      (fraction to fraction, int to fraction, fraction to int),
- Subtracting (fraction from fraction, int from fraction, fraction from int),
- Multiplying (fraction by fraction, fraction by int, int by fraction), and
- Dividing    (Fraction by fraction, fraction by int, int by fraction).
Of the above, fractions are simplified by default.

# Table of contents 

## Classes
- Fraction 

## Functions 
- add 
- sub
- mult
- div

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
| Method name | Actions | Notes | 
|---|---|---|
| [(Constructor)](https://github.com/Renjian-buchai/c-sstdlib/wiki/fraction.hpp#stdfractionfraction) | Constructs fraction | 
| [toFraction](https://github.com/Renjian-buchai/c-sstdlib/wiki/fraction.hpp#sstdfractiontofraction) | Converts mixed number to fractional form | 
| toMixed | Converts fraction to mixed number | 
| toDec | Converts fraction to a floating point number | 
| fromDec | Converts a floating point number to a fraction | 
| printMixed | Prints fraction as a mixed number | Only defined if <sstd/printCont.hpp> is included. 
| printFraction | Prints fraction in fractional form | Only defined if <sstd/printCont.hpp> is included. 
| simplify | Simplifies fraction | 
| add | Adds a fraction to another fraction/integral. | 
| sub | Subtracts an integral/fraction from a fraction/integral. | 
| mult | Multiplies a fraction by a fraction/integral. | 
| div | Divides a fraction by a fraction/integral. | 
| getNum | Returns numerator. | 
| getDen | Returns denominator. | 
| getQuo | Returns quotient. | 

### sstd::fraction::fraction 

```
(1): fraction \<object-name\>;<br>
(2): fraction \<object-name\>(long long numr, long long denr);<br>
     fraction \<object-name\> = fraction(long long numr, long long denr); <br> 
(3): fraction \<object-name\>(long long quot, long long numr, long long denr);<br>
     fraction \<object-name\> = fraction(long long quot, long long numr, long long denr); 
```

(1): Empty fraction constructor. Numerator is initialised as 0, denominator is initialised at 1. <br>
(2): Fraction constructor. Numerator is initialised to numr, denominator is initialised to denr. <br> 
(3): Mixed number constructor. Quotient is initialised to quot, numerator is initialised to numr, denominator is initiialised to denr. 

Example: 

```
#include <iostream> 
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

<b>Exceptions:</b> 

Throws std::invalid_argument exception "DivideBy0Error" when denominator is 0 when created with constructor. 

### sstd::fraction::toFraction

Converts mixed number to fractional form. Short circuits immediately if already in fractional form. 

<b>Parameters:</b>

Null

<b>Return value:</b> 

Null

Example: 
```
#include <fraction.hpp> 
#include <iostream> 

int main() {
    sstd::fraction fraction1(1, 5, 8);  // Constructs a mixed number 1, 5/8. 

    std::cout << "fraction1 contains: " 
              << fraction1.quotient << ", " 
              << fraction1.numerator << "/" 
              << fraction1.denominator 
              << std::endl; 

    fraction1.toFraction();             // Converts mixed number to fraction. 

    std::cout << "fraction1 contains: "      // Cannot use fraction1.printFraction()
              << fraction1.quotient << ", "  // because this method is called 
              << fraction1.numerator << "/"  // within. 
              << fraction1.denominator;        

    return; 
}
```

Output: 

```
fraction1 contains: 1, 5/8
fraction1 contains: 0, 13/8
```

<b>Complexity:</b>

Constant [O(1)]

<b>Data races:</b>

If the quotient is 0 (therefore the fraction is in fractional form), short circuits. 
Concurrently converting the fraction is safe. 

<b>Exception safety:</b>

No-throw guarantee: This method never throws exceptions. 
The copy construction or assignment of the returned iterator is also guaranteed to never throw.

### sstd::fraction::toMixed

Converts a fraction to a mixed number. Short circuits immediately if fraction is already a mixed number. 

<b> Parameters </b> 

Null 