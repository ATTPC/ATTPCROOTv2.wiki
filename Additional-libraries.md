We are introducing support for the Point Clouds Library (PCL - http://pointclouds.org/) in ATTPCROOTv2. Several additional packages will be needed in order to compile and run this new version. The ATTPCROOTv2 folder contains a 
script folder which can be used to download and build each package from the source. 

Pre-requisites for installation: boost, cmake, (ccmake for pcl recommended).

* The _minimal_ install consists of flann, eigen and pcl. 
* The _full_ installation (with visualization) requires also Qt4/5 and VTK (these are explained at the bottom of this page). 

I recommend to follow the minimal install. 
Follow the instructions below for flann (don't forget to delete static libraries as explained in PCL section) and eigen. 
For PLC, I recommend to install ccmake (cmake curses interface) to disable the optional libraries. To install ccmake you can do **sudo apt-get install cmake-curses-gui** or **sudo dnf install ccmake**. Once you install flann and eigen following the instructions below just proceed manually (as explained below) for PCL but instead of typing the cmake command from the build folder, just type **ccmake ../** (from build). You will see the menu (with several pages that can be navigated with scroll down) where you can disable/enable the cmake options. To build PCL without Qt and VTk just disable (OFF):  BUILD_surface (page 2), WITH_QT and WITH_VTK (page 5). Alternatively, you can just use the command line procedure with -D (for example -DWITH_QT=OFF) for all of them as explained below, if you do not want to install ccmake.


* **Flann** library (Fast Library for Approximate Nearest Neighbors)

  Download the tar from http://www.cs.ubc.ca/research/flann/
  
  Unpack it and create build folder inside flann folder. Go to the build folder and cmake ../ and then make and make  

install.

* **Eigen3** (mplate library for linear algebra: matrices, vectors, numerical solvers, and related algorithms)
  
  http://eigen.tuxfamily.org/index.php?title=Main_Page Exactly same procedure as Flann.


**IMPORTANT**: PCL MUST be link with the dynamic version of FLANN (libflann_cpp.so). The easiest way is to delete the static libraries if they are not needed (libflann_cpp_s.a). This is similiar to the OpenCV implementation of FLANN.

In addition, **boost** libraries are needed to compile pcl. With a previous installation of ATTCROOT we just run the config.sh script on the build folder. For a fresh installation, one can run the same script on the FairRoot installation folder or install boost manually (with yum, apt-get, dnf, brew...). For the latter, just try to chose the latest version and be cautious which boost library will the ATTPCROOT cmake will find (it is always better to use the same version to compile PCL and ATTCROOT).

* **PCL** ()
 
  Download source code from https://github.com/PointCloudLibrary/pcl/releases

  tar xvfj pcl-pcl-1.7.2.tar.gz

  cd pcl-pcl-1.7.2 && mkdir build && cd build

  cmake .. (or ccmake ..)  (Note: Support for visulization must be enabled here though not mandatory)

  cmake -DCMAKE_BUILD_TYPE=Release ..

  make -j2

  sudo make -j2 install   


-----------------------------------------------------------------------------------


For the _full_ install, just follow the instructions below:
* VTK (http://www.vtk.org/Wiki/VTK/Configure_and_Build) with QT:

  cd ~  

  mkdir qt-4.8.6-build && cd qt-4.8.6-build

  wget http://download.qt-project.org/official_releases/qt/4.8/4.8.6/qt-everywhere-opensource-src-4.8.6.tar.gz

  tar xzf qt-everywhere-opensource-src-4.8.6.tar.gz
  
   cd qt-everywhere-opensource-src-4.8.6

   ./configure # go through the dialogue 

   make -j<# of cores>
    
   sudo make install
  
   cd ~

   git clone git://vtk.org/VTK.git

   cd VTK

   mkdir build

   cmake -DQT_QMAKE_EXECUTABLE:PATH=/path/to/qt-4.8.6-build/qt-everywhere-opensource-src-4.8.6/bin/qmake \
      -DVTK_Group_Qt:BOOL=ON \
      -DBUILD_SHARED_LIBRARIES:BOOL=ON \
      /path/to/VTK

    make -j<# of cores>

     sudo make install

