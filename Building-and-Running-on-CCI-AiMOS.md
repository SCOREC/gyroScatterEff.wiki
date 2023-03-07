## Overview 

The following instructions will build the gyroScatterEff kernel on the CCI AiMOS system.

More info on AiMOS is here: https://docs.cci.rpi.edu/clusters/DCS_Supercomputer/

A description of the CCI filesystems is here: https://docs.cci.rpi.edu/File_System/

The CCI restricts outbound connections to the internet.  To access GitHub the proxy needs to be setup in your user account following the instructions here:  https://docs.cci.rpi.edu/landingpads/Proxy/

After setting the environment variables, type the following command
```
git config --global http.proxy http://proxy:8888
```

## build dependencies

`cd` to a working directory that will contain *all* your source code (including
this directory) and build directories.  That directory is referred to as `root`
in the following bash scripts.

`barn/gyroScatter` is a good choice for the location of the `root` directory.  More info on the `barn` filesystem is here: https://docs.cci.rpi.edu/File_System/#barn-long-term-storage

Create a file named `envVolta.sh` with the following contents:

```
export root=$PWD 

module use /gpfs/u/software/dcs-rhel8-spack-install/v0162gccSpectrum/lmod/linux-rhel8-ppc64le/Core/
module load spectrum-mpi/10.4-2ycgnlq gcc/8.4.1
module load cmake/3.20.0/1 cuda/11.1-3vj4c72

export OMPI_CXX=g++
export OMPI_CC=gcc
export OMPI_FC=gfortran

function getname() {
  name=$1
  machine=`hostname -s`
  buildSuffix=${machine}-cuda
  echo "build-${name}-${buildSuffix}"
}
export kk=$root/`getname kokkos`/install
export oh=$root/`getname omegah`/install
export cab=$root/`getname cabana`/install
export mf=$root/`getname meshFields`/install
CMAKE_PREFIX_PATH=$kk:$kk/lib64/cmake:$oh:$cab:$mf:$CMAKE_PREFIX_PATH

cm=`which cmake`
echo "cmake: $cm"
echo "kokkos install dir: $kk"
```


Create a file named `buildAll_volta.sh` with the following contents:

```
#!/bin/bash -e

#kokkos
cd $root
git clone -b 3.6.00 https://github.com/kokkos/kokkos.git
mkdir -p $kk
cd $_/..
cmake ../kokkos \
  -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
  -DKokkos_ARCH_VOLTA70=ON \
  -DKokkos_ENABLE_SERIAL=ON \
  -DKokkos_ENABLE_OPENMP=off \
  -DKokkos_ENABLE_CUDA=on \
  -DKokkos_ENABLE_CUDA_LAMBDA=on \
  -DKokkos_ENABLE_DEBUG=off \
  -DCMAKE_INSTALL_PREFIX=$PWD/install
make -j 24 install

#omegah
cd $root
git clone https://github.com/sandialabs/omega_h.git
[ -d $oh ] && rm -rf ${oh%%install}
mkdir -p $oh 
cd ${oh%%install}
cmake ../omega_h \
  -DCMAKE_INSTALL_PREFIX=$oh \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_SHARED_LIBS=OFF \
  -DOmega_h_USE_Kokkos=ON \
  -DOmega_h_USE_CUDA=on \
  -DOmega_h_CUDA_ARCH=70 \
  -DOmega_h_USE_MPI=OFF  \
  -DBUILD_TESTING=on  \
  -DCMAKE_CXX_COMPILER=g++ \
  -DKokkos_PREFIX=$kk/lib64/cmake
make -j8 install

#cabana
cd $root
git clone https://github.com/ECP-copa/Cabana.git cabana
[ -d $cab ] && rm -rf ${cab%%install}
mkdir -p $cab
cd ${cab%%install}
cmake ../cabana \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
  -DCabana_ENABLE_MPI=OFF \
  -DCabana_ENABLE_CAJITA=OFF \
  -DCabana_ENABLE_TESTING=OFF \
  -DCabana_ENABLE_EXAMPLES=OFF \
  -DCabana_ENABLE_Cuda=ON \
  -DCMAKE_INSTALL_PREFIX=$cab
make -j 24 install
#meshFields
cd $root
git clone https://git@github.com/SCOREC/meshFields.git
cmake -S meshFields -B ${mf%%install} \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_INSTALL_PREFIX=$mf
cmake --build ${mf%%install} -j2 --target install

```

Make the script executable:

```
chmod +x buildAll_volta.sh
```


Source the environment script from this work directory:

```
source envVolta.sh
```

Run the build script:

```
./buildAll_volta.sh
```

## download kernel input data

Use `scp` to copy the files to AiMOS.  See the README.md for download instructions.


## build gyroScatterEff

The following assumes that the environment is already setup (see above) and the
`root` directory is the same directory used to build the dependencies.

```
cd $root
git clone https://github.com/SCOREC/gyroScatterEff
cmake -S gyroScatterEff -B build-gyroScatterEff-cuda -DCMAKE_BUILD_TYPE=Release -DDATA_DIR=run/
cmake --build build-gyroScatterEff-cuda 
```

## run 

Jobs on AiMOS are scheduled to run using SLURM (https://docs.cci.rpi.edu/Slurm/).

Create a SLURM job script named `runGyroScatter.sh` with the following contents:

```
#!/bin/bash
#SBATCH --job-name=gyroScatter
#SBATCH --gres=gpu:6
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --time=00:05:00
srun ./build-gyroScatterEff-cuda/gyroScatterEff run/gyroScatterData0 0 10
``` 

Make it executable:

```
chmod +x runGyroScatter.sh
```

Submit the job to SLURM:

```
sbatch ./runGyroScatter.sh
```

If all goes well the following output should appear in the slurm job output file (`slurm-<job#>.out`):

```
version 0.2.0
mode: omegah
done
```