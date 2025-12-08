
# Installation

> 🚧 **Note:** Cross-platform support (Windows, macOS) and binary builds are planned! See Roadmap.md for details.

Follow these steps to install Graphite on Linux:

## Prerequisites
- CMake
- g++ (C++17 or newer)
- Git
- OpenGL libraries

## Steps
```bash
git clone --recursive https://github.com/daynlight/Graphite.git
cd Graphite

mkdir -p build
cd build
cmake ..
cmake --build . --config Release
cd ..

cd bin/
sudo ./GraphiteInstaller

cd ../..
```

## Running Graphite
Run the application with:
```bash
Graphite <flags> <path>
```
Use flags like `-h`, `-i`, `-s`, `-v` for help, init, sandbox, and verbose modes.

## Troubleshooting
See `Troubleshooting.md` for common issues and solutions.
