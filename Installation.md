
# Installation

> 🚧 **Note:** Cross-platform support (Windows, macOS) and binary builds are planned! See Roadmap.md for details.

Follow these steps to install Graphite on Linux:

## Prerequisites
- CMake
- g++ (C++17 or newer)
- Git
- OpenGL libraries

## Steps
1. Clone the repository (with submodules):
	```bash
	git clone --recursive https://github.com/daynlight/Graphite.git
	cd Graphite
	```
2. Create and enter the build directory:
	```bash
	mkdir -p build
	cd build
	```
3. Configure the project:
	```bash
	cmake ..
	```
4. Build Graphite:
	```bash
	cmake --build . --config Release
	```
5. Install Graphite:
	```bash
	sudo cmake --install build/ --config Release
	```

## Running Graphite
Run the application with:
```bash
Graphite <flags> <path>
```
Use flags like `-h`, `-i`, `-s`, `-v` for help, init, sandbox, and verbose modes.

## Troubleshooting
See `Troubleshooting.md` for common issues and solutions.
