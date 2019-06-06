Welcome to the zlib-ng wiki!

### Dual-Linking zlib and zlib-ng

In order to link both zlib and zlib-ng in the same executable:

* Define ZLIB_CONST in zlib
* Compile without ZLIB_COMPAT in zlib-ng

[Compile Options](Compile-Options)