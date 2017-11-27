The installation of the ATTPCROOT framework is rather straightforward. Currently, ATTPCROOT only supports ROOT6 so be sure you install it when installing FairSoft:

```bash
cd ~/fair_install
git clone -b develop https://github.com/ATTPC/ATTPCROOTv2.git
cd ATTPCROOTv2
mkdir build
cd build
cmake ../
make -j(number of cores)
```

This should install the libraries and the headers. Then you need to load the environmental variables for ATTPCROOT:

`source config.sh` (In the build folder)

One can actually add this to its bash script file to automatize the process.

After this process you should be able to start using the macros of ATTPCROOT for analysis and simulation.