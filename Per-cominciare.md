**[Home](Home IT) > [Per cominciare](Per cominciare)**

(Work in progress..)

- [Il connettore GPIO della Raspberry Pi](#il-connettore-gpio-della-raspberry-pi)
- [Creare il tuo primo programma](#creare-il-tuo-primo-programma)
- [Costruire il tuo progetto Rpi-hw con CMake](#costruire-il-tuo-progetto-rpi-hw-con-cmake)

## <a name="il-connettore-gpio-della-raspberry-pi"/> Il connettore GPIO della Raspberry Pi
I pin GPIO disponibili sulla Raspberry Pi sono i seguenti:

[![Raspberry Pi's GPIOs](http://www.hackyourmind.org/img/gpio_pins_preview.png)](http://www.hackyourmind.org/img/gpio_pins.png)

Puoi trovare maggiori informazioni sul connettore GPIO della Raspberry Pi sul wiki a [http://elinux.org](http://elinux.org/RPi_Low-level_peripherals).

## <a name="creare-il-tuo-primo-programma"/> Creare il tuo primo programma
Il programma seguente è un esempio di "Hello world": un semplice programma per far lampeggiare un LED. Quest'ultimo controlla il LED attraverso il GPIO #11 usando la classe `rpihw::gpio`, la più semplice interfaccia al connettore GPIO.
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

    // Set the output pin to the led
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
Per compilare questo esempio (o qualsiasi altro programma che usa la libreria), eseguiamo semplicemente:
```text
$ g++ `pkg-config --libs --cflags rpi-hw` <SOURCE> -o <TARGET>
```
Ovviamente è necessario rimpiazzare `<SOURCE>` e `<TARGET>` con il percorso al file sorgente e il nome dell'eseguibile che vuoi costruire.

## <a name="costruire-il-tuo-progetto-rpi-hw-con-cmake"/> Costruire il tuo progetto Rpi-hw con CMake
Un approccio migliore per gestire grossi progetti è usare [CMake](http://www.cmake.org/). Per questo motivo, la libreria Rpi-hw fornisce il proprio modulo CMake per includere le librerie nel tuo progetto. Ecco un esempio di `CMakeLists.txt`:

```cmake
# Configurazione di CMake

# Imposto la minima versione di cmake richiesta per questo progetto
cmake_minimum_required( VERSION 2.6 )

# Cerco la libreria Rpi-hw sul sistema operativo
find_package( RpiHw )

# Controllo se la libreria è stata trovata
if ( RpiHw_FOUND )

    # Imposto il percorso ai file headers
    include_directories( ${RpiHw_INCLUDE_DIRS} )

    # Compilo il progetto
    add_executable( <TARGET> ${CMAKE_SOURCE_DIR}/<SOURCE> )

    # Collego la libreria al progetto
    target_link_libraries( <TARGET> ${RpiHw_LIBRARIES} )

endif()
```
Anche in questo caso, è necessario sostituire `<SOURCE>` e `<TARGET>` con il percorso al file sorgente e il nome dell'eseguibile che si vuole costruire.