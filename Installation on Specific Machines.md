#### Building on `stellar` machine

Installed [Rose](https://github.com/rose-compiler/rose/wiki/Step-by-step-installation-on-Ubuntu), 
Boost from the system, used system's `gcc 7.4.0`.

Installing `pocc-1.1`:

1. Had to move the `gcd` and `lcm` function definitions from `optimizers/pluto/src/math_support.c` to `optimizers/pluto/src/include/pluto/math_support.h` (put `gcd` before `lcm`) because of the inline.

Rose:
```
src-v0.9.11.0/configure --prefix= --enable-languages=c,c++ --with-boost=/usr --with-boost-libdir=/usr/lib/x86_64-linux-gnu --enable-edg_version=5.0

```

Installed Boost using `apt install libboost-all-dev` so had to comment on `CMakeLists.txt` the line saying to not search on the system `set(Boost_NO_SYSTEM_PATHS ON)`.

Build Uiuc-compiler-opts:
```
cmake -DCMAKE_INSTALL_PREFIX=../install -DROSE_PATH=/home/tteixei2/rose/install -DPOCC_ROOT=/home/tteixei2/pocc-1.1 ../src
```
-----
#### Building on `sadr` machine

##### New (Ubuntu 18.04)

Installed [Rose](https://github.com/rose-compiler/rose/wiki/Step-by-step-installation-on-Ubuntu),
Boost 1.58.0 using spack, used system's `gcc 7.4.0`.

Installing `pocc-1.1`:

1. Had to move the `gcd` and `lcm` function definitions from `optimizers/pluto/src/math_support.c` to `optimizers/pluto/src/include/pluto/math_support.h` (put `gcd` before `lcm`) because of the inline.

```
cmake -DCMAKE_INSTALL_PREFIX=../install -DROSE_PATH=/home/tteixei2/rose/install -DBOOST_ROOT=/home/tteixei2/spack/opt/spack/linux-ubuntu18.04-x86_64/gcc-7.4.0/boost-1.58.0-ysmko4onhzgsw6k6jj7zg6obotn7tt5u ../src
```

##### Old (Ubuntu 16.04)
```
CC=gcc-4.8 CXX=g++-4.8 cmake -DCMAKE_INSTALL_PREFIX=<install-path> -DROSE_PATH=/shared/rose_08202018/install -DBOOST_ROOT=/shared/boost_1_53_0_build/ -DPOCC_ROOT=/shared/pocc/pocc-1.1/ ../srcgit
```