# Debbuging Rose Fortran Parser #

I have opened an [issue on Rose repository on GitHub](https://github.com/rose-compiler/rose/issues/16).  
I'm editing the `src-git-fork-thiago/src/frontend/OpenFortranParser_SAGE_Connection/fortran_support.C`.   
The command to compile and generate executables fast in this case is `make -j 8 && make install-exec` on obj directory.  
The tests are being made using the `testFrontEnd`, but they could be also by the `roseCompiler`.  
Ex: `/usr/workspace/wsa/bluenet/thiago/tools/build/rose/obj-git-fork%gcc\@5.3.0/tests/nonsmoke/functional/testFrontEnd -rose:verbose 3 ../ModMPI.f90 -I/opt/mvapich2-gnu-ofa-1.7/include -I../ -c > outputFrontEnd.txt`

-----
Status:

 * 03/22/2017 11:10am: the SymbolTable in Rose parser for the Subroutine `Ghost_Cell_Exchange_Box` on ModMPI.f90 is not finding the `grid` variable anymore. Apparently, the problem is in this `trace_back_through_parent_scopes_lookup_variable_symbol_but_do_not_build_variable` on `fortran_support.C`. It receives the correct pointer to the `SgVariable` of `grid`, but returns NULL. 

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