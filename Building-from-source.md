## Required dependencies

### CMake and Ninja

CMake &geq; 3.22 is required. On Ubuntu/Fedora, simply install the `cmake` package.

Ninja is recommended but not required. On Ubuntu/Fedora, you can install the `ninja-build` package.

### Installing vcpkg

To install vcpkg, `cd` to the desired installation path and clone the vcpkg repository:

```
git clone https://github.com/microsoft/vcpkg.git
```

Then, run the bootstrap script:

```
cd vcpkg
./bootstrap-vcpkg.sh
```

### Installing Qt

You can either use the [official installer](https://doc.qt.io/qt-6/get-and-install-qt.html) (you must create a Qt account) or download the required packages.
On Ubuntu, these are:

```
sudo apt install qttools5-dev-tools qtbase5-dev libqt6svg*
```

On Fedora:

```
sudo dnf install qt6-qtbase-devel qt6-qttools-static qt6-qtsvg-devel
```

## Building

CMake &geq; 3.22 is required. 
To compile in release mode, `cd` to where you cloned Shardine and run:

```
cmake . -G ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake
```

Substitute `/path/to/vcpkg` to your vcpkg installation path.

If you don't have Ninja installed, remove the `-G ninja` argument and CMake will use Make by default (you will need to run `make` afterwards).