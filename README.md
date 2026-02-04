qt5-cmake-msys2-hello-world
===================

A Simple Qt5 Program Built with CMake 3.8.2

## Introduction

Using MSYS2 ([MINGW64 environment](https://www.msys2.org/docs/environments/))

- [MSYS2](https://www.msys2.org/)
- [Qt and MSYS2](https://wiki.qt.io/MSYS2)
- [Build Qt5 Applications with CMake in MSYS2: A Complete Guide](https://tech-champion.com/programming/cpp/build-qt5-applications-with-cmake-in-msys2-a-complete-guide/)

## Dependencies

Install the requisite packages

``` bash
pacman -S mingw-w64-x86_64-toolchain \
    mingw-w64-x86_64-cmake \
    mingw-w64-x86_64-qt5-base \
    mingw-w64-x86_64-qt5-tools
```

## Building

``` bash
mkdir build
cd build
cmake .. -G "MSYS Makefiles"
make -j4
```

On CMakeLists.txt update, remain in the 'build' directory and execute:

``` Bash
rm -rf *
cmake .. -G "MSYS Makefiles"
make -j4
```

## See Also

- [Qt-CMake-HelloWorld](https://github.com/jasondegraw/Qt-CMake-HelloWorld)
