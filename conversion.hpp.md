# Introduction 

Header containing common unit conversions. 

# Table of contents 

## Functions 

| Function | Actions | Notes | 
|---|---|---| 
| dTR | Converts degrees to radians | | 
| dTG | Converts degrees to gradians | | 
| rTD | Converts radians to degrees | | 
| rTG | Converts radians to gradians | | 
| gTD | Converts gradians to degrees | | 
| gTR | Converts gradians to radians | | 

## Macros 

| Macro | Contains | 
|---|---| 
| RECIPROCALOF180 | 1/180 to 100 digits | 
| RECIPROCALOF200 | 0.005 | 
| RECIPROCALOFPI | 1/\_PI\_ | 
| if not defined: \_PI\_ | Pi | 


# Functions 

## sstd::dTR 

```
template <typename floatType, std::enable_if<std::is_floating_point::value, floatType>::type> 
floatType sstd::dTR(floatType degree); 
```

### Parameters 

```
degree 
```

type floatType must be a floating-point type. Throws otherwise. 

### Return value 

Returns the angle in radians from degrees. 

### Example 

```
#include <iostream>                  // std::cout 
#include <sstd/math/conversion.hpp>  // sstd::dTR
#include <sstd/math/const.hpp>       // _PI_

int main() {
    if (sstd::dTR(360) == 2 * _PI_) 
        std::cout << "360 degrees is equal to 2 pi radians."; 
    else 
        std::cout << "This function has a problem."; 
    return 0; 
}
```

<b>Output:</b> 

```
360 degrees is equal to 2 pi radians.
```

### Complexity 

Constant (O(1)) 

### Data races 

Returns a copy. Concurrently converting an angle is safe. 

### Exception safety 

Never throws if parameter is a floating-point number. 

# Macros 

## RECIPROCALOF180 

This macro expands to the value of 1/180 (0.555... recurring) 

This macro is used instead of dividing by 180 because floating-point multiplication is faster than integer division. 

## RECIPROCALOF200 

This macro expands to the value of 1/200 (0.005 exact) 

This macro is used instead of dividing by 200 because floating-point multiplication is faster than integer division. 

## RECIPROCALOFPI 

This macro expands to the value of 1/PI (0.318... irrational) 

This macro is used instead of dividing by pi because floating-point multiplication is faster than integer division. 

## \_PI\_ 

This macro is defined only when [<sstd/math/const.hpp>](https://github.com/Renjian-buchai/c-sstdlib/wiki/const.hpp) is not already defined.  