#Install Spin Wave Genie#
##Software Prerequisites##

Spin Wave Genie links to on a number of software packages and libraries. On OS X, these can be install with homebrew. They are already installed on the SNS Remote Analysis Cluster. 

Required to compile:
* [CMake](http://www.cmake.org/) 2.8.12 or later
* C++11 Compiler (GCC 4.4+, AppleClang) 
* [boost](http://www.boost.org/) 
* [Eigen ](http://eigen.tuxfamily.org/index.php?title=Main_Page) 

For parallel builds
* [Threading Building Blocks](https://www.threadingbuildingblocks.org/)

For fitting
* [NLopt](http://ab-initio.mit.edu/wiki/index.php/NLopt)

Developer Documentation
* [Doxygen](http://www.stack.nl/~dimitri/doxygen/) 1.6.1 or later

##Installing Prerequisites on OS X With Homebrew##
Spin Wave Genie depends on several software packages and libraries which must installed before it can be compiled. The instructions below use [homebrew](http://brew.sh/) to greatly simplify installing and managing these dependencies.

This page assumes that you have a standard terminal window open. Commands to run in the terminal will be indicated as below:
```    
1 $ echo hello
2 hello
```
$ indicates a shell prompt. As demonstrated above, if you type echo hello world, then you should see the same output obtained above on the next line: hello world

1. Install XCode with Command Line Tools: Click on this link to Xcode on the Mac App Store, then click on “View in Mac App Store.” The “App Store” app on your Mac will launch and take you the Xcode page. Click on the “Free” button, then click on “Install App.” Once the installation is complete, go to your Applications folder, double-click on Xcode and accept the license agreement. Install Command Line Tools either through the Mac App Store or from the command line.
```
1 $ xcode-select --install
```
2. Confirm the installation was successful by typing the following in a terminal window.
```
1 $ clang++ -v
2 Apple LLVM version 5.1 (clang-503.0.40) (based on LLVM 3.4svn)
3 Target: x86_64-apple-darwin12.5.0
4 Thread model: posix
```
3. Install Homebrew: Homebrew is a package manager for OS X. It will manage all libraries Spin Wave Genie depends on. Start by executing the following line
```
1 $ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
and follow the on-screen instructions. Lastly, we need to tap the keg homebrew/science
```
1 $ brew tap homebrew/science
```
4. Use homebrew to install the following formulas
```
1 $ brew install cmake
2 $ brew install graphviz
3 $ brew install doxygen
4 $ brew install eigen
5 $ brew install nlopt
6 $ brew install boost --c++11
7 $ brew install tbb --c++11
```
##Installing Prerequisites on Linux##

Using your distribution's package manager, install the following 
* required: g++, boost, git, cmake, boost, eigen. 
* optional: TBB, Nlopt and doxygen.

These dependencies are already installed on cncs2.sns.gov and the SNS analysis cluster. They can be rolled out to other analysis computers.

##Compile Spin Wave Genie##

Now that all of the prerequisite software is installed, you are ready to compile Spin Wave Genie.

1. Get the source: You can get the source code for Spin Wave Genie by cloning the git repository.

To clone the respository, type
$ git clone https://github.com/SpinWaveGenie/SpinWaveGenie.git

2. Compile and install Spin Wave Genie

*  with autotools:

Make is one of the most widespread build systems and included with most unix-based operating systems.
```
$ cd spin_wave_genie
$ mkdir build
$ cd build
$ cmake ..
$ make -j N
$ make install
```
where N is the number of cores to use for the compilation.

optional: install library in /usr/local
```
$ make install
```

* with ninja:

Ninja is another build system born out of the Chromium browser project. Its distinguishing goal is to be fast and builds are always run in parallel.
```
$ cd spin_wave_genie
$ mkdir build
$ cd build
$ cmake -G Ninja ..
$ ninja
$ ninja install
```
* Creating an XCode project:

Software development is often more efficient within an integrated development environment (IDE) such as XCode.
```
$ cd spin_wave_genie
$ mkdir build
$ cd build
$ cmake -G Xcode ..
open spin_wave_genie.xcodeproj
```