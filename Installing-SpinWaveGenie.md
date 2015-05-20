#Install SpinWaveGenie#
##Software Prerequisites##

SpinWaveGenie links to on a number of software packages and libraries. On OS X, these can be install with homebrew. On linux, these can be installed with your distribution's package manager. For Windows, some software must be downloaded and installed, and third party libraries are provided a separate repository.  

Required to compile:
* [CMake](http://www.cmake.org/) 2.8.12 or later (3.0+ recommended)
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
SpinWaveGenie depends on several software packages and libraries which must installed before it can be compiled. The instructions below use [homebrew](http://brew.sh/) to greatly simplify installing and managing these dependencies.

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
* required: g++, boost, git, cmake, eigen. 
* optional: TBB, Nlopt and doxygen.

These dependencies are already installed on cncs2.sns.gov and the SNS analysis cluster. They can be rolled out to other analysis computers.

##Installing Prerequisites on Windows##

Download and install Visual Studio 2013 Community Edition from [here](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)

Download and install cmake from [here](http://www.cmake.org/download/)

Download and install git from [here](https://msysgit.github.io/)

Clone the ThirdPartyVC120 repository to c:\projects\ThirdPartyVC120
* Use Git GUI or 
* Using git bash type the following
```
1 $ cd /
2 $ mkdir projects
3 $ cd projects
4 $ git clone https://github.com/SpinWaveGenie/ThirdPartyVC120.git
```

##Compile SpinWaveGenie##

Now that all of the prerequisite software is installed, you are ready to compile Spin Wave Genie.

1. Get the source: You can get the source code for Spin Wave Genie by cloning the git repository.

To clone the repository, type
```
1 $ git clone https://github.com/SpinWaveGenie/SpinWaveGenie.git
```
2. Compile and install Spin Wave Genie

*  with autotools on Linux & OS X:

Make is one of the most widespread build systems and included with most unix-based operating systems.
```
1 $ cd SpinWaveGenie
2 $ mkdir build
3 $ cd build
4 $ cmake ..
5 $ make -j N
```
where N is the number of cores to use for the compilation.

optional: install library in CMAKE_INSTALL_PREFIX, which by default is /usr/local.
```
1 $ make install
```

* with ninja on OSX & Linux:

Ninja is another build system born out of the Chromium browser project. Its distinguishing goal is to be fast and builds are always run in parallel.
```
1 $ cd SpinWaveGenie
2 $ mkdir build
3 $ cd build
4 $ cmake -G Ninja ..
5 $ ninja
```
optional: install library in CMAKE_INSTALL_PREFIX, which by default is /usr/local.
```
1 $ ninja install
```
* Creating an XCode project:

Software development is often more efficient within an integrated development environment (IDE) such as XCode.
```
1 $ cd SpinWaveGenie
2 $ mkdir build
3 $ cd build
4 $ cmake -G Xcode ..
open spin_wave_genie.xcodeproj
```

With MS Visual Studio on Windows

From the command line (cmd.exe) type the following
```
1 $ cd SpinWaveGenie
2 $ mkdir build
3 $ cd build
4 $ cmake -C ../.appveyor.cmake ..
```
One can also setup the visual studio project from the CMake gui by typing in the location of the source code, where to build the binaries and iteratively pressing "Configure" and editing entries. After you are satisfied with all enteries, press "Generate".

To build from the command line type
```
1 $ cmake --build . -- cmd: cmake --build . -- /p:Configuration=BUILDTYPE /m:N
```
Alternatively, open the solution file spin_wave_genie.sln in Visual Studio.

where BUILDTYPE is Release,RelWithDebInfo,Debug and N is the number of cores to use for compilation.


##Build options##

Here is a list of all the build options that may be changed by CMake. To changes these settings, go to your build directory and run
```
$ ccmake .
```
After changing an option, press c to configure then press g to generate. The makefile/IDE project is now updated with the newly selected options.

* BUILD_TESTING - Enables the compilation of unit tests
* USE_THREADS - Use Threading Building Blocks to spread tasks over multiple CPU cores for better performance
* CMAKE_BUILD_TYPE - sets the build type (case sensitive)
    * Debug - Compiles debug information into the library and executables. Enables asserts to check for programming mistakes. Spin Wave Genie will run very slow in Debug mode, but problems may be easier to identify.
    * RelWithDebInfo - Compiles with optimizations and debug symbols. Useful for profiling benchmarks.
    * Release - All compiler optimizations are enabled and asserts are removed..
* ENABLE_DOXYGEN - enables the generation of detailed user and developer documentation (Defaults off)

