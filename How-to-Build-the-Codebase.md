# Notice

Currently, all functions of OpenSense comes with a single Windows application. To successfully run OpenSense, all the dependency requirements need to be satisfied.

We are modularizing OpenSense (under [`dev`](https://github.com/intelligent-human-perception-laboratory/OpenSense/tree/dev) branch), so that:
+ Users can install only functions they need
+ OpenSense can be run either as an application or a library
+ New modules can be added easily
+ Multi-platform can be supported

# Environment

+ Windows 10 x64
+ CUDA support (for OpenPose component)

# Prerequisites

+ Visual Studio 2019
    + .NET desktop development (Workload)
    + Desktop development with C++ (Workload)
    + .NET Framework 4.8 targeting pack (Individual Component)
    + MSVC v141 - VS 2017 C++ x64/x86 build tools (Individual Component)
    + Windows 10 SDK (10.0.17763.0) (Individual Component)
+ [Kinect for Windows SDK 2.0](https://www.microsoft.com/en-us/download/details.aspx?id=44561)
+ [GitHub Desktop](https://desktop.github.com/) (optional)

# Clone

Please clone this repository with [GitHub Desktop](https://desktop.github.com/), or a git client with Git Large File Storage ([Git LFS](https://git-lfs.github.com/)) extension installed.

If you clone this repository by downloading a zip file, some files will be replaced by placeholder files, which may lead to build failure.
If you clone by a git client without Git LFS extension, the clone process will report an error.

Click `Initialize Git LFS` if this window pops out.
[[images/github desktop git lfs.png]]

# Build

Open the file `OpenSense.sln` with Visual Studio.

You may see security warnings like this. 
[[images/visual studio security warning.png]]

If a retarget dialog is shown, select `No Upgrade` for all.
[[images/visual studio retarget project.png]].

Select project `OpenSense` and set it to be the startup project (by right click on it and click `Set as Startup Project`).

Then you can build the solution.

# Run

Once you successfully build OpenSense, you may run it.

You need to install Kinect SDK, if you see a runtime error like this.
[[images/kinect sdk not installed.png]]
