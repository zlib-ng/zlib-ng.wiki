Welcome to the zlib-ng wiki!

### Dual-Linking zlib and zlib-ng

In order to link both zlib and zlib-ng in the same executable:

* Define ZLIB_CONST in zlib
* Compile without ZLIB_COMPAT in zlib-ng

### Zlib-ng and zlib Deflate Algorithms

|Level|Zlib-ng Algorithm|Zlib Algorithm|
|-|-|-|
|0  |Store|Store|
|1  |Intel deflate quick|Zlib deflate fast|
|2-3|Zlib deflate fast|Zlib deflate fast|
|4-6|Intel deflate medium|Zlib deflate slow|
|7-9|Zlib deflate slow|Zlib deflate slow|

[Compile Options](Compile-Options)