# 7 steps to build and run CCLM2 (CLM side only) on Piz Daint

Currently under gnu/gcc (some parts for nvidia/nvhpc added)

1) **spack**: source and configure the preinstalled C2SM spack instance
2) **OASIS library**: install with spack
3) **.cime**: in your $HOME, clone https://github.com/pesieber/.cime
4) **CCLM2 root directory**: in $PROJECT (or where you want to build CCLM2), create a base directory for CCLM2 (this will be $CCLM2ROOT)
5) **CLM-oasis interface**: in $CCLM2ROOT, clone the OASIS interface for CLM: https://github.com/pesieber/cesm2_oas
6) **CLM**: in $CCLM2ROOT, clone CLM (the CLM base directory will be $CLMROOT)
* clm5.0 (original code forked from NCAR, main addition is my jobscript): https://github.com/pesieber/CTSM (clone the release-clm5.0 branch, see README)
* CLM_features (Ronny's old code base with additional features, see README): https://github.com/pesieber/CLM5_features (clone main branch)
7) **Compile**: to build CLM (with/without OASIS library links and interface, for the European/global domain), run compile_cclm2.sh located in $CLMROOT

When running CLM for the first time, new cesm input data are needed on $SCRATCH. Consider a separate xfer job to avoid rsyncing lots of data from the login node! (see step 7)

# The details
## 1) spack
a) Source the preinstalled C2SM spack instance (see https://c2sm.github.io/spack-c2sm/Install.html)
```
module load cray-python
source /project/g110/spack/user/daint/spack/share/spack/setup-env.sh
```

Alternative: automatically source the correct preinstalled spack instance depending on the machine you are working on.   
Add in your .bashrc:
```
case $(hostname -s) in  
      tsa*|arolla*) module load python/3.7.4; export SPACK_ROOT=/project/g110/spack/user/tsa/spack ;;  
      daint*) module load cray-python; export SPACK_ROOT=/project/g110/spack/user/daint/spack ;;  
esac  
source $SPACK_ROOT/share/spack/setup-env.sh  
```

b) Change location for spack package installations  
Default is $SCRATCH, use $PROJECT or $STORE which are not wiped-out regularly.
Create config.yaml
```
mkdir .spack
touch ~/.spack/config.yaml
```
Add in your config.yaml file:
```
config:
   install_tree: /project/sm61/psieber/spack-install/
```

## 2) OASIS library
Install with spack (requires an existing spack recipe!).  
For gcc:
```
spack install oasis@master%gcc@9.3.0 fflags="-ffree-line-length-512"
```

For nvhpc:
```
spack install oasis%nvhpc
```

## 3) .cime
Clone .cime in your $HOME from https://github.com/pesieber/.cime. This provides the configuration files for our machine (pizdaint), compilers (gnu, gnu-oasis) and batch system (slurm).  

`config_machines.xml` defines the build and run environment (loaded modules), mpi library and directory structure. Also ESMF links if used (unfinished).  
PrgEnv and compiler gnu/gcc: PrgEnv-gnu and gcc/9.3.0 (switch from default)
PrgEnv and compiler nvidia/nvhpc: PrgEnv-nvidia and nvhpc/21.3 (add to nvidia/21.3 loaded by PrgEnv-nvidia)
  
`config_compilers.xml` defines compiler flags. Flags for oasis are included here (compiler "gnu-oasis" and "nvhpc-oasis"). The user oasis path is set automatically using `spack location -i oasis%gcc` and `spack location -i oasis%nvhpc`.

With HTTPS
```
git clone https://github.com/pesieber/.cime
```

Or with SSH key
```
git clone git@github.com:pesieber/.cime.git
```

When making changes to config files, verify as follows:
```
xmllint --noout --schema $CLMROOT/cime/config/xml_schemas/config_machines.xsd $HOME/.cime/config_machines.xml
xmllint --noout --schema $CLMROOT/cime/config/xml_schemas/config_compilers_v2.xsd $HOME/.cime/config_compilers.xml
xmllint --noout --schema $CLMROOT/cime/config/xml_schemas/config_batch.xsd $HOME/.cime/config_batch.xml
```

