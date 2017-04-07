# Rose Installation #

The C/C++ parser's binary (EDG) are not up to date on Rose's website for Mac OS. Thus, these installation steps were taken on Linux systems. Tried to make an script in [spack](https://spack.io) to automate all these steps, but I stumbled upon some problems with auto build scripts (i.e. Fortran compiler wrappers gave weird errors when generating code). I've got pretty close though. Awaiting for the Rose team to provide one since they are in the same lab as the spack came from.

-----

## Cab@LLNL ##

It is recommended [installing spack](https://spack.io). It's quite simple and helps building the packages necessary. Some of the `spack use` statements may be required to be called every time Rose is used. Adding them to the `.profile` or `.bashrc` is somewhat recommended.

  - using boost_version=1.58.0
  - using gcc_version=5.3.0
  - `spack install curl`
  - `spack use curl`
  - If you want to use compilers already installed or if installation of gcc-${gcc_version} is not working on spack, ignore these two steps:
     - `spack install gcc@${gcc_version}` (ROSE does not recommends gcc version above 4.8.*, I used with 5.3.0 version anyway.)
     - `spack compiler add $(spack location -i gcc@${gcc_version})`
 - `use gcc-${gcc_version}; spack compiler add gcc`
 - `spack install autoconf@2.69`
 - `spack install automake@1.15`
 - `spack use autoconf@2.69 automake@1.15`
 - `spack install boost@${boost_version}%gcc@${gcc_version}`
 - `spack use boost@${boost_version}%gcc@${gcc_version}`
 - `spack install jdk`
 - `spack use jdk`
 - Obtaining and building Rose:
    - Instructions [about obtaining Rose here.](http://rosecompiler.org/ROSE_HTML_Reference/installation.html)
    - `mkdir rose`
    - `mkdir rose/obj-gcc@${gcc_version}`
    - `mkdir rose/rose-install`
    - `cd rose`
    - ```git clone https://github.com/rose-compiler/rose src-git```
    - `cd src-git`
    - `./build`
    - `export LD_LIBRARY_PATH=```$(spack location -i jdk)```/jre/lib/amd64/server:$LD_LIBRARY_PATH`
    - `cd rose/obj-gcc@${gcc_version}`
    - ```../src-git/configure --prefix=/full/path/to/rose-install%gcc\@${gcc_version}/ --with-boost=$(spack location -i boost@${boost_version}%gcc@${gcc_version}) --disable-boost-version-check```
    - `make`
    - `make install`

Moreover, this can be paste on the a shell script and help.
This avoid the boost and jvm to be on the PATH and LIBRARY_PATH.
```
#!/bin/bash

boost_v=boost@1.53.0%gcc@4.4.7

JAVA_HOME="$(spack location -i jdk)" \
LDFLAGS="-Wl,-rpath,$(spack location -i jdk)/jre/lib/amd64/server -Wl,-rpath,$(spack location -i ${boost_v})/lib" \
LIBS_WITH_RPATH="-Wl,-rpath,$(spack location -i jdk)/jre/lib/amd64/server -Wl,-rpath,$(spack location -i ${boost_v})/lib" \
    ../src-git-fork-thiago/configure --prefix=/g/g92/thiago/scratch/tools/rose-install-fork\%gcc@4.4.7 --with-boost=$(spack location -i ${boost_v}) --disable-boost-version-check --enable-languages="c c++ fortran binaries"

```
Make:
```
#!/bin/bash

jdk_version=jdk@8u92-linux-x64%gcc@4.4.7
make -j16 JAVA_JVM_LINK="-Wl,-rpath,$(spack location -i ${jdk_version})/jre/lib/amd64/server  -L$(spack location -i ${jdk_version})/jre/lib/amd64/server  -ljvm"
```


TODO:

  - try BOOST_LDFLAGS instead of LDFLAGS - this way I think it solves the problem of librose.so not have the rpath for boost;
  - try no LIBS_WITH_RPATH and see whether the LDFLAGS (BOOST_LDFLAGS) are enough;
-----
## Installing with spack ##


The current script that I am using is:
```python
from spack import *
import os

class Rose(Package):
    """A compiler infrastructure to build source-to-source program
       transformation and analysis tools.
       (Developed at Lawrence Livermore National Lab)"""

    homepage = "http://rosecompiler.org/"
    url      = "https://github.com/rose-compiler/rose"

    version('0.9.7', 'e14ce5250078df4b09f4f40559d46c75')
    version('0.9.8', commit='5e9a2e22eeeb5584ad9005bd0fdc4bcc1cf38cfe', git='https://github.com/rose-compiler/rose.git')
    version('master', branch='master', git='https://github.com/rose-compiler/rose.git')

  #  patch('add_spack_compiler_recognition.patch')

    depends_on("autoconf@2.69:", type='build')
    depends_on("automake@1.14:", type='build')
    depends_on("libtool@2.4:", type='build')
    depends_on("boost@1.53.0:1.58.0")
    depends_on("jdk@8u25-linux-x64:")

    def install(self, spec, prefix):
        # Bootstrap with autotools
        bash = which('bash')
        bash('build')

        # Configure, compile & install
        with working_dir('rose-build', create=True):
            boost = spec['boost']
            java = spec['jdk']

            configure = Executable('../configure')
            configure("--prefix=" + prefix,
                      "--with-boost=" + boost.prefix,
                      #"--with-gfortran=" +os.path.basename(spack_fc), # env['FC'],
                      "--with-gfortran=" + env['FC'],
                      "--disable-boost-version-check",
                      "JAVA_HOME="+java.prefix,
                      'JAVA_JVM_LINK=-Wl,-rpath,'+java.prefix+'/jre/lib/amd64/server -ljvm')

            make('JAVA_JVM_LINK="-Wl,-rpath,'+java.prefix+'/jre/lib/amd64/server -L'+java.prefix+'/jre/lib/amd64/server -ljvm" install')
```

The process:

  - `spack install rose@0.9.8%gcc@4.4.7^boost@1.54.0%gcc@4.4.7`
  - It crashes!
  - `spack env  rose@0.9.8%gcc@4.4.7^boost@1.54.0%gcc@4.4.7 bash`
  - `. /usr/workspace/wsa/bluenet/thiago/spack/share/spack/setup-env.sh`
  - `spack cd rose@0.9.8%gcc@4.4.7^boost@1.54.0%gcc@4.4.7`
  - `cd rose_build`
  - `jdk_version=jdk@8u92-linux-x64%gcc@4.4.7`
  - `make -j16 JAVA_JVM_LINK="-Wl,-rpath,$(spack location -i ${jdk_version})/jre/lib/amd64/server  -L$(spack location -i ${jdk_version})/jre/lib/amd64/server  -ljvm" `
  - It passes!

The problems:

  - Needs to use `spack purge -d` to clean the cache. The cache has tar.gz of the git clone without the .git dir. The 
.git is needed during the configuration.
  - The fortran path that I give is the wrapper. I think the right way is passing the real path. I don't know how to get the path.
  -  It's not finishing since it stops with the error:

```
make[3]: Entering directory '/tmp/thiago/spack-stage/spack-stage-PtMMO3/rose/rose-build/src'
  CXX      dummyCppFileForLibrose.lo
  CXX      rose_config-rose-config.o
  CXX      testRoseLib.o
  CXXLD    librose.la
  CXXLD    rose-config
  CXXLD    testSharedRoseLib
g++: install: No such file or directory
make[3]: *** [testSharedRoseLib] Error 1
make[3]: *** Waiting for unfinished jobs....
g++: install: No such file or directory
make[3]: *** [rose-config] Error 1
make[3]: Leaving directory '/tmp/thiago/spack-stage/spack-stage-PtMMO3/rose/rose-build/src'
make[2]: *** [all-recursive] Error 1
make[2]: Leaving directory '/tmp/thiago/spack-stage/spack-stage-PtMMO3/rose/rose-build/src'
make[1]: *** [all-recursive] Error 1
make[1]: Leaving directory '/tmp/thiago/spack-stage/spack-stage-PtMMO3/rose/rose-build'
make: *** [all] Error 2

```

-----
## BlueWaters ##

### New Way ###

I eventually implemented a spack file to install Rose automatically using.
I used the gcc@4.8.2 that was already installed (see below how to fix spack to use modules in BW):

 - ``` module load gcc/4.8.2; spack compiler find  (to add it to the config file)```
 - The code is:
```python
from spack import *

class Rose(Package):
    """A compiler infrastructure to build source-to-source program
       transformation and analysis tools.
       (Developed at Lawrence Livermore National Lab)"""

    homepage = "http://rosecompiler.org/"
    url      = "https://github.com/rose-compiler/rose"

    #version('master', branch='master', git='https://github.com/rose-compiler/edg4x-rose.git')
    version('0.9.7', tag='v0.9.7', git='https://github.com/rose-compiler/rose.git')

#    patch('add_spack_compiler_recognition.patch')

  #  depends_on("gcc@4.8.2")
    depends_on("autoconf@2.69%gcc@4.8.2")
    depends_on("automake@1.14%gcc@4.8.2")
    depends_on("libtool@2.4%gcc@4.8.2")
    depends_on("boost@1.54.0%gcc@4.8.2")
    #depends_on("jdk@8u25-linux-x64%gcc@4.8.2")
    depends_on("jdk%gcc@4.8.2")

    def install(self, spec, prefix):
        # Bootstrap with autotools
        bash = which('bash')
        bash('build')

        # Configure, compile & install
        with working_dir('rose-build', create=True):
            boost = spec['boost']

            configure = Executable('../configure')
            configure("--prefix=" + prefix,
                      "--with-boost=" + boost.prefix,
                      "--disable-boost-version-check")
            make("install-core")

```

### Original Way ###
* Using this link http://rosecompiler.org/ROSE_HTML_Reference/installation.html
* ```module swap PrgEnv-cray PrgEnv-gnu```
* After installing spack I had problems with the integration of spack and environment-modules.
   * The variable $MODULEPATH was set correctly by the shell support script, so I needed to add it by hand
   * ```export MODULEPATH=${SPACK_ROOT}/share/spack/modules/linux-x86_64:… +++the rest of paths```
* ```spack load curl```
* ```module load gcc/4.8.2; spack compiler find```  (to add it to the config file, the spack load cannot do it)
* ```spack install jdk%gcc@4.8.2```
* ```spack load jdk%gcc@4.8.2```
* ```spack install automake%gcc@4.8.2```
* ```spack load automake%gcc@4.8.2```
* ```spack install autoconf%gcc@4.8.2```
* ```spack load autoconf%gcc@4.8.2```
* ```spack install boost@1.53.0%gcc@4.8.2```
* ```spack load boost@1.53.0%gcc@4.8.2```
* ```git clone```
* ```cd src-git; ./build```
* ```cd ../obj-git; ./configure —with-prefix=/path/to/tools —with-boost=‘get the path from spack find -p boost@1.53.0%gcc@4.8.2'```
    * ```../src-git/configure --prefix=/scratch/sciteam/santosfa/tools --withboost=/mnt/c/scratch/sciteam/santosfa/spack/opt/spack/linux-x86_64/gcc-4.8.2/boost-1.53.0-skshz7chtlnbrwikrkgwjzvxfnbfvylj```
    * ```export LD_LIBRARY_PATH=/usr/workspace/wsa/bluenet/thiago/spack/opt/spack/chaos_5_x86_64_ib/gcc-4.4.7/boost-1.53.0-dwgvdaz4vknfjdzmzebx3r5y2rto2jbg/lib:/usr/workspace/wsa/bluenet/thiago/spack/opt/spack/chaos_5_x86_64_ib/gcc-4.4.7/jdk-8u77-linux-x64-eqljub5l3poe75o63bpjv7hxxofjr7qw/jre/lib/amd64/server```
    * ```export LD_LIBRARY_PATH=/mnt/a/u/sciteam/santosfa/scratch/tools/build/obj/src/.libs:/opt/java/jdk1.8.0_51/jre/lib/amd64/server```
* ```make -j4```
* ```make install```


### TroubleShooting ###
* Problem:
```
#!bash
curl: (60) SSL certificate problem: self signed certificate in certificate chain
More details here: https://curl.haxx.se/docs/sslcerts.html

```

Solution
```
#!python
    curl_options=['-k']
    def do_fetch(self, mirror_only=False):
        # Add our custom curl commandline options
        tty.msg(
            "[Gmp] Adding required commandline options to curl " +
            "before performing fetch: %s" %
            (self.curl_options))
        for option in self.curl_options:
            spack.curl.add_default_arg(option)
        # Now perform the actual fetch
        super(Gmp, self).do_fetch(mirror_only)
```

- Installed using spack
    - gcc@4.4.7 
    - Problem in spack file, I had to change the gcc file to not consider the mpc if the version is less than 4.5. However the gcc installation had a problem with binutils. I’m going to use the gcc@4.8.2 that is already installed on BW:

```
#!python
      if spec.satisfies("@4.5:"):
                options = ["--prefix=%s" % prefix, "--libdir=%s/lib64" % prefix,
                   "--disable-multilib",
                   "--enable-languages=" + ','.join(enabled_languages),
                   "--with-mpc=%s" % spec['mpc'].prefix, "--with-mpfr=%s" %
                   spec['mpfr'].prefix, "--with-gmp=%s" % spec['gmp'].prefix,
                   "--enable-lto", "--with-quad"]
        else:
                options = ["--prefix=%s" % prefix, "--libdir=%s/lib64" % prefix,
                   "--disable-multilib",
                   "--enable-languages=" + ','.join(enabled_languages),
                   "--with-mpfr=%s" %spec['mpfr'].prefix,
                   "--with-gmp=%s" % spec['gmp'].prefix,
                   "--enable-lto", "--with-quad"]

```