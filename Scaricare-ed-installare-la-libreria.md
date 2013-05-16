**[Home](Home IT) > [Scaricare ed installare la libreria](Scaricare ed installare la libreria)** [(English)](Download and install)

- [Prerequisiti](#prerequisiti)
- [Ottenere l'ultimo rilascio](#ottenere-l-ultimo-rilascio)
- [Compilare la libreria con CMake](#compilare-la-libreria-con-cmake)
- [Installare la libreria](#installare-la-libreria)
- [Compilare gli esempi](#compilare-gli-esempi)

## <a name="prerequisiti"/> Prerequisiti
Per compilare ed installare la libreria Rpi-hw sulla tua Raspberry Pi avrai bisogno di alcune dipendenze:

- **g++** (4.7 o superiore, o il tuo compilatore C++11 preferito)
- **cmake** (2.6 o superiore)
- **FreeType 2** - per usare i font standard (opzionale)
- **GraphicsMagick++** - per gestire diversi formati di immagine (opzionale)
- **doxygen** (solo se hai intenzione di generare una copia locale della documentazione)

Su Raspbian (o Debian) puoi utilizzare `apt` per installare tutte le dipendenze in una volta sola:
```text
$ sudo apt-get install g++-4.7 cmake libfreetype6-dev libgraphicsmagick++1-dev doxygen
```

Quindi imposta la versione di default di `g++`:
```text
$ sudo rm /usr/bin/g++
$ sudo ln -s /usr/bin/g++-4.7 /usr/bin/g++
```

## <a name="ottenere-l-ultimo-rilascio"/> Ottenere l'ultimo rilascio
Per ottenere gli ultimi sorgenti della libreria, puoi semplicemente clonare il suo repository git eseguendo un:
```text
$ git clone https://github.com/Wicker25/Rpi-hw
```
Altrimenti, puoi scaricarli sotto forma di archivio compresso ed estrarli usando i seguenti comandi:
```text
$ wget https://github.com/Wicker25/Rpi-hw/archive/master.tar.gz -O rpi-hw.tar.gz
$ tar -zxvf rpi-hw.tar.gz
```

## <a name="compilare-la-libreria-con-cmake"/> Compilare la libreria con CMake
Una volta scaricati il codice sorgente della libreria e le sue dipendenze è possibile procedere con la compilazione. Per prima cosa, spostati all'interno della cartella che contiene i sorgenti:
```text
$ cd Rpi-hw*
```
Quindi lancia `cmake` per generare i file necessari alla compilazione:
```text
$ cmake . -DCMAKE_INSTALL_PREFIX=/usr
```
Se il numero di revisione della Raspberry Pi non viene automaticamente riconosciuto, puoi specificarlo manualmente aggiungendo la direttiva `RPI_REVISION` agli argomenti di CMake. Per esempio:
```text
$ cmake . -DCMAKE_INSTALL_PREFIX=/usr -DRPI_REVISION=0x1234
```
In modo simile, puoi decidere di compilare la libreria senza il supporto di *FreeType* o *GraphicsImage++*, attraverso le direttive `USE_FREETYPE` e `USE_MAGICK`. Per esempio:
```text
$ cmake . -DCMAKE_INSTALL_PREFIX=/usr -DUSE_FREETYPE=OFF -DUSE_MAGICK=ON 
```
Adesso puoi compilare l'intera libreria lanciando:
```text
$ make
```
Puoi inoltre generare una copia della documentazione attraverso `doxygen` con il comando:
```text
$ make doc
```

## <a name="installare-la-libreria"/> Installare la libreria
A questo punto è possibile installare la libreria sul tuo sistema operativo, eseguendo il comando:
```text
$ sudo make install
```
Se stai utilizzando un sistema operativo basato su Debian, incluso Raspbian, potresti pensare di utilizzare `checkinstall` al posto di `make install` per costruire ed installare un nuovo pacchetto Debian della libreria.

## <a name="compilare-gli-esempi"/> Compilare gli esempi
I sorgenti di Rpi-hw includono alcuni esempi che mostrano come la libreria funziona. Puoi compilarli in una sola volta eseguendo i seguenti comandi:
```text
$ cd examples
$ cmake .
$ make
```