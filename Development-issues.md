**CLM code base**  
* We use mainly CTSM release-clm5.0. Updates in cesm2_oas due to cime5.6.39 (cime_comp_mod.F90, cime_driver), MPI_INTEGER issue fixed (oas_clm_define.F90), namcouple
* We only port features from CLM5_features. The code base of CLM5_features is outdates, e.g. it requires python2 (floor divisions partly fixed in the code, one issue remaining when submitting the run), cesm2_oas was based on cime5.6.10
* We might want to couple the next stable release in the future. CTSMdev requires updates in cesm2_oas due to cime6.0.45 (not done) and in the jobscript due to changed variable names (done); different directory structure for cime/ccs_config

**Driver mct vs. nuopc**  
We currently use mct because it is available internally in the CLM code and the default in release-clm5.0.  
We might switch to nuopc/ESMF later, but this requires an independent ESMF installation under the same compiler (currently available with `spack install esmf@8.1.1%gcc@9.3.0 ~pnetcdf` where Jonas fixed the linked mpi-libs from  mpi++ mpi to mpich to make compile on pizdaint; not sure this would work now). We do not have a spack recipe for nvhpc yet (first version of build config for Unicos-nvhpc port in beta tag [v8.3.1b05], https://github.com/esmf-org/esmf/releases/tag/v8.3.1b05). Regression tests were failing in Aug 2022. 

**Netcdf modules**  
In compile_cclm2.sh we set PIO_VERSION="1" (default in clm5.0), so no parallel netcdf is used. When setting PIO_VERSION="2" for parallel netcdf, cores are not able to write output and the run fails.

Nevertheless, in config_machines.xml we load:  
* cray-netcdf-hdf5parallel  
* cray-hdf5-parallel  
* cray-parallel-netcdf  

Needs to be addressed if we want to use parallel netcdf in the future.  
With parallel netcdf, the input files (domain) had to be classic netcdf, not netcdf4 format. I converted them with NCO.

**Regional domain**
* Domain file and surface dataset need to have regional extent
* Longitudes need to be defined as 0-360 (not -180 to 180 as previously). Abort introduced in CLM when a surface dataset with negative longitudes is read in, which happens in src/main/surfrdMod.F90 (see [this commit](https://github.com/ESCOMP/CTSM/commit/43b54eb445e97f1889baa7e50c96de5471195548#diff-3c242de5246fb5fedaae6c71e65a0f038a667cfb16c233f2f939368c0196a2da)). Negative longitudes have resulted in incorrect fields of reflected radiation at night time over the Americas as explained in [this issue](https://github.com/ESCOMP/ctsm/issues/507). 
* Make sure CICE and MOSTART are turned off (compset I2000Clm50SpGs has a stub glacier component, MOSART_MODE=NULL). Otherwise we would need regional inputs to those models (difficult to define where the boundaries of basins are when you define a regional grid). -also, river runoff is a diagnostic which does not interfere with the other models. So as long as you don’t need river runoff, it is ok to turn MOSART off. 

**European domain**  
Longitudes converted to 0-360 (variable xc for grid cell centers, variable xv for grid cell vertices is already in the right format).  
OASIS_dummy.nc needs the same modifications

**CLM with nvhpc**  
Jonas J: I hacked something together to make clm compile with nvhpc: https://github.com/pesieber/CTSM/tree/nvhpc-oasis  
It needs this .cime: https://github.com/pesieber/.cime/tree/nvhpc-oasis  
Prequisite is a sourced spack instance with an installation of `spack install oasis@master%nvhpc +fix_mct_conflict`


