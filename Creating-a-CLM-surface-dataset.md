# Create CLM surface dataset from high resolution (0.05°) raw pft and lai data
First global, then clip to regional extent   
Everything on cheyenne (NCAR/UCAR)

* SCRIP grid file: describes the grid you will run the model on and ocean to atmosphere mapping --> /glade/p/cesmdata/cseg/inputdata/lnd/clm2/mappingdata/grids/SCRIPgrid_0.1x0.1_nomask_c110712.nc
* SCRIP mapping files: created by mkmapdata.sh, tell mksurfdata_map how to map between the output grid and the raw input datasets --> /glade/p/cesmdata/cseg/inputdata/lnd/clm2/mappingdata/maps/0.1x0.1
* fsurdat: created by mksurfdata_map for target resolution --> /glade/p/cesmdata/cseg/inputdata/lnd/clm2/surfdata* (not existing for 0.1x0.1)

## 1) Clone CLM (here release-clm5.0)
```
cd /glade/work/psieber
git clone -b release-clm5.0 https://github.com/ESCOMP/CTSM.git clm5.0
cd clm5.0
./manage_externals/checkout_externals
```

gladequota # check on your use of space

## 2) Prepare SCRIP grid file: reuse existing, round coordinates to 2 digits (python)
```
import xarray as xr
grid = xr.open_dataset('/glade/p/cesmdata/cseg/inputdata/lnd/clm2/mappingdata/grids/SCRIPgrid_0.1x0.1_nomask_c110712.nc')
grid['grid_center_lat'] = grid['grid_center_lat'].round(2)
grid['grid_center_lon'] = grid['grid_center_lon'].round(2)
grid['grid_corner_lat'] = grid['grid_corner_lat'].round(2)
grid['grid_corner_lon'] = grid['grid_corner_lon'].round(2)
grid.to_netcdf('/glade/work/psieber/surfdata_0.1/SCRIPgrid_0.1x0.1_rounded_nomask_c110712.nc')
```

## 3) Create mapping files
Use regridbatch.sh to run mkmapdata.sh in a batch process with mpi   
Required updating the module loads for cheyenne in mkmapdata.sh (we need: intel/18.0.5 esmf_libs/7.1.0r mpt netcdf)

```
cd /glade/work/psieber/clm5.0/tools/mkmapdata
export RES=0.1x0.1
export GRIDFILE='/glade/work/psieber/surfdata_0.1/SCRIPgrid_0.1x0.1_rounded_nomask_c110712.nc'
qsub -A P93300641 ./regridbatch.sh
```

Alternative: use interactive mode (not working, not needed):   
```
cd /glade/work/psieber/clm5.0/tools/mkmapdata
export RES=0.1x0.1
export GRIDFILE='/glade/work/psieber/surfdata_0.1/SCRIPgrid_0.1x0.1_rounded_nomask_c110712.nc'
export REGRID_PROC=1 # default for cheyenne: 1 interactive with mkmapdata, 36 in batch mode with regridbatch.sh
./mkmapdata.sh -r $RES -f $GRIDFILE -t global -l -d # test in debug mode (no output) and write clm-input_data_list
qcmd -- ./mkmapdata.sh -r $RES -f $GRIDFILE -t global # run the job
```

Projects for psieber P93300641 or P93300041

## 4) Create surface dataset (global)

### 1) ONCE: Make the mksurfdata_map executable
```
cd /glade/work/psieber/clm5.0/tools/mksurfdata_map/src
gmake
```

This gave me errors/warnings but it works anyways.

### 2) Make surface dataset(s)
```
cd /glade/work/psieber/clm5.0/tools/mksurfdata_map
export CDATE=230523
export GRIDNAME=0.1x0.1
qcmd -- ./mksurfdata.pl -r usrspec -usr_gname $GRIDNAME -usr_gdate $CDATE -hirespft -no-crop -years 2005
```

OUTPUT: surfdata_0.1x0.1_hist_16pfts_Irrig_CMIP6_simyr2005_c230523.nc   

Test creating with low-res rawdata (works):   
`qcmd -- ./mksurfdata.pl -r usrspec -usr_gname $GRIDNAME -usr_gdate $CDATE -no-crop -years 2005`

Test creating with transient LU (not working):   
`qcmd -- ./mksurfdata.pl -r usrspec -usr_gname $GRIDNAME -usr_gdate $CDATE -no-crop -years 2005-2015`


## Clip surface dataset to regional extent

### 1) Find the indices of lonmin, lonmax, latmin, latmax (python)
```
import xarray as xr
import pandas as pd
glo = xr.open_dataset('/glade/work/psieber/clm5.0/tools/mksurfdata_map/surfdata_0.1x0.1_hist_16pfts_Irrig_CMIP6_simyr2005_c230523.nc')
lon = pd.Series(glo['LONGXY'].isel(lsmlat=0).values)
lat = pd.Series(glo['LATIXY'].isel(lsmlon=0).values)
lonmin = lon.index[lon==-36.95].item() # not +1 for nco
lonmax = lon.index[lon==56.15].item()
latmin = lat.index[lat==28.05].item()
latmax = lat.index[lat==70.65].item()
[lonmin, lonmax, latmin, latmax]
```

### 2) Clip with NCO
```
module load nco
export FNAME_GLO='surfdata_0.1x0.1_hist_16pfts_Irrig_CMIP6_simyr2005_c230523.nc'
export FNAME_REG='surfdata_0.1x0.1_EUR_hist_16pfts_Irrig_CMIP6_simyr2005_c230523.nc'
ncks -d lsmlon,1430,2361 -d lsmlat,1180,1606 $FNAME_GLO -O $FNAME_REG
```

## Locations of raw input data
Low-res (year 2000):   
mksrf_fvegtyp  = '/glade/p/cesm/cseg/inputdata/lnd/clm2/rawdata/pftcftlandusedynharv.0.25x0.25.MODIS.simyr1850-2015.c170412/mksrf_landuse_histclm50_LUH2_2000.c170412.nc'   
mksrf_flai     = '/glade/p/cesm/cseg/inputdata/lnd/clm2/rawdata/pftcftlandusedynharv.0.25x0.25.MODIS.simyr1850-2015.c170412/mksrf_lai_78pfts_simyr2005.c170413.nc'   

High-res (year 2005):   
mksrf_fvegtyp  = '/glade/p/cesm/cseg/inputdata/lnd/clm2/rawdata/pftcftdynharv.0.05x0.05.LUH2.histsimyr2005.c190116/mksrf_landuse_clm52deg005_histLUH2_2005.c190119.nc'   
mksrf_flai     = '/glade/p/cesm/cseg/inputdata/lnd/clm2/rawdata/pftcftdynharv.0.05x0.05.LUH2.histsimyr2005.c190116/mksrf_lai_histclm52deg005_earthstatmirca_2005.c190119.nc'   

LAI streams: /glade/p/cesmdata/cseg/inputdata/lnd/clm2/lai_streams/MODISPFTLAI_0.5x0.5_c140711.nc

## Notes
* hirespft only for 2005 (=present day)
* years 1950-2015 for LUCAS [1950,2015] -> create with transient LU? note that lai will still be climatological
* LAI streams will be interpolated bilinearly from 0.5°, years 2001-2013 (set in CLM namelist, no hires option)

Inspired by this [forum post](https://bb.cgd.ucar.edu/cesm/threads/high-resolution-0-1-degree-clm5-bgc-crop-regional-simulation.8263/)
