* Recommended ibrary dependancy requirements
    1. libxft-dev
    1. libfontconfig1-dev
    1. libxinerama-dev

* Rasberry Pi 3 user need install these
    1. g++ : ```sudo apt-get install g++```
    1. automake : ```sudo apt-get install automake```

* Easily run this command on your shell.
```
sudo apt-get install libxft-dev libfontconfig1-dev libxinerama-dev
```

* then run ```./configure --with-abiversion=10304```
* then ```make```
* then ```make install```