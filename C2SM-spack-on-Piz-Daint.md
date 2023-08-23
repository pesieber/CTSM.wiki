# How to install and configure C2SM spack
Required for OASIS, COSMO and ESMF (ESMF only with new spack)

## Optional: clean your old spack instance
Clean your old spack instance before installing a newer version.  
To clean a Spack instance, empty the caches, uninstall everything and remove misc caches:
```
spack clean -a # cleans all misc caches
spack uninstall -a # uninstalls all packages
rm -rf ~/.spack # removes user scope data
```

Also:
* remove directories on $SCRATCH (build-stage and module files)
* remove directories on $PROJECT (spack-c2sm and spack-install)
* remove or update entries in .bashrc

## New: install your own C2SM spack instance
See https://c2sm.github.io/spack-c2sm/latest/QuickStart.html  
Preferably on $PROJECT (check docs for latest recommended version):  
`git clone --depth 1 --recurse-submodules --shallow-submodules -b v0.18.1.10 git@github.com:C2SM/spack-c2sm.git`

Add in your .bashrc (gets spack in the command line, auto-detects your machine and configures your instance for it)  
`source $PROJECT/spack-c2sm/setup-env.sh`

Add in ~/.spack/config.yaml   
`config:   `
   `install_tree: /project/sm61/psieber/spack-install/`

## Old: source the preinstalled C2SM spack instance
See https://c2sm.github.io/spack-c2sm/Install.html  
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

## Change the location for spack package installations (for new and old spack instances)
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