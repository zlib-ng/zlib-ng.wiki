The deflate configuration table used in [zlib-ng](https://github.com/zlib-ng/zlib-ng/blob/aeffa9bbf4ef114ebccddfe45a38c6128437333d/deflate.c#L142) is different than what is used in [zlib](https://github.com/madler/zlib/blob/cacf7f1d4e3d44d871b605da3b647f07d718623f/deflate.c#L134). Due to this difference, the compression speed and ratio at each compression level will vary compared to zlib. These differences are important to note when doing performance comparisons between zlib-ng and zlib or other zlib forks.

## Zlib-ng configuration table

|Level|Good length|Max lazy|Nice Length|Max Chain|Algorithm|
|-|-|-|-|-|-|
|0|0|0|0|0|Store|Store|
|1|4|4|8|4|Deflate quick (Intel)|
|2|4|5|16|8|Deflate fast (Zlib)|
|3|4|6|32|32|Deflate fast (Zlib)|
|4|4|4|16|16|Deflate medium (Intel)|
|5|8|16|32|32|Deflate medium (Intel)|
|6|8|16|128|128|Deflate medium (Intel)|
|7|8|32|128|256|Deflate slow (Zlib)|
|8|32|128|258|1024|Deflate slow (Zlib)|
|9|32|258|258|4096|Deflate slow (Zlib) + [fast-zlib changes](https://github.com/zlib-ng/zlib-ng/issues/97)|

## Zlib configuration table 

|Level|Good length|Max lazy|Nice Length|Max Chain|Algorithm|
|-|-|-|-|-|-|
|0|0|0|0|0|Store|Store|
|1|4|4|8|4|Deflate fast (Zlib)|
|2|4|5|16|8|Deflate fast (Zlib)|
|3|4|6|32|32|Deflate fast (Zlib)|
|4|4|4|16|16|Deflate slow (Zlib)|
|5|8|16|32|32|Deflate slow (Zlib)|
|6|8|16|128|128|Deflate slow (Zlib)|
|7|8|32|128|256|Deflate slow (Zlib)|
|8|32|128|258|1024|Deflate slow (Zlib)|
|9|32|258|258|4096|Deflate slow (Zlib)|
