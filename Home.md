Welcome to the zlib-ng wiki!

### Table of Contents

* [Build tips](Build-tips)
* [Common build problems](Common-build-problems)
* [Compile options](Compile-options)
* [Deflate config comparison](Deflate-config-comparison)
* [Git workflow tips](Git-workflow-tips)
* [In the media](In-the-media)

## Zlib supported buildsystems
|                         | Zlib-ng 2.0.x  | Zlib-ng 2.1.x  |
|-------------------------|----------------|----------------|
| C-Standard              | C99            | C11            |
| CMake                   | 3.5.1          | 3.14.0         |
| GCC                     | 5.5.0          | 8.3            |
| Clang                   | 6.0            | 9.0            |
| MSVC                    | 2013           | 2019           |
| Configure (bash/gmake)) | Full           | Reduced*       |
| NMake                   | Full           | Community**     |

<sub>These are the minimum versions we plan to support throughout the version series</sub>

- **Older versions** are not actively supported or tested.
  <br>It is possible to build zlib-ng outside of these minimums, however support for doing so is limited, and  is not guaranteed to work later in the version series.
  <br>Community patches are accepted.

- **Other compilers** are not actively supported or tested.
  <br>Community patches are accepted.

- \* **Configure** is still supported in 2.1.x, but at a reduced feature level compared to CMake.
  <br>Configure only has basic tests.
    
- \** **NMake** buildsystems are no longer actively supported and tested.
  <br>Community patches are accepted.

### Supported platforms
|                 | Zlib-ng 2.0.x  | Zlib-ng 2.1.x  |
|-----------------|----------------|----------------|
| Android         | 18             | 19             |
| MacOS           | 10.9           | 10.13          |
| RedHat EL       | 7.0            | 8.4            |
| Ubuntu          | 12.04          | 16.04          |
| Windows         | 7              | 7              |

<sub>These are not all actively tested, and are meant like a guideline</sub>

## Technical Specification Documents

* [RFC1950](https://tools.ietf.org/html/rfc1950) - ZLIB compressed data format
* [RFC1951](https://tools.ietf.org/html/rfc1951) - DEFLATE compressed data format
* [RFC1952](https://tools.ietf.org/html/rfc1952) - GZIP file format

These resources can also be found in the _doc_ folder in the git repository.

### Additional Resources

* [Understanding zlib](https://www.euccas.me/zlib/)
* [Zip Files: History, Explanation and Implementation](https://www.hanshq.net/zip.html)
* [Shrink, Reduce, and Implode: The Legacy Zip Compression Methods](https://www.hanshq.net/zip2.html)
* [Zlib technical details](https://www.zlib.net/zlib_tech.html)
* [Zlib Wikipedia](https://en.wikipedia.org/wiki/Zlib)
* [High Performance ZLIB Compression on Intel® Architecture Processors](https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/zlib-compression-whitepaper-copy.pdf)