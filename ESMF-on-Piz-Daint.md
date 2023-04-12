## ESMF for gcc
Before installing with spack, we need to set the env-var ESMF_CXXLINKLIBS for daint, so it does not use the default lmpi++ which does not exist. Note that editing your personal package.py requires your own C2SM spack installation (see "new" [here](https://github.com/pesieber/CTSM/wiki/C2SM-spack-on-Piz-Daint)). If you are sourcing the preinstalled C2SM spack instance ("old"), the file is read only.

Get spack in the command line and configure it (if not in your .bashrc): `. spack-c2sm/setup-env.sh`

Open ESMF's package.py: `spack edit esmf` 

In line 192, set the env-var ESMF_CXXLINKLIBS=libmpichcxx for daint:  
Old: `os.environ['ESMF_CXXLINKLIBS'] = '-lmpifort'`  
New: `os.environ['ESMF_CXXLINKLIBS'] = 'libmpichcxx'`  

Now install with C2SM spack:   
`spack install esmf@8.1.1%gcc@9.3.0 ~pnetcdf`




