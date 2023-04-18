# 7 steps to build and run CCLM2 (CLM side only) on Piz Daint

Currently under gnu/gcc (some parts for nvidia/nvhpc added)

1) **spack**: install and configure a C2SM spack instance
2) **OASIS library**: install with spack
3) **cosmo**: install with spack
4) **.cime**: in your $HOME, clone https://github.com/pesieber/.cime
5) **CCLM2 root directory**: in $PROJECT (or where you want to build CCLM2), create a base directory for CCLM2 (this will be $CCLM2ROOT)
6) **CLM-oasis interface**: in $CCLM2ROOT, clone the OASIS interface for CLM: https://github.com/pesieber/cesm2_oas
7) **CLM**: in $CCLM2ROOT, clone CLM (the CLM base directory will be $CLMROOT)
8) **Compile**: to build CLM (with/without OASIS library links and interface, for the European/global domain), run compile_cclm2.sh located in $CLMROOT
9) **test**

When running CLM for the first time, new cesm input data are needed on $SCRATCH. Consider a separate xfer job to avoid rsyncing lots of data from the login node! (see step 7)

# The details
## 1) C2SM spack
See separate page, ideally switch to your own installation of C2SM spack instead of sourcing the preinstalled instance on daint:  
https://github.com/pesieber/CTSM/wiki/C2SM-spack-on-Piz-Daint

## 2) OASIS library
Install with spack (requires an existing spack recipe!).  
For gcc:
```
spack install oasis@master%gcc@9.3.0 +fix_mct_conflict
```

For nvhpc:
```
spack install oasis%nvhpc +fix_mct_conflict
```

## 3) cosmo
### cpu
```
spack installcosmo cosmo@c2sm-features%gcc@9.3.0 cosmo_target=cpu ~cppdycore +oasis ^oasis+fix_mct_conflict
```
or
```
spack installcosmo cosmo@c2sm-features%nvhpc cosmo_target=cpu ~cppdycore +oasis ^mpich%nvhpc ^oasis+fix_mct_conflict
```
### gpu
```
spack installcosmo cosmo@c2sm-features%nvhpc +oasis ^mpich%nvhpc
```

## 4) .cime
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

## 5) CCLM2 root directory
In $PROJECT (or where you want to build CCLM2), create a base directory for CCLM2 (this will be $CCLM2ROOT).  
e.g.
```
cd $PROJECT
mkdir CCLM2
```

## 6) CLM-oasis interface
In $CCLM2ROOT, clone the OASIS interface for CLM from https://github.com/pesieber/cesm2_oas.  
e.g.
```
cd CCLM2
git clone https://github.com/pesieber/cesm2_oas
```

## 7) CLM
In $CCLM2ROOT, clone CLM (the CLM base directory will be $CLMROOT).  
Note: running `checkout_externals` will clone the component versions specified in `Externals.cfg`.

**a) clm5.0**  
This is the original code forked from NCAR, no updates merged since Nov 2022.  
Main addition is my jobscript: https://github.com/pesieber/CTSM/blob/release-clm5.0/compile_cclm2.sh   
e.g.
```
git clone -b release-clm5.0 git@github.com:pesieber/CTSM.git clm5.0
cd clm5.0
./manage_externals/checkout_externals
```

**b) CTSMdev**  
This is the original code forked from NCAR, with updates in the development branch merged in April 2023.  
Uses the same jobscript as for clm5.0.
e.g.
```
git clone -b master git@github.com:pesieber/CTSM.git CTSMdev
cd CTSMdev
./manage_externals/checkout_externals
```

**c) CLM5_features**  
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

## 8) Compile
For the CCLM2 test case, see 9)
To build and run either of the CLM versions, run compile_cclm2.sh located in $CLMROOT with spack loaded (`source path/to/spack/setup_env.sh`).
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

## 9) test case
Create a test case for the EU-CORDEX_50km configuration like this
```
./compile_cclm2.sh test
```
In the created case, go to the `run` folder. There copy or link these files:
* `cesm.exe` (e.g. with `ln -s ../bld/cesm.exe .`)
* `cosmo` (either from the `cosmo/ACC` folder for a local build or find it using `spack find -p cosmo@...` otherwise)
* `cosmo_env.sh` which you can generate with `spack load --sh cosmo@... > cosmo_env.sh`
Finally submit the case with
```
./submit_cclm2.sh
```
