**[Home](Home) > [Getting Started](Getting Started)** [(Italiano)](Per cominciare)

- [Raspberry Pi's GPIO connector](#raspberry-pis-gpio-connector)
- [Creating your first program](#creating-your-first-program)
- [Building your Rpi-hw project with CMake](#building-your-rpi-hw-project-with-cmake)

## <a name="raspberry-pis-gpio-connector"/> Raspberry Pi's GPIO connector
The GPIO pins available on the Raspberry Pi are the following:

[![Raspberry Pi's GPIOs](http://www.hackyourmind.org/img/gpio_pins_preview.png)](http://www.hackyourmind.org/img/gpio_pins.png)

You can find more information about Raspberry Pi's GPIO connector on wiki at [http://elinux.org](http://elinux.org/RPi_Low-level_peripherals).

## <a name="creating-your-first-program"/> Creating your first program
The below program is an "Hello world" example: a simple software to blink a LED. It controls the LED through the GPIO #11 using the class [**rpihw::gpio**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm), the simplest interface to the GPIO connector.
```cpp
// Include some header files
#include <rpi-hw.hpp>
#include <rpi-hw/time.hpp>
#include <rpi-hw/gpio.hpp>

// Use Rpi-hw namespace
using namespace rpihw;

int
main( int argc, char *args[] ) {

    // GPIO controller interface
    gpio io;

    // Set the output GPIO to the LED
    io.setup( 11, gpio::OUTPUT );

    // Main loop
    for ( ;; ) {

        // Turn it on
        io.write( 11, gpio::HIGH );

        // Wait some time
        time::sleep(1);

        // Turn it off
        io.write( 11, gpio::LOW );

        // Wait some time
        time::sleep(1);
    }

    return 0;
}
```
To compile this example (or any other programs using the library), simply run the following command:
```text
$ g++ `pkg-config --libs --cflags rpi-hw` <SOURCE> -o <TARGET>
```
Obviously you have to replace `<SOURCE>` and `<TARGET>` with the path to the source file and the name of the executable you want to build.

Now, you can run the created executable, 
A questo punto puoi eseguire il programma appena compilato, making sure that it has permissions to access `/dev/mem`:
```text
$ sudo ./esempio
```

## <a name="building-your-rpi-hw-project-with-cmake"/> Building your Rpi-hw project with CMake
A best approach to building large projects is using [CMake](http://www.cmake.org/). For this reason, Rpi-hw provides its own CMake module to include the library into your project. Here's an example of `CMakeLists.txt`:

```cmake
# CMake's configuration

# Set the minimum required version of CMake for this project
cmake_minimum_required( VERSION 2.6 )

# Find Rpi-hw library on the operating system
find_package( RpiHw )

# Check if the library was found
if ( RpiHw_FOUND )

    # Set the path to the header files
    include_directories( ${RpiHw_INCLUDE_DIRS} )

    # Compile the project
    add_executable( <TARGET> ${CMAKE_SOURCE_DIR}/<SOURCE> )

    # Link the library to the project
    target_link_libraries( <TARGET> ${RpiHw_LIBRARIES} )

endif()
```
Also in this case, you have to replace `<SOURCE>` and `<TARGET>` with the path to the source file and the name of the executable you want to build. 