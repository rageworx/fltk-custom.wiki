You may configure easily in MacOSX shell or zsh ( recommend to install Oh My ZSH ) by typing this:
```
./configMac.sh
```
this shell script helps configured to safe for MacOSX dependancies for HPC-GCC if you installed other gcc instead of clang symbolic links.
If you want to make fltk library has less dependency for libPNG, ligJPEG and zlib, I recommend to modify configMac.sh.
```
EFLAGS="--enable-localjpeg --enable-localzlib --enable-localpng"
AFLAGS="--with-abiversion=10304"

./configure CC=llvm-gcc CXX=llvm-g++ ${EFLAGS} ${AFLAGS}
```
