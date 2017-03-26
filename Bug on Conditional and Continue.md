# Bug on Conditional and Continue #


I have opened an issue on Rose repository on GitHub.
I'm editing the `src-git-fork-thiago/src/frontend/OpenFortranParser_SAGE_Connection/FortranParserActionROSE.C`. 
The command to compile and generate executables fast in this case is `make -j 8 && make install-exec` on obj directory.  
The tests are being made using the testFrontEnd, but they could be also by the roseCompiler.  
Example: `testFrontEnd   -rose:verbose 3  ModTestCont.f90 -c`  

The test can [be found here](https://github.com/thiagotei/rose/tree/master/tests/uiuc).

-----
## Status ##

 * 03/26/2017 12:22pm: The order of calls here is (1) `c_action_if_stmt_begin`, (2) `c_action_continue`, (3) `c_action_if_stmt`. In (1) creates the `SgIfStmt` without the conditional statement, that will only be added in (3). However, (2) calls the `resetEndingSourcePosition` that needs that statement. 

-----
## Input ##
ModTestCont.f90
```
#!fortran
Module ModTestCont

 CONTAINS
     Subroutine SRT2(FcLen)
        integer, intent(in) :: FcLen

        integer i

        do i = 1, FcLen
              p = p + 1
              if(p > 12) continue
        end do

     End Subroutine SRT2
End Module ModTestCont
```
-----
## Output ##
```
testFrontEnd: Cxx_Grammar.C:17152: int Sg_File_Info::get_line() const: Assertion `this != __null' failed.
make: *** [exec_debug] Aborted (core dumped)
```
-----