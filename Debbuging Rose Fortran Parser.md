# Debbuging Rose Fortran Parser #

I'm editing the `src-git-fork-thiago/src/frontend/OpenFortranParser_SAGE_Connection/fortran_support.C`. 

The command to compile and generate executables fast in this case is `make -j 8 && make install-exec` on obj directory.

The tests are being made using the `testFrontEnd`, but they could be also by the `roseCompiler`.
Ex: ``

-----
## Install a new version of Rose ##

*CAB@LLNL + auto tools + gcc@5.3.0 (from spack)*

 1. cd src-git-03172017
 2. ./build
 3. cd obj-git-…
 4. spack use gcc@5.3.0
 5. spack use autoconf@2.69%gcc@4.4.7
 6. spack use automake@1.15
 7. spack use boost@1.58.0%gcc@5.3.0
 8. spack use jdk
9. export LD_LIBRARY_PATH=$(spack location -i jdk)/jre/lib/amd64/server:$LD_LIBRARY_PATH
10. ../src-git-03172017/configure --prefix=/g/g92/thiago/scratch/tools/rose-install-03172017%gcc@5.3.0_autotools --with-boost=$(spack location -i boost@1.58.0%gcc@5.3.0) --disable-boost-version-check --enable-languages=“c cxx fortran”
11. make -j 4
12. make install

-----