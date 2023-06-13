You may configure easily in MacOS shell or zsh (recommend to install Oh My ZSH) by typing this:
```
./configMac.sh {option}
```
option is "macOS11compatible" to set -mmacosx-version-min=11.0 for Apple clang.

This shell script helps configured to safe for macOS dependencies for HPC-GCC if you installed other gcc instead of clang symbolic links.
If you want to make fltk library has less dependency for libPNG, ligJPEG and zlib, I recommend to modify configMac.sh.
```
EFLAGS="--enable-localjpeg --enable-localzlib --enable-localpng"
AFLAGS="--with-abiversion=10305"

./configure CC=llvm-gcc CXX=llvm-g++ ${EFLAGS} ${AFLAGS}
```
