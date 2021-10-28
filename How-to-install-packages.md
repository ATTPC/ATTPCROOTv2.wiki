In order to use this framework, here are the dependent packages needed before you can install ATTPCROOT:

1. [FairSoft](https://github.com/ATTPC/ATTPCROOTv2/wiki/FairSoft)
2. [FairRoot](https://github.com/ATTPC/ATTPCROOTv2/wiki/FairRoot)
3. eigen, flann, PCL [libraries](https://github.com/ATTPC/ATTPCROOTv2/wiki/Additional-libraries)

Once all those packages are installed, you can go to the ATTPCROOT installation page.

As of September 2018, the ATTPCROOTv2 code has been compiled with the following versions:
- FairSoft may18, jun19p1
- FairRoot 17.10, 18.4.0
- boost 1.67.0,1.68.0
- CMake 3.12.0, 3.13.0 
- flann 1.9.1,
- eigen 3.3.3, 
- pcl 1.8.0,
- hdf5 1.10.2, 1.12.0

Operating systems tested:
- Mac OS X 10.13 (High Sierra) & clang 10.0
- Ubuntu 16.04.2 & 18.04
- Debian GNU/Linux 8.11 & gcc 6.4.1
- Centos 8 with gcc 8.1 (for FairSoft jun19p1 and FairRoot v18.4.0)
- openSUSE Leap 15.3 (FairSoft jun19p3 and FairRoot v18.4.0)


If you are working in a server where the environment might change often, consider using CMake provided in FairSoft to make sure everything is compiled with the same versions.
