**[Home](Home) > [Download and install](Download and install)**

- [Prerequisiti](#prerequisiti)
- [Ottenere l'ultimo rilascio](#ottenere-l-ultimo-rilascio)
- [Compilare la libreria con CMake](#compilare-la-libreria-con-cmake)
- [Installare la libreria](#installare-la-libreria)
- [Compilare gli esempi](#compilare-gli-esempi)

## <a name="prerequisiti"/> Prerequisiti
Per compilare ed installare la libreria Rpi-hw hai bisogno di alcune dipendenze:

- **gcc** (o il tuo compilatore C++ preferito)
- **cmake** (2.6 o superiore)
- **doxygen** (solo se hai intenzione di generare la documentazione localmente)
- **UTF8-CPP** - per usare le stringhe UTF-8 (inclusa all'interno della libreria)
- **FreeType 2** - per supportare i font standard (opzionale)
- **GraphicsMagick++** - per gestire diversi formati di immagine (opzionale)

Su Raspbian (o Debian) puoi utilizzare `apt` per installare tutte le dipendenze in una volta:
```text
$ sudo apt-get install g++ cmake doxygen libfreetype6-dev libgraphicsmagick++1-dev
```

## <a name="ottenere-l-ultimo-rilascio"/> Ottenere l'ultimo rilascio
Per ottenere gli ultimi sorgenti della libreria Rpi-hw, puoi semplicemente clonare il suo repository git:
```text
$ git clone https://github.com/Wicker25/Rpi-hw
```
Altrimenti, puoi scaricarli sotto forma di archivio compresso ed estrarli usando i seguenti comandi:
```text
$ wget https://github.com/Wicker25/Rpi-hw/archive/master.tar.gz -O rpi-hw.tar.gz
$ tar -zxvf rpi-hw.tar.gz
```

## <a name="compilare-la-libreria-con-cmake"/> Compilare la libreria con CMake
Una volta che hai scaricato il codice sorgente e le dipendenze, puoi compilare la libreria Rpi-hw.
Per prima cosa, spostati all'interno della cartella contenente i sorgenti:
```text
$ cd Rpi-hw*
```
Quindi avvia `cmake` per generare i file necessari alla compilazione:
```text
$ cmake . -DCMAKE_INSTALL_PREFIX=/usr
```
Se il numero di revisione della Raspberry Pi non viene riconosciuto automaticamente, puoi specificarlo manualmente aggiungendo agli argomenti di CMake la direttiva `RPI_REVISION`. Per esempio:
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
Puoi inoltre generare la documentazione della libreria utilizzando `doxygen`, con il comando:
```text
$ make doc
```
## <a name="installare-la-libreria"/> Installare la libreria
A questo punto puoi installare la libreria sul tuo sistema operativo digitando:
```text
$ sudo make install
```
Se stai utilizzando un sistema operativo basato su Debian, incluso Raspbian, potresti pensare di utilizzare `checkinstall` al posto di `make install` per costruire ed installare un pacchetto Debian della libreria.

## <a name="compilare-gli-esempi"/> Compilare gli esempi
I sorgenti della libreria Rpi-hw includono alcuni esempi che mostrano come la libreria funziona. Puoi compilare tutti gli esempi in una sola volta, utilizzando i seguenti comandi:
```text
$ cd examples
$ cmake .
$ make
```