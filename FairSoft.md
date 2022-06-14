# This page is out of date. Please refer to the readme and FairSoft's own documentation


FairSoft is a software package that includes the external software to compile and run FairRoot and FairSoft. The package can be installed through git either in any Linux distro (succesfully tested in Fedora/Red Hat, Scientific Linux, Ubuntu/Debian and MacOs Yosemite and Mavericks. In order to avoid permission problems, it is better to install it in any folder below the home directory. Here is the link to the github account of FairSoft: https://github.com/FairRootGroup/FairSoft and a link the official webpage and forums: https://fairroot.gsi.de.

# **Pre-Requisites**
There are several libraries needed to install FairSoft (detailed explanation in DEPENDENCIES txt file on FairSoft repository).
First one should have installed:
  - boost
  - CMake

Then other packages are needed that depend on the OS and are detailed below.

## MacOS

- Mac OS X 10.8 and earlier

     Xcode developer package (for make, g++, gcc, ld, libX11, etc.)
     X11User (for the X11 server)
     gfortran 

- Mac OS X 10.9 (Mavericks) and 10.10 (Yosemite)

     Xcode from AppStore (after installing, run "sudo xcode-select --install" from a Terminal)
     XQuartz version 2.7.5 and later
     gfortran version 4.9 only
      Note: It will be mandatory to install dpkg library through macports or brew (Install macports and then sudo port install dpkg). The procedure using brew is explained in the next section.

- Mac OS X 10.11 (El Capitan) and newer 

In El Capitan other packages are needed. The easiest way is to install them with brew:

`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Then:
```C++
brew install gcc cmake autoconf automake libtool openssl pkg-config
ln -s /usr/local/opt/openssl/include/openssl /usr/include
```

El Capitan OS includes a System Integrity protection that prevents users to write in the /usr folder. If you have problems with this feature to install the packages, disable it rebooting the computer pressind CMD+R and open a terminal to type `csrutil disable`
Then, reboot computer.



## Linux

Refer to this link depending on your OS https://github.com/FairRootGroup/FairSoft/blob/master/DEPENDENCIES 
   
   For example, for FEDORA21 users:

      yum install cmake gcc gcc-c++ gcc-gfortran make patch sed \
      
      libX11-devel libXft-devel libXpm-devel libXext-devel \
      
      libXmu-devel mesa-libGLU-devel mesa-libGL-devel ncurses-devel \
      
      curl bzip2 libbz2-dev gzip unzip tar expat-devel \
      
      subversion git flex bison imake redhat-lsb-core \
      
      python-devel libxml2-devel wget openssl-devel curl-devel \
     
      automake autoconf libtool

# **FairSoft Installation**

After installing these packages one has to create a folder in the home directory and pull FairSoft from github.

It is recommended to check on their website which OS systems the new release has been tested with, it is hard to install FairSoft with an untested OS, so be sure to take the correct release for your OS.

(Optional: check for new patches and tags with git tag)

```C++
cd ~
mkdir fair_install (for example)
cd fair_install
git clone https://github.com/FairRootGroup/FairSoft fairsoft.source 
cd fairsoft.source
./configure.sh
```

Then, answer the questions depending on your OS:

1.- Which compiler you want to use to compile the external packages?
* **1) GCC (Linux, and older versions of Mac OSX)**
* 2) Intel Compiler (Linux)
* 3) CC (Solaris)
* 4) Portland Compiler
* **5) Clang (Mac OSX)**
* 6) Quit

2.- Do you want to compile the external packages with or without debug
 information or with optimization?
* 1) No Debug Info
* **2) Debug Info**
* 3) Optimize
* 4) Quit

3.- Would you like to install ROOT 6 instead of ROOT 5? 
Choosing 'Yes' will build ROOT 6 for testing purposes
The default option is 'No' which builds the well tested ROOT 5 package.

**ATTENTION**: this question doesn't appear anymore in the newest versions of FairSoft as it is automatically installing a ROOT6 version in the packages.

*  **1) Yes**
* 2) No (Currently testing it)
* 3) Quit

4.- Would you like to install Simulation engines and event generators?
*  **1) Yes**
*    2) No
*    3) Quit

5.-  Would you like to install the additionally available data files
 for the Geant4 package?
 To do so you either need an internet conection (Internet) or you
 have to provide the files in the transport subdirectory (Directory).
* 1) Don't install
* **2) Internet**
* 3) Directory
* 4) Quit

6.- Would you like to install the python bindings for ROOT and Geant4 (only if simulation engines are installed)
* **1) Yes**
* 2) No
* 3) Quit

 Please define a directory for the installation of the external packages.
 An installation in the source directory is not possible any longer.
 Please enter the full path of the installation directory

* path: ~/fair_install/FairSoft_Inst  (You should put the destination here)

7.- Is /home/ayyadlim/fair_install/FairSoft_Inst the correct path?
* 1) No
* **2) Yes**
* 3) Quit

I got an error since libcurl was not installed (In Fedora **sudo yum -y install curl-devel**)

# **Bash Script Configuration**

Then, the installations starts downloading and installing every package. Once this is done one has to export the SIMPATH variable, and the ROOTSYS variable (you can put all this in a function in your bash script, if you have another ROOT or GEANT4 version to avoid for conflicts):

```C++
export SIMPATH=~/fair_install/FairSoft_Inst

export ROOTSYS=~/fair_install/FairSoft_Inst
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ROOTSYS/lib
export PATH=$PATH:$ROOTSYS/bin
```
 

