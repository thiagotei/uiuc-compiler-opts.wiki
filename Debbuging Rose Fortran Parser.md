# Debbuging Rose Fortran Parser #

I have opened an [issue on Rose repository on GitHub](https://github.com/rose-compiler/rose/issues/16).  
I'm editing the `src-git-fork-thiago/src/frontend/OpenFortranParser_SAGE_Connection/fortran_support.C`.   
The command to compile and generate executables fast in this case is `make -j 8 && make install-exec` on obj directory.  
The tests are being made using the `testFrontEnd`, but they could be also by the `roseCompiler`.  
Ex: `/usr/workspace/wsa/bluenet/thiago/tools/build/rose/obj-git-fork%gcc\@5.3.0/tests/nonsmoke/functional/testFrontEnd -rose:verbose 3 ../ModMPI.f90 -I/opt/mvapich2-gnu-ofa-1.7/include -I../ -c > outputFrontEnd.txt`

-----
Status:

 * 03/22/2017 11:10am: the SymbolTable in Rose parser for the Subroutine `Ghost_Cell_Exchange_Box` on ModMPI.f90 is not finding the `grid` variable anymore. Apparently, the problem is in this `trace_back_through_parent_scopes_lookup_variable_symbol_but_do_not_build_variable` on `fortran_support.C`. It receives the correct pointer to the `SgVariable` of `grid`, but returns NULL. 
 * 03/22/2017 12:12am: After adding more debug info I found where the SymbolTable got changed and `grid` variable disappeared of the local scope. The log says `grid` is not a array so it needs to be converted to function and its entry on the SymbolTable disappears: 
```
Symbol table has parent = 0x214bb50 = SgBasicBlock
Symbol    0: name = SRTest1 SgSymbol = 0x1a95000 = SgVariableSymbol type = 0x1f34880 = SgTypeVoid = SgTypeVoid get_symbol_basis() = 0x19900a0 = SgInitializedName = initialized_name_SRTest1
   Symbol's associated mangled name = _module___scope__SRTest1___Fb_v_Gb___Fe___L0R__scope____SgSS2____scope__SRTest1
Symbol    1: name = input SgSymbol = 0x1a94fd0 = SgVariableSymbol type = 0x1954b60 = SgPointerType = SgPointerType get_symbol_basis() = 0x198feb0 = SgInitializedName = initialized_name_input
   Symbol's associated mangled name = _module___scope__SRTest1___Fb_v_Gb___Fe___L0R__scope____SgSS2____scope__input
Symbol    2: name = grid SgSymbol = 0x1a94fa0 = SgVariableSymbol type = 0x1954ae8 = SgPointerType = SgPointerType get_symbol_basis() = 0x198fcc0 = SgInitializedName = initialized_name_grid
   Symbol's associated mangled name = _module___scope__SRTest1___Fb_v_Gb___Fe___L0R__scope____SgSS2____scope__grid
Leaving trace_back_through_parent_scopes_lookup_variable_symbol_but_do_not_build_variable(): variableSymbol = 0x1a94fa0 functionSymbol = (nil)
We might have to convert this from a scalar to a function = grid
variableType = SgPointerType
This is NOT an array type so it must be converted to a function call with argument (if arguments are required)
In R612 c_action_data_ref(): (variable built here) numPartRef = 2
qualifiedNameList name = region%grid
structureScope = 0x214bb50 = SgBasicBlock name = region
Output the symbol table at the structureScope (debugging i = 0):
Printing out the data within the symbol table (p_table = 0xcb9aa0,label = Output the symbol table at the current scope size = 2):
Internal static data: p_no_name: false p_name = grid
Symbol table has parent = 0x214bb50 = SgBasicBlock
Symbol    0: name = SRTest1 SgSymbol = 0x1a95000 = SgVariableSymbol type = 0x1f34880 = SgTypeVoid = SgTypeVoid get_symbol_basis() = 0x19900a0 = SgInitializedName = initialized_name_SRTest1
   Symbol's associated mangled name = _module___scope__SRTest1___Fb_v_Gb___Fe___L0R__scope____SgSS2____scope__SRTest1
Symbol    1: name = input SgSymbol = 0x1a94fd0 = SgVariableSymbol type = 0x1954b60 = SgPointerType = SgPointerType get_symbol_basis() = 0x198feb0 = SgInitializedName = initialized_name_input
   Symbol's associated mangled name = _module___scope__SRTest1___Fb_v_Gb___Fe___L0R__scope____SgSS2____scope__input

```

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