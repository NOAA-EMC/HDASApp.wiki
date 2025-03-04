# Clone
Checkout the HDASApp

```git clone --recurse-submodules https://github.com/NOAA-EMC/HDASApp.git```

# Update submodule
The HDASApp includes many JEDI components through submodules. As each of the JEDI components evolves fast, the HDASApp may not point ot the latest commit hash. Thus it is recommend to update the submodule before after clone the HDASApp. 
```
cd HDASApp
git submodule update --init --remote
```

# Build
```
cd HDASApp
./build.sh
```
Run `./build.sh -h` to learn more about command line options supported by build.sh