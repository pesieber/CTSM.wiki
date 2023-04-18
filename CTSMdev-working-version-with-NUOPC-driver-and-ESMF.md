### Requirements

Installation of esmf, version 8.4.1 is required. This can be installed using spack through `spack install esmf@8.4.1%gcc@9.3.0 ~pnetcdf esmf_pio='OFF'`

Here, the PIO library dependency is not included (defined by the `esmf_pio='OFF'` - option), as the ESMF installation includes standard  a newer installation of PIO. CTSM is however building and including it's own copy of an earlier version of PIO, which ESMF uses during running. Including the standard ESMF PIO build generates a building error. 

However, using the ESMF build without PIO, I get an undefined error during runtime (see /scratch/snx3000/ivanderk/CCLM2_cases/CTSMdev.gnu.I2000Clm50SpRs.f09_g17.glob.cclm2_20230418-1611/run/cesm.log.46108537.230418-161619). 

So I decided to go for the ESMF installation with PIO (`spack install esmf@8.4.1%gcc@9.3.0 ~pnetcdf`). This requires to update, the version of PIO in the ctsm `Externals.cfg` as follows:

    [parallelio]
    tag = pio2_5_7

to be:

    [parallelio]
    tag = pio2_5_10

then run `./manage_externals/checkout_externals parallelio`.
____

### Description of changes

Addition of ESMFMKFILE pointing to ESMF_DIR (this option through the .cime did not work for me. This is however soft-coded with a spack location so is portable to different users

To overcome a runtime error (cesm couldn’t find the netcdf library path, similar to this [discussion post](https://bb.cgd.ucar.edu/cesm/threads/does-cesm2-supports-netcdf-shared-libraries.5589/) )
I manually added the paths of the netcdf libraries (based on the personal spack builds) within the LD_LIBRARY_PATH. This contains some hardcoded parts (I gave up getting it to work with the spack builds, commented code), and probably ideally, this  is set in config_compiles.xml. 

Finally, the merge conflicts in the PR are caused by settings - which are set for a global case with nuocp driver. 

To test, the compile_ccsm2.sh script needs to be copied to the CTSMdev branch. 

