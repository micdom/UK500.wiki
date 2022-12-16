Welcome to the UK500 wiki!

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

Modify the grid domain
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


Make the bathymetry file

I have downloaded the 4 EMODNET tiles covering the UK domain from the EMODNET website, I've chosen the asciii file referenced to MSL (EMODNET does now the conversion from LAT to MSL).

E4_MSL_2020.asc,D4_MSL_2020.asc, E3_MSL_2020.asc, D3_MSL_2020.asc

I've stiched the tiles together using Matlab


NOTE: Bathymetry generation, I'm temporary back to the Severn domain, to try to generate the small bathymetry from the large EMODNET bathymetry file
 NETCFD4
 scripinterp_mod.F90
 scripgrid_mod.F90
 scripshape.F90.orig
 remap_write.f90
 scripinterp_mod.F90.orig
 scripshape.F90

run the generation on the queue and not interactively


