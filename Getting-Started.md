**[Home](Home) > [Getting Started](Getting Started)**

- [Introduction](#introduction)
- [Requirements](#requirements)
- [Get the latest release](#get-the-latest-release)
- [Building with CMake](#building-with-cmake)
- [Install the library](#install-the-library)
- [How to use Rpi-hw](#how-to-use-rpi-hw)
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
To get the latest source of Rpi-hw library, you can just clone its git repository:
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
$ cd Rpi-hw-*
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
## <a name="install-the-library"/> Install the library
```text
$ sudo make install
```

## <a name="how-to-use-rpi-hw"/> How to use Rpi-hw

## <a name="references"/> References

(Work in progress..)