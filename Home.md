**Welcome to the UK500 wiki!**

```
git clone https://github.com/micdom/UK500
cd UK500
cd SCRIPTS/
. ./make_paths.sh
. ./make_directories.sh
. ./make_xios.sh
. ./make_nemo.sh
. ./make_tools_wad.sh
cp /work/n01/n01/micdom/SEVERN-SWOT/DOWNLOADS/coordinates_AMM15.nc ../DOWNLOADS/
```

**Modify the grid domain**
```
vi ../BUILD_CFG/DOMAIN/namelist.input_UK500
```
```
&nesting
    imin = 570
    imax = 1050
    jmin = 120
    jmax = 1200
    rho  = 3
    rhot = 3
    bathy_update = false
/
```
Then run

`. ./make_coordinates_from_parent.sh `


NOTE: I had to comment some lines in 
`/work/n01/n01/micdom/UK500/BUILD_EXE/NEMO/4.0.6/tools/NESTING/src/agrif_create_coordinates.f90`
because it was giving segmentation fault

I changed the creation of the netcdf to NETCDF4 in 
`/work/n01/n01/micdom/UK500/BUILD_EXE/NEMO/4.0.6/tools/NESTING/src/agrif_interpolation.f90`
`/work/n01/n01/micdom/UK500/BUILD_EXE/NEMO/4.0.6/tools/NESTING/src/agrif_readwrite.f90`
but it does not seem to solve the segmentation fault in this case, so the hacked agrif_create_coordinates.f90 file is still needed.


**Make the bathymetry file (matlab on local servers)**

I have downloaded the 6 EMODNET tiles covering the UK domain from the EMODNET website, I've chosen the ascii file referenced to MSL (EMODNET does now the conversion from LAT to MSL):
E5_MSL_2020.asc,D5_MSL_2020.asc, E4_MSL_2020.asc,D4_MSL_2020.asc, E3_MSL_2020.asc, D3_MSL_2020.asc

I've stitched the tiles together using Matlab, the bathymetry is negative at sea, positive on land, nan/9999 where undefined.
I've interpolated the bathymetry using `griddedInterpolant` function. 
Isolated wet cells, unconnected narrow channels have been removed using the `remove_lake` function available from the https://github.com/NOAA-EMC/gridgen
software package, created for generating grids for WAVEWATCH III. 

I've saved the bathymetry in a netcdf (`bathy_meter9999.nc`) and transferred to ARCHER2:

``scp bathy_meter9999.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/UK500/BUILD_CFG/DOMAIN``

 and changed to positive at sea, negative on land, and -9999 where undefined.

In `$DOMAIN`

`ncflint --fix_rec_crd -w -1.0,0.0 emodnet_in.nc emodnet_in.nc`
[to be checked this step] ncflint --fix_rec_crd -w -1.0,0.0 bathy_meter.nc bathy_meter.nc tmp.nc

NOTE: I've tried to use the AGRIF tools, but without success. The bathymetry file was too big, AGRIF scripts can be run only in serial and it was exceeding the permitted time on ARCHER2. I did some changes to the AGRIF subroutines to be able to handle big netcdf files. 

I've changed all the nf_create and nf90_create to generate NETCDF4.
`/work/n01/n01/micdom/SEVERN-SWOT/BUILD_EXE/NEMO/4.0.6/tools/WEIGHTS/src`
Scripts modified are:
` scripinterp_mod.F90`
` scripgrid_mod.F90`
` scripshape.F90.orig`
` remap_write.f90`
` scripinterp_mod.F90.orig`
` scripshape.F90`

The AGRIF tools are now run on the serial queue, go to `SCRIPTS`:

`sbatch submitagriftools_emodnet.slurm`



