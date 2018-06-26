---
## addLori Branch ##

I am trying to put the Lori dependency based on polyopt in my optimizations.
This branch is based on this project https://bitbucket.org/thiagotei/lorirose-dev .

Important:

  * Needs to run in `gienah` machine, the libraries required are there and there is a complicated confusing of old versions. I could not make it work in another machine.
  * Needs to be compiled with `gcc-4.8` and `gxx-4.8` (I think) because Rose lib used (`/shared/rose_04242017/install`) was done using this version.

To compile in gienah use:
```
CXX=g++-4.8 CC=gcc-4.8 cmake -DROSE_PATH=/shared/rose_04242017/install ..
```