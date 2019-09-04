## Checkout codes
To compile `phastaChef`, one needs to checkout [phasta](https://github.com/SCOREC/phasta) and install [core](https://github.com/SCOREC/core) first.

Notice that, when compiling core code, one needs to enable the FORTRAN interface for use with phastaChef. Please set:

``-DPUMI_FORTRAN_INTERFACE=ON`` 

``-DCMAKE_Fortran_COMPILER=gfortran``

## Environment

open a new file named "env-source.sh" and write the following into it:

```
module load \
cmake \
gcc/4.9.2 \
libles/15 \
mpich3/3.1.2-thread-multiple \
parmetis/mpich3.1.2/4.0.3 \
zoltan/mpich3.1.2/3.81 \
simmetrix/simModSuite
```

Then source it:

```
source env-source.sh
```

## Configure

open a new file named "config.sh" and write the following into it:

```
opt="-Wextra -pedantic -g -O3 "

cmake .. \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_C_COMPILER=mpicc \
-DCMAKE_CXX_COMPILER=mpicxx \
-DCMAKE_Fortran_COMPILER=gfortran \
-DCMAKE_C_FLAGS="$opt" \
-DCMAKE_CXX_FLAGS="$opt" \
-DCMAKE_EXE_LINKER_FLAGS="-ldl $opt" \
-DCMAKE_INSTALL_PREFIX=$PWD/install_nothread/ \
-DSCOREC_PREFIX=**/path/to/core/build/install** \
-DPHASTA_SRC_DIR=**/path/to/phasta** \
-DPHASTA_INCOMPRESSIBLE=OFF \
-DPHASTA_COMPRESSIBLE=ON \
-DPHASTA_USE_SVLS=OFF \
-DPHASTA_USE_PETSC=OFF \
..
```
Notice:
* set `-DSCOREC_PREFIX` to the path where the core code is installed
* set `-DPHASTA_SRC_DIR` to the path to the PHASTA code

Then source it under build directory:

```
mkdir build
cd build
source ../config.sh
```

## Compile

```
make -j 8
```

## Run
In the build directory, one should have an execution `loopChefPhasta`

To run the phastaChef loop driver, one should prepare the following files in the same folder: `adapt.inp`, `input.config`, `solver.inp`. `adapt.inp` is the file used when running `chef`; `input.config` and `solver.inp` are the files used when running `phasta`.

Command to run the execution:

`mpirun -np #processors ./loopChefPhasta [max number of time steps]`

One may note that in `solver.inp`, we also have a number for the time steps. That one dictates how many time steps in one solver. After that, it will trigger the mesh adaptation. The max number of time steps dictates how many time steps in total. 
