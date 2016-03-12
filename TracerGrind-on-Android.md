Compilation:
------------
See also [valgrind-3.11.0/README.android](http://valgrind.org/docs/manual/dist.readme-android.html)

To cross-compile TracerGrind for Android:  
Install first the usual [TracerGrind dependencies](https://github.com/SideChannelMarvels/Tracer/tree/master/TracerGrind) on the host.

Then:

```bash
wget 'http://valgrind.org/downloads/valgrind-3.11.0.tar.bz2'
tar xf valgrind-3.11.0.tar.bz2
cp -r tracergrind valgrind-3.11.0/
patch -p0 < valgrind-3.11.0.diff
cd valgrind-3.11.0/
./autogen.sh
export NDKROOT=/path/to/your/android-ndk-r??
```
For ARM/AArch32:
```bash
export AR=$NDKROOT/toolchains/arm-linux-androideabi-4.8/prebuilt/linux-x86_64/bin/arm-linux-androideabi-ar
export LD=$NDKROOT/toolchains/arm-linux-androideabi-4.8/prebuilt/linux-x86_64/bin/arm-linux-androideabi-ld
export CC=$NDKROOT/toolchains/arm-linux-androideabi-4.8/prebuilt/linux-x86_64/bin/arm-linux-androideabi-gcc

CPPFLAGS="--sysroot=$NDKROOT/platforms/android-3/arch-arm" \
   CFLAGS="--sysroot=$NDKROOT/platforms/android-3/arch-arm" \
   ./configure --prefix=/data/local/Inst \
   --host=armv7-unknown-linux --target=armv7-unknown-linux \
   --with-tmpdir=/sdcard
```
For ARM64/AArch64:
```bash
export AR=$NDKROOT/toolchains/aarch64-linux-android-4.9/prebuilt/linux-x86_64/bin/aarch64-linux-android-ar
export LD=$NDKROOT/toolchains/aarch64-linux-android-4.9/prebuilt/linux-x86_64/bin/aarch64-linux-android-ld
export CC=$NDKROOT/toolchains/aarch64-linux-android-4.9/prebuilt/linux-x86_64/bin/aarch64-linux-android-gcc

CPPFLAGS="--sysroot=$NDKROOT/platforms/android-21/arch-arm64" \
   CFLAGS="--sysroot=$NDKROOT/platforms/android-21/arch-arm64" \
   ./configure --prefix=/data/local/Inst \
   --host=aarch64-unknown-linux --target=aarch64-unknown-linux \
   --with-tmpdir=/sdcard
```
Then compiling:
```bash
make -j8
mkdir ../build
make install DESTDIR=$(pwd)/../build
```

This creates a ../build/data/local/Inst

Installation:
-------------
If you use [Adb Insecure](https://play.google.com/store/apps/details?id=eu.chainfire.adbd),
installation in /data/local/Inst/ is as easy as

```bash
adb push ../build /
```
Usage on the target:
--------------------

```bash
/data/local/Inst/bin/valgrind --kernel-variant=android-gpu-adreno3xx \
                              --trace-children=yes \
                              --tool=tracergrind \
                              --filter=0x100000-0x200000 \
                              --vex-iropt-register-updates=allregs-at-mem-access \
                              --output=/sdcard/foo.trace mybin
```

Then as usual, on the host:

```bash
adb pull /sdcard/foo.trace .
sqlitetrace foo.trace foo.sqlite
tracegraph&
```

Tested configurations:
----------------------
* ARM, NDK r10e, Android 4.4
* AArch64, NDK r10e, Android 5.1.1

TODO:
-----
Tracing Android applications