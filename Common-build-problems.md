This is a running list of common build problems that have been encountered with zlib-ng and how to resolve them.

### Unknown Type Name `Z_EXTERN` 

The following problem may occur when trying to integrate with zlib-ng and is due to `zconf.h` not being found. 

```
zlib.h:218:1: error: unknown type name 'Z_EXTERN'
Z_EXTERN const char * Z_EXPORT zlibVersion(void);
^
zlib.h:218:31: error: expected ';' after top level
      declarator
Z_EXTERN const char * Z_EXPORT zlibVersion(void);
                              ^
```

Both *zlib* and *zlib-ng* produce a configuration file called `zconf.h` in the binary directory when building and third-party applications must add this binary directory as an include directory so that the configuration file can be found when compiling. 

If integrating zlib-ng with CMake using [add_subdirectory](https://cmake.org/cmake/help/v3.20/command/add_subdirectory.html), the second parameter `binary_dir` can be explicitly stated and then added as an include directory:

```
# ... define ZLIB_SOURCE_DIR and ZLIB_BINARY_DIR ...
add_subdirectory(${ZLIB_SOURCE_DIR} ${ZLIB_BINARY_DIR})
include_directory($(ZLIB_BINARY_DIR})
```

### Relocation Error in `compress2`

The following problem may occur when building shared libraries using CMake due to zlib-ng's use of the `-fno-semantic-interposition` compiler flag. 
```
/usr/bin/ld: compress.c.o: relocation R_X86_64_PC32 against symbol `compress2' can not be used when making a shared object; recompile with -fPIC
/usr/bin/ld: final link failed: Bad value
```

It is recommended to use a different linker such as `lld` or `gold`. 

```
export LDSHARED=lld
```

`-fno-semantic-interposition` is useful to prevent some of the potential symbol collision problems. If zlib-ng in compat mode is loaded into a process, either statically or shared, it could collide with stock-zlib that is loaded by another library, for example openssl. Using `-fno-semantic-interposition` lets the compiler optimize zlib-ng code better, because it can assume that when we call a function that we also export, we will always run a zlib-ng function and not some random other one with the same definition.

For another description of the problem see https://note.f5.pm/go-53614.html.