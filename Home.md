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

I've stitched the tiles together using Matlab (there are 4 points of overlap in both directions in the tiles!), the bathymetry is negative at sea, positive on land, nan/9999 where undefined.
I've interpolated the bathymetry using `griddata or griddedInterpolant` function. 
Isolated wet cells, unconnected narrow channels and lakes have been removed using the `remove_lake` function available from the https://github.com/NOAA-EMC/gridgen
software package, created for generating grids for WAVEWATCH III. 

I've saved the bathymetry in a netcdf (`bathy_meter9999.nc`) and transferred to ARCHER2:

``scp bathy_meter9999.nc $USER@login.archer2.ac.uk:/work/n01/n01/$USER/UK500/BUILD_CFG/DOMAIN``

On ARCHER2, In `$DOMAIN` I changed the bathy to positive at sea, negative on land, and -9999 where undefined.

```
module load load-epcc-module
module load nco/5.1.6
ncflint --fix_rec_crd -w -1.0,0.0 bathy_meter9999.nc bathy_meter9999.nc tmp.nc
mv tmp.nc bathy_meter.nc
```

NOTE: I've tried to use the AGRIF tools to produce the bathymetry, but without success. The bathymetry file was too big, AGRIF scripts can be run only in serial and it was exceeding the permitted time on ARCHER2. I did some changes to the AGRIF subroutines to be able to handle big netcdf files. 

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

**Make the domain configuration file**

Finally generate the ```domain_cfg.nc``` file using the `coordinates.nc`, `bathy_meter.nc`. This is done in the tools directory using ``make_domain_cfg.sh`` script in the SCRIPTS directory. The tools used are the DOMAINcfg and REBUILD_NEMO tools. The DOMAINcfg tool is submitted as a slurm job.

If making changes to the configuration, these are controlled by the namelist_cfg file. In this configuration, it is ```$DOMAIN/"$REPO"_s-sig_DOMAINcfg_namelist_cfg```, as per ```$WDIR/SCRIPTS/make_domain_cfg.sh```. Ensure this has the appropriate parameters and number of lat,lon,depth levels etc set.

For example the lateral size of the domain can be extracted from `bathy_meter.nc` using `ncdump -h bathy_meter.nc`, then namelist can be edited accordingly e.g.: for the UK500 domain

```
vi namelist_cfg
   ...
   jpidta      =     1443   !  1st lateral dimension ( >= jpi )
   jpjdta      =     3243   !  2nd    "         "    ( >= jpj )
   jpkdta      =      31   !  number of levels      ( >= jpk )
   ...
```

When ready, run:
```
cd SCRIPTS
. ./make_domain_cfg.sh
```
For the UK500 domain this script runs the domain decomposition in parallel on 128 processors, the tiles are then rebuilt together to create `domain_cfg.nc`, last step is to copy it in  ``$DOMAIN``.

**Run unforced**

In this experiment an unforced ocean is initialised from rest. It is initialised with constant density. Any velocities that are generated are the result of model errors. These can be either i) genuine code bugs (hopefully zero), or ii) numerical errors. This can be a useful check that things are working as expected.

The model can be initialised with constant density either by prescribing it as an initial condition, or by compiling it into the code as an analytic function. Here we do the latter.

`export CONFIG=NEMOconstTS # NEMO exec with hardwired constant T,S` 

It will select and compile with a prescribed stratification given in `$NEMO/cfgs/$CONFIG/MY_SRC/usrdef_istate.F90`. This has been done already during compilation. 

Go to the experiment folder ```cd /RUN_DIRECTORIES/EXP_unforced_constTS```

Verify that the boundary condition in ```namelist_cfg``` is false

    vi namelist_cfg
    ln_bdy=.false.


Run the experiment from ```SCRIPTS``` folder

    . ./run_unforced_constTS.sh

NB the ``run_unforced_constTS.sh`` script assumes you can submit jobs to the ``n01-CHAMFER`` ARCHER2 account. Edit ``submit.slurm`` accordingly.

Be efficient with HPC resource: see [notes on processor decomposition](https://github.com/JMMP-Group/SEVERN-SWOT/wiki/notes-on-processor-decomposition)

**Make tidal boundaries** 

We make the open ocean boundary conditions using the PyNEMO tool. Tidal boundary files contains tidal harmonics, that are used by NEMO to generate tidal elevation on-the-fly. In this workflow we use the [FES2014](http://www.aviso.altimetry.fr/en/data/products/auxiliary-products/global-tide-fes.html) tidal products.

Even for a test simulation with frozen boundaries, you need a coordinates.bdy.nc file (generated here) to tell NEMO where the frozen boundaries are.

Workflow:

1) Install PyNEMO on ARCHER 2:
instructions
[here](https://github.com/JMMP-Group/SEVERN-SWOT/wiki/Notes-setting-up-PyNEMO-on-ARCHER2#notes-setting-up-pynemo-on-archer2)

2) Create a mask file

The mask variable takes values (-1 mask, 1 wet/active domain, 0 land). Need to
only mask a single point around the edge since the rimwidth is considered to be
part of the active domain.

PyNEMO looks for the interface between -1 and 1 to generate boundary forcings. Get a
template from domain_cfg.nc and then modify as desired around the boundary.

Make the entire boundary "land=0", except for the wet bits along the southern boundary
which are "mask=-1"::

```
  cd /work/n01/n01/$USER/UK500/BUILD_CFG/DOMAIN/
  module load nco
  rm -f bdy_mask.nc tmp[12].nc
  ncks -v top_level domain_cfg_$REPO.nc tmp1.nc
  ncrename -h -v top_level,mask tmp1.nc tmp2.nc
  ncwa -a t tmp2.nc bdy_mask.nc
  rm -f tmp[12].nc
```
Then in python edit the boundary values only

``conda activate pynemo``

``
python
``
Then


Create a bdy_msk
```
import netCDF4
import numpy as np
dset = netCDF4.Dataset('bdy_mask.nc','a')
[ny,nx] = np.shape(dset.variables['mask'][:])
for i in range(ny):
  if dset.variables['mask'][i,1] == 1:
    dset.variables['mask'][i,0] = -1
  else:
    dset.variables['mask'][i,0] = 0

for i in range(nx):
  if dset.variables['mask'][1,i] == 1:
    dset.variables['mask'][0,i] = -1
  else:
    dset.variables['mask'][0,i] = 0

for i in range(ny):
  if dset.variables['mask'][i,nx-2] == 1:
    dset.variables['mask'][i,nx-1] = -1
  else:
    dset.variables['mask'][i,nx-1] = 0

for i in range(nx):
  if dset.variables['mask'][ny-2,i] == 1:
    dset.variables['mask'][ny-1,i] = -1
  else:
    dset.variables['mask'][ny-1,i] = 0

dset.close()
exit()
```
