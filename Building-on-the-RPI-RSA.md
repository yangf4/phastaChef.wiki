# Compile with mvapich2
## environment

open a new file named "env-rsa.sh" and write the following into it:

```
ln -snf /usr/lib64/libslurm.so.30 $HOME/libslurm.so.27
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME

module load \
gcc/6.2.0_1 \
mvapich2 \
parmetis/4.0.3 \
zoltan/3.8 \
simmetrix/simModSuite/12.0-180811 \
cmake/3.9.1
```

Then source it:

```
source env-rsa.sh
```

## configure

open a new file named "config.sh" and write the following into it:

```
#!/bin/bash -e

cmake .. \
-DCMAKE_C_COMPILER=mpicc \
-DCMAKE_CXX_COMPILER=mpicxx \
-DCMAKE_Fortran_COMPILER=mpif90 \
-DCMAKE_BUILD_TYPE=Release \
-DSCOREC_PREFIX=/path/to/core/build/install \
-DPHASTA_SRC_DIR=/path/to/phasta \
-DPHASTA_INCOMPRESSIBLE=OFF \
-DPHASTA_COMPRESSIBLE=ON \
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

## compile

```
make -j 8
```

# Compile with openmpi
## environment

open a new file named "env-rsa.sh" and write the following into it:

```
ln -snf /usr/lib64/libslurm.so.30 $HOME/libslurm.so.27
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME

module load \
  gcc/6.3.0_1 \
  openmpi/2.1.1_1 \
  parmetis \
  zoltan \
  pumi \
  simmetrix/simModSuite/12.0-180811 \
  cmake/3.9.1
```

Then source it:

```
source env-rsa.sh
```

## configure

open a new file named "config.sh" and write the following into it:

```
#!/bin/bash -e

cmake .. \
-DCMAKE_C_COMPILER=mpicc \
-DCMAKE_CXX_COMPILER=mpicxx \
-DCMAKE_Fortran_COMPILER=mpif90 \
-DCMAKE_BUILD_TYPE=Release \
-DSCOREC_PREFIX=/path/to/core/build/install \
-DPHASTA_SRC_DIR=/path/to/phasta \
-DPHASTA_INCOMPRESSIBLE=OFF \
-DPHASTA_COMPRESSIBLE=ON \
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

## compile

```
make -j 8
```