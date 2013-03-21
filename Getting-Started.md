[Home](Home) > [Getting Started](Getting Started)

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Get the latest release](#get-the-latest-release)
- [Building with CMake](#building-with-cmake)
- [How to use Rpi-hw](#how-to-use-rpi-hw)
- [References](#references)

## <a name="introduction"/> Introduction

## <a name="prerequisites"/> Prerequisites
- **cmake** 2.6 or higher.
- **doxygen** (required only if you want to build the documentation locally).

## <a name="get-the-latest-release"/> Get the latest release
```sh
git clone https://github.com/Wicker25/Rpi-hw
```
```sh
wget https://github.com/Wicker25/Rpi-hw/archive/master.tar.gz -O rpi-hw.tar.gz
tar -zxvf rpi-hw.tar.gz
cd Rpi-hw-*
```

## <a name="building-with-cmake"/> Building with CMake
```sh
cd Rpi-hw
cmake . -DCMAKE_INSTALL_PREFIX=/usr
make
make install
```

## <a name="how-to-use-rpi-hw"/> How to use Rpi-hw

## <a name="references"/> References

(Work in progress..)