---
## addLore Branch ##

I am trying to put the Lore dependency based on polyopt in my optimizations.
This branch is based on this project https://bitbucket.org/thiagotei/lorerose-dev .

Important:

  * Needs to run in `gienah` machine, the libraries required are there and there is a complicated confusing of old versions. I could not make it work in another machine.
  * Needs to be compiled with `gcc-4.8` and `gxx-4.8` (I think) because Rose lib used (`/shared/rose_04242017/install`) was done using this version.

To compile in gienah use:
```
CXX=g++-4.8 CC=gcc-4.8 cmake -DROSE_PATH=/shared/rose_04242017/install ..
```

### Lore Optimizations

The good thing about the Lore optimizations is that they have dependency check (except unroll).
In order to have this, I have to add the pragmas `scope` and `endscope` to the code region before checking 
dependencies.

* Tiling: the parameters are the `targetLevel` and `factor`. The `targetLevel` starts from 1.

* Interchange: 

* Distribute: this was originally to distribute only inner loops. It creates new loops to all independent statements. the parameters are `targetLevel`, and it starts from 1.

* Unroll and Jam:

* Unroll: this was originally to unroll only inner loops.