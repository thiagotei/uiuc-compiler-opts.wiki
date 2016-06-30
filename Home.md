# Welcome

Link to [Install Rose on BW](https://bitbucket.org/thiagotei/rose-dev/wiki/Rose%20Installation).

Welcome to your wiki! This is the default page we've installed for your convenience. Go ahead and edit it.

Go ahead and try:

```
$ git clone https://thiagotei@bitbucket.org/thiagotei/rose-dev.git/wiki
```

## How to build and compile

### Build
The variables ```ROSE_PATH``` and ```BOOST_ROOT``` must be set. Assuming that the libs are on the ```<path>/lib``` and
includes are ```<path>/include```. 

```
cmake -DROSE_PATH=<rose-path> -DBOOST_ROOT=<boost-path> <path to rose-dev dir>
```

Example:
```
mkdir $HOME/rose-dev/build
cd $HOME/rose-dev/build
cmake -DROSE_PATH=/usr/workspace/wsa/bluenet/thiago/spack/opt/spack/chaos_5_x86_64_ib/gcc-4.4.7/rose-0.9.7-liohtdx2kzvtroo5myaav7n6uxt64u34 -DBOOST_ROOT=/usr/workspace/wsa/bluenet/thiago/spack/opt/spack/chaos_5_x86_64_ib/gcc-4.4.7/boost-1.54.0-6qgaiz54p56azkpjpzeqmvedlfm4cirn ..
```

In order to debug the boost library ```-DBoost_DEBUG=ON``` can be used.

### Compile 

After build:

```make``` or ```make VERBOSE=1``` to see detailed compilation.
