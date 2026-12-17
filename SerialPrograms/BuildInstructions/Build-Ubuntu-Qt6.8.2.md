# How to Build (Qt 6.8.2) - Ubuntu 24.04

Note that our Ubuntu setup does not work. The video display flickers to the point of being unusable.

## Build Tools:

Install the following packages:

```
sudo apt install build-essential cmake ninja-build git pkg-config
sudo apt install libgl-dev libopencv-dev libsystemd-dev libpulse0 libasound2t64
```

Why each library is needed:

- `libgl-dev`: Qt's GUI module needs OpenGL. Without it, CMake fails with `WrapOpenGL could not be found`.
- `libopencv-dev`: OpenCV, used for all image recognition.
- `libsystemd-dev`: the program always links against `libsystemd` on Linux (for the bundled sdbus-c++). Without it, the final link fails.
- `libpulse0`: Qt Multimedia links against PulseAudio. Without it, the final link fails with `undefined reference to pa_...`.
- `libasound2t64`: the bundled Discord Social SDK links against ALSA. Without it, the final link fails with `undefined reference to snd_...`.

Ubuntu Desktop usually has `libpulse0` and `libasound2t64` installed already. They are listed for minimal and server installs.

Optional packages:

```
sudo apt install libxcb-cursor0
```

`libxcb-cursor0` is not needed to build. Qt needs it to open a window on an X11 session, or if you run the program with `QT_QPA_PLATFORM=xcb`. On a Wayland session, Qt uses its Wayland plugin, which does not need it.

```
sudo apt install libtesseract-dev libleptonica-dev
```

Tesseract OCR is enabled only when both of these are found. Without them, CMake silently builds without Tesseract.

### Discord integration (optional)

The program's Discord bot integration uses D++ (libdpp), which must be exactly version 10.1.6. Install it from the package in this repo, from the root of `Arduino-Source`:

```
sudo apt install ./3rdPartyBinaries/libdpp-10.1.6-linux-x64.deb
```

Without it, CMake silently builds without Discord integration. When it is found, CMake prints `Compiling with DPP integration enabled`.

### ccache (optional)

ccache caches compiled files, so that rebuilding a file whose contents and compile flags have not changed is almost instant. It does not speed up a first build, and it does not help when you edit a header: every file that includes it still recompiles. It helps when files are rebuilt with the same contents: switching branches and back, a clean rebuild, or building several worktrees of this repo, which share one cache.

```
sudo apt install ccache
```

Then add `-DPA_USE_CCACHE=ON` when configuring CMake. It needs ccache 4.8 or newer (Ubuntu 24.04 has 4.9.1). Do not also pass `-DCMAKE_CXX_COMPILER_LAUNCHER=ccache`: CMake stops with an error if you use both.

ONNX Runtime does not need to be installed: CMake downloads it at configure time.


## Install SDL 3

Install SDL 3.2 or newer with its development headers and CMake package. If available in your distribution, use `sudo apt install libsdl3-dev` (Ubuntu 25.04 or newer; Ubuntu 24.04 does not package SDL 3); otherwise follow the [SDL installation instructions](https://wiki.libsdl.org/SDL3/Installation).

SDL support is disabled by default. Enable it with `-DPA_SDL=ON` when configuring CMake.

## Install Qt 6.8.2:

CI builds with Qt 6.10.2. Any Qt 6 version from 6.8.2 onward should work on Linux.

1. Download the online installer from here: https://www.qt.io/download-qt-installer
2. Select custom install settings.
3. Select the following options: 
    - Qt 6.8.2
        - Desktop (gcc 64-bit)
        - Sources
        - Additional Libraries
            - Qt Image Formats
            - Qt Multimedia
            - Qt Serial Port
        - Qt Debug Information Files   

The screenshots below are from the Windows installer. On Ubuntu, select `Desktop` instead of `MSVC 2022 64-bit`.

![](Images/Windows-Install-Qt6.7.3-Custom.png)
![](Images/Windows-Install-Qt6.8.2-Components.png)

## Setup:

1. Clone this repo.

CMake clones the [Packages Repo](https://github.com/PokemonAutomation/Packages) into `Arduino-Source/Packages` at configure time if it is missing, and copies its `Resources` folder next to the built program. You do not need to copy anything by hand.

### Build with Qt Creator:

2. Open Qt Creator.
3. Click on `File` -> `Open File or Project`.
4. Navigate to `SerialPrograms` and select `CMakeLists.txt`.
5. Enable parallel build: Build & Run -> Build Steps -> Build -> Details -> CMake arguments: `-j16` (the # of cores you have)
6. At the bottom left corner, click on the little monitor and select `Release with Debug Information`.
7. Still in the bottom left corner, click the upper green arrow to compile and launch the program.

### Or build from the command line:

Replace `~/Qt/6.8.2/gcc_64` with the path of your Qt install. Add `-DPA_SDL=ON` if you installed SDL 3, and `-DPA_USE_CCACHE=ON` if you installed ccache.

```
cd Arduino-Source/SerialPrograms
mkdir bin
cd bin
cmake .. -G Ninja -DQT_MAJOR:STRING=6 -DCMAKE_PREFIX_PATH=~/Qt/6.8.2/gcc_64 -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build . --parallel
./SerialPrograms
```

<hr>

**Discord Server:** 


[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)