## 4) CCLM2 root directory
In $PROJECT (or where you want to build CCLM2), create a base directory for CCLM2 (this will be $CCLM2ROOT).  
e.g.
```
cd $PROJECT
mkdir CCLM2
```

## 5) CLM-oasis interface
In $CCLM2ROOT, clone the OASIS interface for CLM from https://github.com/pesieber/cesm2_oas.  
e.g.
```
cd CCLM2
git clone https://github.com/pesieber/cesm2_oas
```

## 6) CLM
In $CCLM2ROOT, clone CLM (the CLM base directory will be $CLMROOT).  
Note: running `checkout_externals` will clone the component versions specified in `Externals.cfg`.

a) clm5.0
This is the original code forked from NCAR, main addition is my jobscript: https://github.com/pesieber/CTSM.git.  
e.g.
```
git clone -b release-clm5.0 https://github.com/pesieber/CTSM.git clm5.0
cd clm5.0
./manage_externals/checkout_externals
```

b) CLM5_features
This is Ronny's old code base with additional features, see README: https://github.com/pesieber/CLM5_features. The code is not based on release-clm5.0, although most science updates for clm5.0 are included. Issues:
* The code is based on python2 and we "ported" it to python3 by rewriting floor divisions from / to // so they evaluate to integer, not to float.
* The version of checkout_externals fails with python >=3.8, therefore we switch to a lower version on daint by unloading cray-python (gives python3.6).
e.g.
```
git clone git@github.com:pesieber/CLM5_features.git clm5_features
module unload cray-python
cd clm5_features
./manage_externals/checkout_externals
```

For another workaround see here: https://bb.cgd.ucar.edu/cesm/threads/known-issue-running-manage_externals-with-python-3-8-and-later.5072/  
However, this would replace the manage_externals directory where we have inserted a new cime tag with fixed floor division: https://github.com/pesieber/cime/tree/cime_python3  

## 7) Compile
To build and run either of the CLM versions, run compile_cclm2.sh located in $CLMROOT.  
e.g.
```
cd clm5.0
bash compile_cclm2.sh
```

Settings to review/adapt in `compile_cclm2.sh`:
* $COMPILER: choose compiler and compiling without/with OASIS library links and interface (gnu vs. gnu-oasis, nvhpc vs. nvhpc-oasis)
* $DOMAIN: choose EURO-CORDEX (eur), South-America (sa) or global (glob) domain
* CESM inputdata are synced from the project folder to $SCRATCH with a separate xfer job; consider running ./case.submit with a dependency so the job can only start after the transfer job has been completed (usually the transfer is much faster than the build). Alternatively, run the xfer job before and then rsync from the compile script for individual updates in the input files

**Notes on regional domain and OASIS coupling**
* Domain file and surface dataset (fsurdat) need to have the same grid and extent
* Longitudes in the domain file ('xc') now need to be specified as 0-360, not -180/180 around the zero line
* OASIS_dummy.nc contains identical domain variables but dimensions are ('lat', 'lon', 'nv'). ('xc' needs to be specified as 0-360)
* OASIS_dummy.nc and OASIS.stream.txt are required by DATM to specify the grid of the COSMO atmospheric forcing, replacing the prescribed forcing from e.g. GSWP. Both need to be placed in $CASEDIR/run and the stream file has to be specified in DATM's namelist datm_in. There steps are performed by the job script (no need for manual changes!). For info on DATM streams see [documentation](see also https://esmci.github.io/cime/versions/maint-5.6/html/data_models/input-namellists.html).

## Directory structure on $SCRATCH
* CCLM2_cases (build and run)
* CCLM2_inputdata (has to be on $SCRATCH to read at runtime)
* CCLM2_logs (custom log written by `compile_cclm2.sh` and copy of `compile_cclm2.sh` itself)
* CCLM2_output (after a successful run, CLM output is transferred from CCLM2_cases/run to here)
