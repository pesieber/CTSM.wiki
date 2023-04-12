## ESMF for gcc
Before installing with spack, we need to set the env-var ESMF_CXXLINKLIBS for daint, so it does not use the default lmpi++ which does not exist. Note that editing your personal package.py requires your own C2SM spack installation (see "new" [here](https://github.com/pesieber/CTSM/wiki/C2SM-spack-on-Piz-Daint)). If you are sourcing the preinstalled C2SM spack instance ("old"), the file is read only.

Get spack in the command line and configure it (if not in your .bashrc):  
`source $PROJECT/spack-c2sm/setup-env.sh`

Open ESMF's package.py: `spack edit esmf` 

In line 192, set the env-var ESMF_CXXLINKLIBS=libmpichcxx for daint:  
Old: `os.environ['ESMF_CXXLINKLIBS'] = '-lmpifort'`  
New: `os.environ['ESMF_CXXLINKLIBS'] = 'libmpichcxx'`  

Now install with C2SM spack:   
`spack install esmf@8.2.0%gcc@9.3.0 ~pnetcdf`

Note that version `esmf@8.1.1` leads to: Error: There is no specific subroutine for the generic 'esmf_xgridget' at (1)

## ESMF for nvhpc
Jonas made a spack recipe that could be installed with spack dev-build <spec> and some manual hacks.  
We were not able to test it because compiling CLM with nvhpc failed at that time.

## Steps to build ESMF from source (do not use, just to remember, from August 2022)

(1) Download ESMF 8.3.0 from github and add build_config for Unicos.nvhpc
```
cd $HOME
git clone https://github.com/esmf-org/esmf.git --branch main
mkdir esmf/build_config/Unicos.nvhpc.default
```

Add Theos build_config
```
rsync -av pesieber@fog.ethz.ch:~/build_rules.mk links/project_shared/esmf_buildrules/
cp ~/links/project_shared/esmf_buildrules/build_rules.mk ~/esmf/build_config/Unicos.nvhpc.default
cd ~/esmf/build_config/Linux.nvhpc.default
cp ESMC_Conf.h ESMF_Conf.inc ~/esmf/build_config/Unicos.nvhpc.default/
```

ESMF build_config
```
mkdir ~/links/project_shared/esmf_buildrules/esmf-beta-v8.3.1b05
cd ~/links/project_shared/esmf_buildrules/esmf-beta-v8.3.1b05
wget <github_raw-URL_eachfile>
rsync -r ../esmf-beta-v8.3.1b05/ ~/esmf/build_config/Unicos.nvhpc.default/
```

(2) Load modules for compiling with nvhpc (same as for CTSM)
```
module load daint-gpu`
module switch PrgEnv-cray PrgEnv-nvidia
module load cray-netcdf-hdf5parallel
module load cray-hdf5-parallel
module load cray-parallel-netcdf
```

(3) Check and set env variables
```
cd ~/esmf
export ESMF_DIR=$HOME/esmf
export ESMF_INSTALL_PREFIX=$ESMF_DIR/install-beta
export CPATH=$CRAY_NVIDIA_PREFIX/compilers/include-gcc70:$CPATH
export ESMF_COMPILER=nvhpc
export ESMF_NETCDF=standard
export ESMF_PNETCDF=standard
export ESMF_NETCDF_INCLUDE=$CRAY_NETCDF_HDF5PARALLEL_PREFIX/include
export ESMF_NETCDF_LIBPATH=$CRAY_NETCDF_HDF5PARALLEL_PREFIX/lib
export ESMF_PNETCDF_INCLUDE=$CRAY_PARALLEL_NETCDF_PREFIX/include
export ESMF_PNETCDF_LIBPATH=$CRAY_PARALLEL_NETCDF_PREFIX/lib
export ESMF_NETCDFF_INCLUDE=$CRAY_NETCDF_HDF5PARALLEL_PREFIX/include
export ESMF_NETCDFF_LIBPATH=$CRAY_NETCDF_HDF5PARALLEL_PREFIX/lib
export ESMF_NETCDFF_LIBS="-lnetcdff"
```

Get info on how it will be compiled:
```
make info
make info > makeinfo 2>&1
make info | grep "COMPILER"
```

We want MPI support, so we use the default ESMF_COMM=mpi, not mpiuni  

(4) Check internal/system lapack. If needed, build your own lapack and blas (both included in packages netlib-lapack or openblas)  
```
module load daint-gpu
module switch PrgEnv-cray PrgEnv-nvidia
spack install netlib-lapack%nvhpc
```

Make sure to load netlib-lapack before building CTSM. Add to your build script: `spack load netlib-lapack%nvhpc`

(5) Compile and install (or run test) 
``` 
make -j # compile, creates binaries
make -j > buildlog 2>&1
make install # install binaries in paths so they can be invoked from anywhere in the system, creates ESMF_INSTALL_PREFIX
```

Now we get:  
ESMF_LIBDIR=/users/psieber/esmf/install/lib/libO/Unicos.nvhpc.64.mpi.default  
ESMF_LDIR=/users/psieber/esmf/install/lib/libO/Unicos.nvhpc.64.mpi.default  
ESMF_MKFILE=/users/psieber/esmf/install/lib/libO/Unicos.nvhpc.64.mpi.default/esmf.mk  
