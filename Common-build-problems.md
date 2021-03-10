This is a running list of common build problems that have been encountered with zlib-ng and how to resolve them.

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