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