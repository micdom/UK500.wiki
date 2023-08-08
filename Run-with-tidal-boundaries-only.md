
In this page we describe how to run a tide-only NEMO run. We make the open ocean boundary conditions using the PyNEMO tool. Tidal boundary files contains tidal harmonics, that are used by NEMO to generate tidal elevation on-the-fly. In this workflow we use the [FES2014](http://www.aviso.altimetry.fr/en/data/products/auxiliary-products/global-tide-fes.html) tidal products.

Even for a test simulation with frozen boundaries, you need a coordinates.bdy.nc file (generated here) to tell NEMO where the frozen boundaries are.

Workflow:

### 1) Install PyNEMO on ARCHER 2:
instructions
[here](https://github.com/JMMP-Group/SEVERN-SWOT/wiki/Notes-setting-up-PyNEMO-on-ARCHER2#notes-setting-up-pynemo-on-archer2)

### 2) Create a mask file

PyNEMO wants the boundaries and deeper/unwanted areas with -1 (ocean is 1, land is 0, boundaries are -1).
 Need to
only mask a single point around the edge since the rimwidth is considered to be
part of the active domain.

PyNEMO looks for the interface between -1 and 1 to generate boundary forcings. Get a
template from domain_cfg.nc and then modify as desired around the boundary.


```
  cd /work/n01/n01/$USER/UK500/BUILD_CFG/DOMAIN/
  module load nco
  rm -f bdy_mask.nc tmp[123].nc
  ncks -v bottom_level domain_cfg_UK500.nc tmp1.nc
  #ncks -v top_level domain_cfg_UK500_noWAD.nc tmp1.nc
  #ncrename -h -v top_level,mask tmp1.nc bdy_mask.nc
  ncrename -h -v bottom_level,mask tmp1.nc tmp2.nc
  ncap2 -s 'where(mask>0) mask=1' tmp2.nc tmp3.nc  
  ncwa -a t tmp3.nc bdy_mask.nc
  rm -f tmp[123].nc
```

To run with irregular boundaries NEMO needs a mask at runtime (specified in the namelist_cfg). NEMO strictly wants the variable in the mask to be called bdy_msk (rename it if it is not the case). Ocean is 1 and land and deeper/unwanted parts of the domain are both set to 0. In the `$DOMAIN` folder:

`ncrename -v mask,bdy_msk bdy_mask.nc nemo_mask.nc`


For PyNEMO, in python edit the boundary values only

``conda activate pynemo``

``
python
``
Then


Create  `bdy_mask.nc`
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

For the masking of the deeper/unwantes areas. Transfer the `bdy_mask.nc` back to the livljobs server. 

I've used MATLAB to modify `bdy_mask.nc` to mask the deeper/unwanted areas with -1. Then transfer back into $DOMAIN.


### 4) Prepare PyNEMO files


The ``namelist*.bdy`` drives PyNEMO and has input files which point to the data sources `sn_src_hgr`, `sn_src_zgr`, `sn_src_msk`. These source files are the parent files for the (non-harmonic) time varying boundaries. Even if only tides are being generated these need to be specified and real because their presence is checked before running the tide bit of code.

In this case study, we use the Atlantic - European North West Shelf - Ocean Physics Analysis and Forecast data at 1.5 km resolution for the open boundaries. Variables needed and downloadable from [CMEMS AMM15](https://data.marine.copernicus.eu/product/NORTHWESTSHELF_ANALYSIS_FORECAST_PHY_004_013/description) are currents, salinity, temperature and sea surface height. How to build the required coordinates and mask file is described [here](https://github.com/JMMP-Group/SEVERN-SWOT/wiki/Notes-on-CMEMS-data-for-open-boundaries). 

For NOC users, in `/work/n01/n01/micdom/CMEMS_AMM15` there are `CMEMS_subdomain_coordinates.nc` and `CMEMS_subdomain_mask.nc`, copy or link them:  

```
cd /work/n01/n01/$USER/UK500/BUILD_CFG/OPEN_BOUNDARIES
ln -s /work/n01/n01/micdom/CMEMS_AMM15/CMEMS_subdomain_coordinates.nc CMEMS_subdomain_coordinates.nc
ln -s /work/n01/n01/micdom/CMEMS_AMM15/CMEMS_subdomain_mask.nc CMEMS_subdomain_mask.nc
ln -s ../DOMAIN/domain_cfg_SEVERN-SWOT.nc domain_cfg.nc
ln -s ../DOMAIN/bathy_meter.nc bathy_meter.nc
```



Modify ```namelist_FES2014.bdy``` so that it points to the correct files:

```
   sn_src_hgr = './CMEMS_subdomain_coordinates.nc'  !  parent /grid/
   sn_src_zgr = './inputs_src_zgr.ncml'   !  parent
   sn_dst_hgr = './domain_cfg.nc'     ! child
   sn_dst_zgr = './inputs_dst.ncml' ! rename output variables
   sn_src_msk = './CMEMS_subdomain_mask.nc' ! NOT NEEDED FOR TIDES       ! parent
   sn_bathy   = './bathy_meter.nc'  !       ! child


!------------------------------------------------------------------------------
!  I/O
!------------------------------------------------------------------------------
   sn_src_dir      = './CMEMS.ncml' ! src_files/'
```


The ``ncml`` files remap some variable names in the source and destination files (edit/check the paths are correct).
For NOC Users, the `CMEMS.ncml` points to data located in `/work/n01/n01/micdom/CMEMS_AMM15`, access to the folder is needed even if for a tide-only run those files are not used and the date and time specified in the namelist are dummy values.

To generate tidal boundaries select `ln_tide        = .true.` and uncomment the constituents to be used:

```
!------------------------------------------------------------------------------
!  unstructured open boundaries
!------------------------------------------------------------------------------
    ln_coords_file = .true.               !  =T : produce bdy coordinates files
    cn_coords_file = 'coordinates.bdy.nc' !  name of bdy coordinates files
                                          !  (if ln_coords_file=.TRUE.)
    ln_mask_file   = .true.              !  =T : read mask from file
    cn_mask_file   = '../DOMAIN/bdy_mask.nc'            !  name of mask file
                                          !  (if ln_mask_file=.TRUE.)
    ln_dyn2d       = .false.              !  boundary conditions for
                                          !  barotropic fields
    ln_dyn3d       = .false.              !  boundary conditions for
                                          !  baroclinic velocities
    ln_tra         = .false.               !  boundary conditions for T and S
    ln_ice         = .false.              !  ice boundary condition
    nn_rimwidth    = 9                    !  width of the relaxation zone

!------------------------------------------------------------------------------
!  unstructured open boundaries tidal parameters
!------------------------------------------------------------------------------
    ln_tide        = .true.              !  =T : produce bdy tidal conditions
    sn_tide_model  = 'FES2014'            !  Name of tidal model (FES2014|TPXO7p2)
    clname(1)='SA'
    clname(2)='SSA'
    clname(3)='MM'
    clname(4)='MF'
    clname(5)='MTM'
    clname(6)='MSF'
    clname(7)='MSQM'
    clname(8)='K1'
    clname(9)='O1'
    clname(10)='Q1'
    clname(11)='P1'
    clname(12)='S1'
    clname(13)='J1'
    clname(14)='M2'
    clname(15)='N2'
    clname(16)='S2'
    clname(17)='K2'
    clname(18)='L2'
    clname(19)='T2'
    clname(20)='R2'
    clname(21)='MU2'
    clname(22)='NU2'
    clname(23)='2N2'
    clname(24)='MKS2'
    clname(25)='LA2'
    clname(26)='EPS2'
    clname(27)='M3'
    clname(28)='M4'
    clname(29)='M6'
    clname(30)='M8'
    clname(31)='N4'
    clname(32)='S4'
    clname(33)='MN4'
    clname(34)='MS4'
    ln_trans       = .true.                !  interpolate transport rather than velocities
```
For NOC users FES2014 data are stored in `/work/n01/n01/shared/jelt/FES2014/` or are obtainable from [AVISO](http://www.aviso.altimetry.fr/en/data/products/auxiliary-products/global-tide-fes.html).

```
------------------------------------------------------------------------------
!  Time information
!------------------------------------------------------------------------------
    nn_year_000     = 2019        !  year start
    nn_year_end     = 2019        !  year end
    nn_month_000    = 08          !  month start (default = 1 is years>1)
    nn_month_end    = 08       !  month end (default = 12 is years>1)
    sn_dst_calendar = 'gregorian' !  output calendar format
    nn_base_year    = 1970        !  base year for time counter
    ! TPXO file locations
        sn_tide_grid   = ''
        sn_tide_h      = ''
        sn_tide_u      = ''
    ! location of FES data
        sn_tide_fes      = '/work/n01/n01/shared/jelt/FES2014/'    ! SYMBOLIC LINK
```

### 4) Run PyNEMO

```
conda activate pynemo
mkdir OUTPUT
pynemo -s namelist_FES14.bdy
```

This creates files in `OUTPUT`.

If the number of constituents to be created is more than two, is advisable to run PyNEMO as a job, using a slurm script like this `submitpynemo.slurm`
:
```
#!/bin/bash
#SBATCH --job-name=pynemo
#SBATCH --time=00:10:00
#SBATCH --nodes=1
#SBATCH --ntasks=3
#SBATCH --account=n01-CHAMFER
#SBATCH --partition=serial
#SBATCH --qos=serial

source ~/.bashrc
conda activate pynemo
cd /work/n01/n01/$USER/UK500/BUILD_CFG/OPEN_BOUNDARIES/
pynemo -s namelist_FES14.bdy
~                                  
```
to run it:
`sbatch submitpynemo.slurm`



### 5) Make sure any output is where it is supposed to end up

Rename and move files (names are not quite what will be expected `*grid_[UVT].nc`)

```
for var in  2N2 EPS2 J1 K1 K2 L2 LA2 M2 M3 M4 M6 M8 MF MKS2 MM MN4 MS4 MSF MSQM MTM MU2 N2 N4 NU2 O1 P1 Q1 R2 S1 S2 S4 SA SSA T2
#M2 S2 O1 K1 K2 N2 L2 NU2 M4 MS4 Q1 P1 S1 2N2 MU2 #edit the the constituents
do
 echo $var
        mv 'OUTPUT/UK500_FES14_bdytide_FES2014_'$var'_grd_U.nc' 'OUTPUT/UK500_FES14_bdytide_'$var'_grid_U.nc'
        mv 'OUTPUT/UK500_FES14_bdytide_FES2014_'$var'_grd_V.nc' 'OUTPUT/UK500_FES14_bdytide_'$var'_grid_V.nc'
        mv 'OUTPUT/UK500_FES14_bdytide_FES2014_'$var'_grd_Z.nc' 'OUTPUT/UK500_FES14_bdytide_'$var'_grid_T.nc'


done

mkdir /work/n01/n01/$USER/UK500/INPUTS/TIDES/
cp OUTPUT/UK500_FES14_bdy* /work/n01/n01/$USER/UK500/INPUTS/TIDES/.
cp OUTPUT/coordinates.bdy.nc /work/n01/n01/$USER/UK500/INPUTS/OBC/.
```


### 6) Run tide only
* Go in the `RUN_DIRECTORIES/EXP_barotropicTide` and modify start date & duration of the run and tidal constituents in `namelist_cfg`

```
   nn_it000    =  1 !   first time step
   nn_itend    =  8640 !   last  time step
   nn_date0    =  20000101   
```

```
!-----------------------------------------------------------------------
&nam_tide      !   tide parameters                                      (default: OFF)
!-----------------------------------------------------------------------
   ln_tide     = .true.    ! Activate tides
      ln_tide_pot   = .true.                !  use tidal potential forcing
   ln_tide_ramp  = .true.               !  Use linear ramp for tides at startup
   rdttideramp   =   3.                 !  ramp duration in days
   dn_love_number = 0.69 !
    clname(1)='SA'
    clname(10)='Q1'
    clname(11)='P1'
    clname(12)='S1'
    clname(13)='J1'
    clname(14)='M2'
    clname(15)='N2'
    clname(16)='S2'
    clname(17)='K2'
    clname(18)='L2'
    clname(19)='T2'
    clname(2)='SSA'
    clname(20)='R2'
    clname(21)='MU2'
    clname(22)='NU2'
    clname(23)='2N2'
    clname(24)='MKS2'
    clname(25)='LA2'
    clname(26)='EPS2'
    clname(27)='M3'
    clname(28)='M4'
    clname(29)='M6'
    clname(3)='MM'
    clname(30)='M8'
    clname(31)='N4'
    clname(32)='S4'
    clname(33)='MN4'
    clname(34)='MS4'
    clname(4)='MF'
    clname(5)='MTM'
    clname(6)='MSF'
    clname(7)='MSQM'
    clname(8)='K1'
    clname(9)='O1'
```

* Go in the `SCRIPTS` folder

* First set paths if not already done `. ./make_paths.sh`

* then run `. ./run_barotropicTide.sh`

* if running with irregular boundaries check the `namelist_cfg` has:

```
    ln_mask_file   = .true.                 !  =T : read mask from file
    cn_mask_file   = 'nemo_mask.nc'                      !  name of mask file (if ln_mask_file=.TRUE.)
```

If running with wetting & drying (read [here](https://github.com/JMMP-Group/SEVERN-SWOT/wiki/13.-Setting-up-wetting-&-drying) first): 
* Go in the `RUN_DIRECTORIES/EXP_barotropicTide_WAD` and modify the `namelist_cfg` as above 
* To run go in `SCRIPTS`
```
. ./run_barotropicTide_WAD.sh
```