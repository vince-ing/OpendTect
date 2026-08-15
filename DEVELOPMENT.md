# OpendTect Development Environment

Platform: Windows x64

Compiler:
Visual Studio 18 2026 / MSVC

Qt:
C:\Qt\6.11.1\msvc2022_64

vcpkg:
C:\Users\Parad\Documents\vcpkg

vcpkg triplet:
x64-windows

CMake:
4.3.1-msvc1

Build directory:
build/

Main executable:
build/bin/win64/Release/od_main.exe

Configure:
cmake -S . -B build ...

Build:
cmake --build build --config Release

Run:
.\build\bin\win64\Release\od_main.exe