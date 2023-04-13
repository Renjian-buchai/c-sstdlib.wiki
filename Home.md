# C++ Sub-standard Library Wiki

Welcome to the C++ Sub-standard library wiki! 

The C++ Sub-standard library is a set of header files that contain useful tools that can be included in your programs under the namespace sstd. 

## Headers 

The headers are placed in a strict heirarchical system. This means that the following can all be included, even the headings. Including the headings also include the header files beneath them. 

> e.g.: <br>Including `Substandard` would include everything in this library; including `IO` would include everything in `IO`; and including `Math` would include everything in `Math`. 

| Legend | Meaning | 
|---|---| 
| #\<header-name\> | Included in all header files in category. | 
| !\<header-name\> | Depreciated. | 
| !\<header-name\>! | No longer supported. | 
| \<\<header-name\>\> | Unit tests. Ignore. | 

### Substandard.hpp
- IO.hpp
  - printCont.hpp
- Math.hpp
  - [fraction.hpp](https://github.com/Renjian-buchai/c-sstdlib/wiki/fraction.hpp)
  - matrix.hpp 
  - mathutils.hpp
  - [const.hpp](https://github.com/Renjian-buchai/c-sstdlib/wiki/Const.hpp)
  - [conversion.hpp](https://github.com/Renjian-buchai/c-sstdlib/wiki/conversion.hpp) 
- Except.hpp 
  - invCall.hpp 