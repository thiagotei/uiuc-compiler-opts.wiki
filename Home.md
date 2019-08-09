# Welcome

[Instructions to Install Rose](Rose Installation).

[Experiences and Reports with Rose](Experiences and Reports).

[Information about the special branches](Branches).

Welcome to your wiki! This is the default page we've installed for your convenience. Go ahead and edit it.

Go ahead and try:

```
$ git clone git@bitbucket.org:thiagotei/uiuc-compiler-opts.git/wiki
```
-----
## How to build, compile and install

### Build
The variables ```ROSE_PATH``` and ```BOOST_ROOT``` must be set. Assuming that the libs are on the ```<path>/lib``` and
includes are ```<path>/include```. 

DO NOT add libraries (Boost and Rose) to `LD_LIBRARY_PATH`, this way cmake will generate the appropriate absolute paths to these libraries. 
The option of using `-DBoost_NO_SYSTEM_PATHS=ON` for Boost library does not work.

```
cmake -DCMAKE_INSTALL_PREFIX=<default /usr/local> -DROSE_PATH=<rose-path> -DBOOST_ROOT=<boost-path> <path to uiuc-compiler-opts src dir>
```

If Rose installation includes the Fortran frontend, it is necessary to add the java `libjvm.so` to the path.
It is recommended to add the variable `-DJRE_ROOT=<path to libjvm>` to the `cmake` command line.  
For instance:
```
cmake <the others already mentioned> -DJRE_ROOT=/usr/lib/jvm/java-8-oracle/jre/lib/amd64/server 
```
Or put it in `LD_LIBRARY_PATH` for every terminal that you use:
```
export LD_LIBRARY_PATH=/usr/lib/jvm/java-8-oracle/jre/lib/amd64/server:$LD_LIBRARY_PATH
```

Example:
```
mkdir -p $HOME/uiuc-compiler-opts/{build, install}
git clone git@bitbucket.org:thiagotei/uiuc-compiler-opts.git $HOME/uiuc-compiler-opts/src-git
cd $HOME/uiuc-compiler-opts/build
cmake -DROSE_PATH=/usr/workspace/wsa/bluenet/thiago/spack/opt/spack/chaos_5_x86_64_ib/gcc-4.4.7/rose-0.9.7-liohtdx2kzvtroo5myaav7n6uxt64u34 -DBOOST_ROOT=/usr/workspace/wsa/bluenet/thiago/spack/opt/spack/chaos_5_x86_64_ib/gcc-4.4.7/boost-1.54.0-6qgaiz54p56azkpjpzeqmvedlfm4cirn -DCMAKE_INSTALL_PREFIX=$HOME/uiuc-compiler-opts/install ../src-git
```

Example 2 -
Using a compiler build with spack.
```
spack use gcc@5.3.0
CC=gcc CXX=g++ cmake -DROSE_PATH=/usr/workspace/wsa/bluenet/thiago/tools/rose-install-03172017%gcc@5.3.0_autotools -DBOOST_ROOT=$(spack location -i boost@1.58.0%gcc@5.3.0) ..
```

In order to debug the boost library ```-DBoost_DEBUG=ON``` can be used.

### Build the Lore optimizations

The Lore optimizations require many other packages installed.
These packages are all installed through the PoCC project vs `1.1`, which needs to be compiled with gcc version 4.*.

