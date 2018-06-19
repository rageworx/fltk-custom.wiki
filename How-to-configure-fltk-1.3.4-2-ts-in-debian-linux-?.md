# Requirements

* Recommended ibrary dependancy requirements
    1. libxft-dev
    1. libfontconfig1-dev
    1. libxinerama-dev
    1. mesa-common-dev ( OpenGL )
    1. libglew-dev ( OpenGL )

* Easily run this command on your shell.
```
sudo apt-get install libxft-dev libfontconfig1-dev libxinerama-dev
```

* Optionally OpenGL may need, you can install this packages.
```
sudo apt-get install libglu1-mesa freeglut3-dev mesa-common-dev
```

* Rasberry Pi 3 users may need install these before configure and make.
    1. g++ : ```sudo apt-get install g++```
    1. automake : ```sudo apt-get install automake```

# Configure and build on your shell.

* then run ```./configure --with-abiversion=10304```
* then ```make```
* then ```sudo make install```