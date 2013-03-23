**[Home](Home) > [Getting Started](Getting Started)**

- [Introduction](#introduction)
- [Requirements](#requirements)
- [Get the latest release](#get-the-latest-release)
- [Building with CMake](#building-with-cmake)
- [Installing the library](#installing-the-library)
- [Building the examples](#building-the-examples)
- [References](#references)

## <a name="introduction"/> Introduction

## <a name="requirements"/> Requirements
- **gcc** (or your favorite C++ compiler)
- **cmake** (2.6 or higher)
- **doxygen** (only if you want to build the documentation locally)

On Raspbian, you can install all dependencies at once using `apt`:
```text
$ sudo apt-get install g++ cmake doxygen
```

## <a name="get-the-latest-release"/> Get the latest release
To get the latest source of Rpi-hw library, you can easily clone its git repository:
```text
$ git clone https://github.com/Wicker25/Rpi-hw
```
Otherwise, you can download it as a compressed archive and extract it with these commands:
```text
$ wget https://github.com/Wicker25/Rpi-hw/archive/master.tar.gz -O rpi-hw.tar.gz
$ tar -zxvf rpi-hw.tar.gz
```

## <a name="building-with-cmake"/> Building with CMake
First of all, move into the source directory:
```text
$ cd Rpi-hw*
```
Then, compile the library using `cmake`:
```text
$ cmake . -DCMAKE_INSTALL_PREFIX=/usr
$ make
```
You can also build the documentation of the library by running `doxygen`:
```text
$ make doc
```
## <a name="installing-the-library"/> Installing the library
```text
$ sudo make install
```

## <a name="building-the-examples"/> Building the examples
```text
$ cd examples
$ cmake .
$ make
```

## <a name="references"/> References

(Work in progress..)