# This page is out of date. Please refer to the readme and FairSoft's own documentation

FAIRROOT contains the base classes used by ATTPCROOT. The package is developed at GSI and allows the user to create simple detector geometries and analysis and simulation flows. First of all one needs to clone the latest FAIRROOT repository:

```bash
cd ~/fair_install (Where FairSoft is installed)
git clone https://github.com/FairRootGroup/FairRoot.git
cd FairRoot
git tag      # optional command, you can check older versions with
             # git reset --hard tagname
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=~/fair_install/FairRoot_Inst 
      -DCMAKE_CXX_COMPILER=(FairSoft compiler) 
      -DCMAKE_C_COMPILER=(FairSoft compiler) ../
make -j(number of cores)
make install
```

This should install the libraries and binaries in the folder specified in the cmake command. After the installation is done, you have to export the path variable for FAIRROOT:


```c++
export FAIRROOTPATH=~/fair_install/FairRoot_Inst
```
