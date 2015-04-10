##Installing SpinWaveGenie on OS X
The instructions below use [homebrew](http://brew.sh/) to install SpinWaveGenie and its dependencies.

This page assumes that you have a standard terminal window open. Commands to run in the terminal will be indicated as below:
```    
1 $ echo hello
2 hello
```
$ indicates a shell prompt. As demonstrated above, if you type `echo hello world`, then you should see the same output obtained above on the next line: `hello world`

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
and follow the on-screen instructions. Lastly, we need to tap the keg spinwavegenie/spinwavegenie
```
1 $ brew tap spinwavegenie/spinwavegenie
```
4. Use homebrew to install the following formula (`--HEAD` is required until we tag the 0.1.0 release)
```
1 $ brew install --HEAD spinwavegenie
```
# Linux

RPM installation instructions coming soon!