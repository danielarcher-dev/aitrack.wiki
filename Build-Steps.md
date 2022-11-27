# Development environment

You might be able to build with other versions and platforms, but this is my build environment.

* Visual Studio 2022 (at least). Or MSBuild tools for C++.
* Qt framework: AITrack has been developed using version 5.9.9 and also tested with the most recent version at the moment (5.15), so it should work with the latest one.
* cmake: For setting up the project/dependencies.

# Setting up the project
Clone this repo: git clone --recurse-submodules https://github.com/AIRLegend/aitrack

Cd into the directory: cd aitracker.

Download and unpack dependencies: cmake .

Open Camera.sln with Visual Studio (or build it with msbuild Camera.sln).

Copy the models/ dir to the same location as Client.exe.

Copy the necessary .dlls to the executable directory (libusb.dll, onnxruntime.dll, opencv_world430.dll). And then you can run windeployqt <.exe path> to let Qt auto-copy the remaining .dlls.

You should be good to go!