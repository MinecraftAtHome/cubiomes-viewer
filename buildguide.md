# Cubiomes Viewer Build Instructions

Use Qt 6 to build the current development branch, as the release workflows
do. You will also need Git, CMake, and a C/C++ toolchain with C++17 support.
CMake builds the Cubiomes submodule as part of the qmake build.

## Install Qt 6 and the build tools

### Debian or Ubuntu

```sh
sudo apt install build-essential cmake git qt6-base-dev qmake6 qt6-base-dev-tools
```

### Fedora

```sh
sudo dnf install gcc gcc-c++ make cmake git qt6-qtbase-devel
```

### Qt Online Installer

Use the [Qt Online Installer](https://www.qt.io/download-qt-installer) to install a
Qt 6 desktop kit that matches your compiler. On Windows use the MinGW kit and
its matching MinGW toolchain. Install CMake separately if it is not already
available.

The [Windows](.github/workflows/windows-release.yaml) and
[macOS](.github/workflows/macos-release.yaml) release workflows show the Qt
versions and toolchains currently used on those platforms.

## Clone and build

Clone with submodules. Both Cubiomes and Lua are included as submodules.

```sh
git clone --recurse-submodules https://github.com/MinecraftAtHome/cubiomes-viewer.git
cd cubiomes-viewer
```

If you already cloned the project without submodules, run
`git submodule update --init --recursive` from the repository root.

To build in Qt Creator, open `cubiomes-viewer.pro` and select a Qt 6 kit.

On Linux, run the following from the repository root:

```sh
mkdir -p build
cd build
qmake6 ..
make
```

If your Qt installation provides `qmake` instead of `qmake6`, run
`qmake -v` first and make sure it reports Qt 6. If it reports another
version, use the executable in your Qt 6 kit's `bin` directory.

On Windows, use the Qt 6 MinGW kit from a terminal with both Qt and MinGW on
`PATH`, and use `mingw32-make` instead of `make`. See the Windows release
workflow for the CMake generator and compiler settings.

The older static Qt 5 build recipe does not apply to Qt 6. If you need to
build Qt itself, see the [Qt 6 build-from-source guide](https://doc.qt.io/qt-6/build-sources.html).
