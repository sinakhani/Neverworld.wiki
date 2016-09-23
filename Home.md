Welcome to the Neverland wiki!

## To generate Makefile and compile FMS

```bash
cd build/
. gen-makefile-FMS
. comp-FMS
```

## To generate Makefile and compile MOM6

```bash
cd build/
. gen-makefile-MOM6
. comp-MOM6
```

## Notes for running in the directory Experiment_NL 

```
unlimit -s unlimited
module unload intel intelmpi
module load netcdf-fortran
module load intelmpi/5.0+intel-15.0
mpirun -n 16 ../build/Midway-intel/ocean_only/repro/MOM6
```

## To run interactive jobs on Midway

```sinteractive --partition=sandyb --nodes=4 --exclusive --constraint=ib --time=05:00:00
```

## To run interactive jobs on Midway

```to get back to the original branch that includes Neverland configuration on Midway, do the followings:
cd /src/MOM6
git checkout skhani/Neverland
```