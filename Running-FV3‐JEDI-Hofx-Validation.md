Hofx validation is done to compare FV3-JEDI observation operators against the expected GSI results.
## Currently supported platforms
* NOAA RDHPCS Hera
* NOAA RDHPCS Orion
## Currently supported dycores
* FV3
## Clone and build GSI
```
git clone --recursive-submodules https://github.com/NOAA-EMC/GSI.git
cd GSI/ush
./build.sh
```
## Clone and build HDASApp
Follow the instrcution at https://github.com/NOAA-EMC/HDASApp/wiki/Clone-and-Build-HDASApp

## Run the setup_experiment script to get the FV3-JEDI and GSI test data and run scripts
```
HDASApp/hafs-test/scripts
bash setup_experiment.sh # Make sure to edit USER INPUT block first
```
