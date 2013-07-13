**[Home](Home IT) > [Per cominciare](Per cominciare)** [(English)](Getting Started)

- [Il connettore GPIO della Raspberry Pi](#il-connettore-gpio-della-raspberry-pi)
- [Creare il tuo primo programma](#creare-il-tuo-primo-programma)
- [Costruire il tuo progetto Rpi-hw con CMake](#costruire-il-tuo-progetto-rpi-hw-con-cmake)

## <a name="il-connettore-gpio-della-raspberry-pi"/> Il connettore GPIO della Raspberry Pi
Il connettore GPIO della Raspberry Pi offre ben 17 pin di I/O: 

[![Raspberry Pi's GPIOs](http://www.hackyourmind.org/img/gpio_pins_preview.png)](http://www.hackyourmind.org/img/gpio_pins.png)

Puoi trovare maggiori informazioni sull'hardware della Raspberry Pi sul wiki a [http://elinux.org](http://elinux.org/RPi_Low-level_peripherals).

## <a name="creare-il-tuo-primo-programma"/> Creare il tuo primo programma
Il codice seguente è un semplice "Hello world", un programma che consente di far lampeggiare un LED collegato ad un GPIO della scheda. Il LED è collegato al GPIO #11 e viene controllato attraverso la classe [**rpihw::gpio**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm), l'interfaccia più semplice con cui poter accedere al connettore GPIO.
```cpp
// Includo alcuni header 
#include <rpi-hw.hpp>
#include <rpi-hw/time.hpp>
#include <rpi-hw/gpio.hpp>

// Uso il namespace di Rpi-hw
using namespace rpihw;

int
main( int argc, char *args[] ) {

    // Interfaccia del controller GPIO
    gpio io;

    // Imposto il GPIO di uscita diretto al LED
    io.setup( 11, gpio::OUTPUT );

    // Ciclo principale
    for ( ;; ) {

        // Lo accendo
        io.write( 11, gpio::HIGH );

        // Aspetto un po' di tempo
        time::sleep(1);

        // Lo spengo
        io.write( 11, gpio::LOW );

        // Aspetto un po' di tempo
        time::sleep(1);
    }

    return 0;
}
```
Per compilare questo esempio (o qualsiasi altro programma che utilizza la libreria), esegui semplicemente:
```text
$ g++ `pkg-config --libs --cflags rpi-hw` <SOURCE> -o <TARGET>
```
Ovviamente è necessario rimpiazzare `<SOURCE>` e `<TARGET>` con il percorso al file sorgente ed il nome dell'eseguibile che si vuole costruire.

A questo punto puoi lanciare l'eseguibile appena creato, assicurandoti che esso abbia i permessi necessari per accedere a `/dev/mem`:
```text
$ sudo ./esempio
```

## <a name="costruire-il-tuo-progetto-rpi-hw-con-cmake"/> Costruire il tuo progetto Rpi-hw con CMake
Una migliore strategia per compilare grossi progetti è quella che prevede l'utilizzo di [CMake](http://www.cmake.org/). Per questo motivo, Rpi-hw fornisce un proprio modulo CMake per includere la libreria all'interno del tuo progetto. Ecco un esempio di `CMakeLists.txt`:

```cmake
# Configurazione di CMake

# Imposto la minima versione di cmake richiesta per questo progetto
cmake_minimum_required( VERSION 2.6 )

# Cerco la libreria Rpi-hw sul sistema operativo
find_package( RpiHw )

# Controllo se la libreria è stata trovata
if ( RpiHw_FOUND )

    # Imposto il percorso ai file header
    include_directories( ${RpiHw_INCLUDE_DIRS} )

    # Compilo il progetto
    add_executable( <TARGET> ${CMAKE_SOURCE_DIR}/<SOURCE> )

    # Collego la libreria al progetto
    target_link_libraries( <TARGET> ${RpiHw_LIBRARIES} )

endif()
```
Anche in questo caso è necessario sostituire `<SOURCE>` e `<TARGET>` con il percorso al file sorgente ed il nome dell'eseguibile che si vuole costruire.