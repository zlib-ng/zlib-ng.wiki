Welcome to the zlib-ng wiki!

### Dual-Linking zlib and zlib-ng

In order to link both zlib and zlib-ng in the same executable:

* Define ZLIB_CONST in zlib
* Compile without ZLIB_COMPAT in zlib-ng

### Zlib-ng Deflate Levels

|Level|Algorithm|
|-|-|
|0  |Store|
|1  |Intel deflate quick|
|2-3|Zlib deflate fast|
|4-6|Intel deflate medium|
|7-9|Zlib deflate slow|

[Compile Options](Compile-Options)