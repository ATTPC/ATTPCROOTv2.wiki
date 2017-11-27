FAIRROOT contains the base classes used by ATTPCROOT. The package is develop at GSI and allows the user to create simple detector geometries and analysis and simulation flows. First of all one needs to clone the latest FAIRROOT repository:

* cd ~/fair_install (Where FairSoft is installed)
* git clone https://github.com/FairRootGroup/FairRoot.git
* cd FairRoot
* git tag (This will list the tags of this repository then you should choose the latest one)
* git checkout -b v-15.07a v-15.07a (This is the last version at this moment)
* mkdir build
* cd build
* cmake -DCMAKE_INSTALL_PREFIX=~/fair_install/FairRootInst_v15.07a -DCMAKE_CXX_COMPILER=(compiler used for FairSoft) -DCMAKE_C_COMPILER=(...) ../ (You can change the name of the installation path) 
* make -j
* make install

This should install the libraries and binaries in the folder specified in the cmake command. After the installation is done, you have to export the path variable for FAIRROOT:


* export FAIRROOTPATH=~/fair_install/FairRootInst_v15.07a
