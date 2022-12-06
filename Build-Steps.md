# Development environment

You might be able to build with other versions and platforms, but this is my build environment.

* Visual Studio 2019 (at least). Or MSBuild tools for C++.
* Qt framework: AITrack has been developed using version 5.9.9 and also tested with the most recent version at the moment (5.15), so it should work with the latest one. ([might also want the qt-vsaddin<>.vsix](https://download.qt.io/development_releases/vsaddin/2.8.0/))

* cmake: For setting up the project/dependencies.

### These dependencies within cmake are
* https://github.com/microsoft/onnxruntime/releases/download/v1.4.0/onnxruntime-win-x64-1.4.0.zip
* https://github.com/inspirit/PS3EYEDriver.git
* https://github.com/opencv/opencv/releases/download/4.6.0/opencv-4.6.0-vc14_vc15.exe
* https://github.com/libusb/libusb/releases/download/v1.0.23/libusb-1.0.23.7z

# Setting up the project
1. Clone this repo: git clone --recurse-submodules https://github.com/AIRLegend/aitrack

1. Cd into the directory: cd aitrack.

1. Download and unpack dependencies: cmake .

1. 

1. Open Camera.sln with Visual Studio (or build it with msbuild Camera.sln).

1. Copy the models/ dir to the same location as Client.exe.


1. Copy the necessary .dlls to the executable directory (libusb.dll, onnxruntime.dll, opencv_world430.dll). And then you can run windeployqt <.exe path> to let Qt auto-copy the remaining .dlls.

1. You should be good to go!