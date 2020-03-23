The process of building for Linux changes between each release of the Unreal Engine. This is written for compiling with 4.17, which is the currently supported version for Holodeck.

For full reference, view these two articles:
* [Building Unreal Engine from Source](https://docs.unrealengine.com/latest/INT/Programming/Development/BuildingUnrealEngine/)
* [Compiling for Linux](https://wiki.unrealengine.com/Compiling_For_Linux)

# Prerequisites
* You will need to be subscribed to EpicGames on git to build the Unreal Engine from source. [See here.](https://www.unrealengine.com/en-US/ue4-on-github)
* Microsoft Visual Studio 2015
* Your git client needs to enable long paths. If not, you may run into an error checking out engine version 4.17. I solved this by running git bash as administrator and running `git config --system core.longpaths true` before I tried to clone the Unreal Engine.

# Building for Linux - 4.17
* [Get the latest version of the Linux Toolchain](http://cdn.unrealengine.com/CrossToolchain_Linux/v9_clang-4.0.0-centos7.zip)
* Add an environment variable for the toolchain (Control Panel->System->Advanced system settings->Advanced->Environment variables) named `LINUX_MULTIARCH_ROOT`. The value should be the path to the clang v8 directory containing the multiple linux architecture directories (for example one being `x86_64-unknown-linux-gnu` and another `arm-unknown-linux-gnueabihf`) which you downloaded in the previous step.
* CD to where you want to place this version of the Unreal Engine, then clone: \
`git clone -b 4.17 https://github.com/EpicGames/UnrealEngine` \
NOTE: You will want to clone this somewhere close to the root directory, or you will run into path length issues. For example: C:\Unreal\
* When it is downloaded cd into the directory that you cloned the engine into. Then run `./Setup.bat` followed by `./GenerateProjectFiles.bat`
* After those scripts are finished, navigate to this directory in windows explorer, and open UE4.sln. In the solution explorer on the right, right click UE4 and click build. If it builds, you're all set!
* To use this version with your project, go to the directory of your project, right click on Holodeck.uproject, and click Switch Unreal Engine version. Then navigate to the directory of your recent build.
* When all is done, in the Unreal Editor simply go to File->Package To->Linux.