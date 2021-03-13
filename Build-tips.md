### Dual-Linking Zlib-ng and Zlib

In order to link both zlib and zlib-ng in the same executable:

* Define ZLIB_CONST in zlib
* Compile without ZLIB_COMPAT in zlib-ng


### Building with Configure on Apple Silicon

Export following environment variables before building on Apple silicon based Macs

    export ARCH_FLAGS="-arch arm64"
    export SDK_NAME=macosx
    export SDK_PATH=$(xcrun --show-sdk-path --sdk $SDK_NAME)
    export CFLAGS="$ARCH_FLAGS -isysroot $SDK_PATH -I$SDK_PATH/usr/include"
    export CXXFLAGS=$CFLAGS
    export LDFLAGS="$ARCH_FLAGS"
    export CC="$(xcrun -sdk $SDK_PATH --find clang) $CFLAGS"
    export CXX="$(xcrun -sdk $SDK_PATH --find clang++) $CXXFLAGS"
    export LD="$(xcrun -sdk $SDK_PATH --find ld) $LDFLAGS"

    $ ./configure
    $ make
    $ make test
    $ make install