1. Download PoCC 1.1 from [sourceforge](https://sourceforge.net/projects/pocc/files/old_versions/)
2. Install `gcc-4.*` (`apt-get install gcc-4.9 g++-4.9 uuid-dev`)
3. Untar `pocc-1.1-full.tar.gz`
4. `export CC=gcc-4.9 `
5. `export CXX=g++-4.9`
6. `cd pocc-1.1;./install.sh`
7. The `candl` project inside `pocc-1.1/analyzers/candl` must be patched:
    1. Download the patch file [pocc-1.1-candl-0.6.2.patch](https://bitbucket.org/thiagotei/uiuc-compiler-opts/src/master/pocc-1.1-candl-0.6.2.patch).
    2. `cd pocc-1.1/analyzers/candl`
    3. `patch  -p1 -i <path to the patch file> (ex: ../../../src-git/pocc-1.1-candl-0.6.2.patch)`
    4. `make install (inside pocc-1.1/analyzers/candl)` 
8. Build again uiuc-compiler-opts by adding the variable `-DPOCC_ROOT=<path to pocc-1.1>` to `cmake` command line along with the others presented before.
   Example: `-DPOCC_ROOT=/home/thiago/Documents/pocc/pocc-1.1`
9. Follow the compilation and installation steps.

#### Building on`sadr` machine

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
### Compile and Install

After build:

```make``` or ```make VERBOSE=1``` to see detailed compilation.

Then install:

```make install```


### Problem with dynamic lib transitive dependencies on newer systems

One way to avoid setting up ```LD_LIBRARY_PATH``` for libraries used by Rose was to
put their path on RPATH, but that does not work anymore on newer systems.

Solution: Put the paths on ```LD_LIBRARY_PATH``` or make the linker use the previous behavior by adding ```SET(CMAKE_EXE_LINKER_FLAGS "-Wl,--disable-new-dtags")``` to the CMakeLists.txt

Problem described [here](https://stackoverflow.com/questions/47117443/dynamic-linking-with-rpath-not-working-under-ubuntu-17-10), [here](https://bugs.launchpad.net/ubuntu/+source/glibc/+bug/1737608), and [here](https://stackoverflow.com/questions/52018092/how-to-set-rpath-and-runpath-with-gcc-ld). 


-----
## How to use the transformations

### Loop Unrolling
Loop indices in the nest starts from 1.
Options: `./loopUnroll -rose:unroll:enable_debug`

#### Fortran 
Just add the one of the annotations below just above the loop nest: 
```
!$ uiuc_unroll <loop> <factor>  
c$ uiuc_unroll <loop> <factor> 
*$ uiuc_unroll <loop> <factor>
```
#### C
Just add the annotation `#pragma uiuc_unroll <loop> <factor>` before the loop nest to be unrolled. 
Example unrolling the 2nd loop (index variable d) 3 times:

```
int main()
{
  int m = 10, p = 10, q = 10, c, d, k, sum = 0;
  int first[10][10], second[10][10], multiply[10][10];

#pragma uiuc_unroll 2 3
    for (c = 0; c < m; c++) {
      for (d = 0; d < q; d++) {
        for (k = 0; k < p; k++) {
          sum = sum + first[c][k]*second[k][d];
        }
        printf("%d\t", sum);
        multiply[c][d] = sum;
        sum = 0;
      }
    }
   return 0;
}
```
-----
### Loop UnrollAndJam
Loop indices in the nest starts from 1.
Options: `./loopUnrollAndJam -rose:unrollandjam:enable_debug -rose:unrollandjam:no_fringe`

#### Fortran 
Just add the one of the annotations below just above the loop nest: 
```
!$ uiuc_unrollandjam <loop> <factor>  
c$ uiuc_unrollandjam <loop> <factor> 
*$ uiuc_unrollandjam <loop> <factor>
```
#### C
Just add the annotation `#pragma uiuc_unrollandjam <loop> <factor>` before the loop nest to be unrolled and jammed.
It is used for outer loops. Because of inconsistency in Rose the loops must have brackets. 
Example unrolling the 2nd loop (index variable d) 3 times:

```
int main()
{
  int m = 10, p = 10, q = 10, c, d, k, sum = 0;
  int first[10][10], second[10][10], multiply[10][10];

#pragma uiuc_unrollandjam 2 3
    for (c = 0; c < m; c++) {
      for (d = 0; d < q; d++) {
        for (k = 0; k < p; k++) {
          multiply[c][d] += first[c][k]*second[k][d];
        }
      }
    }
   return 0;
}
```
-----
### Loop StripMine
Loop indices in the nest starts from 1. 
Options: `./loopStripMine -rose:stripmine:enable_debug`

#### Fortran
Just add the one of the annotations below just above the loop nest: 
```
!$ uiuc_stripmine <loop> <factor>
c$ uiuc_stripmine <loop> <factor>
*$ uiuc_stripmine <loop> <factor>
```

#### C
Just add the annotation `#pragma uiuc_stripmine <loop> <factor>` before the loop nest to be strip-mined. 
Example:
```
int main()
{
  int m = 10, p = 10, q = 10, c, d, k, sum = 0;
  int first[10][10], second[10][10], multiply[10][10];

#pragma uiuc_stripmine 3 10 
    for (c = 0; c < m; c++) {
      for (d = 0; d < q; d++) {
        for (k = 0; k < p; k++) {
          sum = sum + first[c][k]*second[k][d];
        }
        printf("%d\t", sum);
        multiply[c][d] = sum;
        sum = 0;
      }
    }
    return 0;
}
```
-----
### Loop Tiling
Loop indices in the nest starts from 1. 
Options: `./loopTiling -rose:tiling:enable_debug`

#### Fortran
Just add the one of the annotations below just above the loop nest: 
```
!$ uiuc_tiling <loop> <factor>
c$ uiuc_tiling <loop> <factor>
*$ uiuc_tiling <loop> <factor>
```

#### C
Just add the annotation `#pragma uiuc_tiling <loop> <factor>` before the loop nest to be tiled. 
Example:
```
int main()
{
  int m = 10, p = 10, q = 10, c, d, k, sum = 0;
  int first[10][10], second[10][10], multiply[10][10];

#pragma uiuc_tiling 3 10 
    for (c = 0; c < m; c++) {
      for (d = 0; d < q; d++) {
        for (k = 0; k < p; k++) {
          sum = sum + first[c][k]*second[k][d];
        }
        printf("%d\t", sum);
        multiply[c][d] = sum;
        sum = 0;
      }
    }
    return 0;
}
```
-----
### Loop interchange
Loop indices in the nest starts from 0. Options: ./loopInterchange -rose:interchange:enable_debug

**The current version works correctly only on tightly nested loops!**


#### Fortran
Just add the one of the annotations below just above the loop nest: 
```
!$ uiuc_interchange < order >
c$ uiuc_interchange < order >
*$ uiuc_interchange < order >
```

#### C
Just add the annotation `#pragma uiuc_interchange <order>` before the loop nest to interchange. The loop nest indices start from 0. The order must reflect the full depth of the loop nest below of the annotation.
Example:
```
int main()
{
  int m = 10, p = 10, q = 10, c, d, k, sum = 0;
  int first[10][10], second[10][10], multiply[10][10];

#pragma uiuc_interchange 1,2,0
    for (c = 0; c < m; c++) {
      for (d = 0; d < q; d++) {
        for (k = 0; k < p; k++) {
          sum = sum + first[c][k]*second[k][d];
        }
        printf("%d\t", sum);
        multiply[c][d] = sum;
        sum = 0;
      }
    }
    return 0;
}
```
-----
### Loop Invariant Code Motion
I have implemented a LICM for C/C++ that is being tested on Kripke.

#### C
Just add the annotation `#pragma uiuc_licm` before the loop nest to.
It hoists the statement inside the loop nest as high as possible. It
does not break statements.
Example:
```
int main()
{
  int m = 10, p = 10, q = 10, c, d, k, sum = 0;
  int first[10][10], second[10][10], multiply[10][10];

#pragma uiuc_licm
    for (c = 0; c < m; c++) {
      for (d = 0; d < q; d++) {
        for (k = 0; k < p; k++) {
          sum = sum + first[c][k]*second[k][d];
        }
        printf("%d\t", sum);
        multiply[c][d] = sum;
        sum = 0;
      }
    }
    return 0;
}
```

-----
### Generate AST dot and pdf figures

```
/usr/workspace/wsa/bluenet/thiago/tools/build/rose/obj-git-fork%gcc@4.4.7/exampleTranslators/DOTGenerator/dotGeneratorWholeASTGraph mm.c
```
```
dot -Tpdf mm_nobracks.c_AST.dot  -o mm_nobracks_AST.pdf
```