**[Home](Home IT) > [Scaricare ed installare la libreria](Scaricare ed installare la libreria)** [(English)](Download and install)

- [Prerequisiti](#prerequisiti)
- [Ottenere l'ultimo rilascio](#ottenere-l-ultimo-rilascio)
- [Compilare la libreria con CMake](#compilare-la-libreria-con-cmake)
- [Installare la libreria](#installare-la-libreria)
- [Compilare gli esempi](#compilare-gli-esempi)

## <a name="prerequisiti"/> Prerequisiti
Per compilare ed installare la libreria Rpi-hw sulla tua Raspberry Pi avrai bisogno delle seguenti dipendenze:

- **g++** (4.7 o superiore, o il tuo compilatore C++11 preferito)
- **cmake** (2.6 o superiore)
- **FreeType 2** - per usare i font standard (opzionale)
- **GraphicsMagick++** - per gestire diversi formati di immagine (opzionale)
- **doxygen** (solo se hai intenzione di generare una copia locale della documentazione)

Su Raspbian (o Debian) puoi utilizzare `apt` per installarle tutte in una volta sola, dando da terminale:
```text
$ sudo apt-get install g++-4.7 cmake libfreetype6-dev libgraphicsmagick++1-dev doxygen
```

Quindi devi impostare la versione di default di `g++` attraverso il comando:
```text
$ sudo ln -fs /usr/bin/g++-4.7 /usr/bin/g++
```

## <a name="ottenere-l-ultimo-rilascio"/> Ottenere l'ultimo rilascio
Per ottenere i sorgenti dell'ultima versione della libreria puoi semplicemente clonare il suo repository git eseguendo il seguente comando:
```text
$ git clone https://github.com/Wicker25/Rpi-hw
```
In alternativa, puoi scaricarli sotto forma di archivio compresso ed estrarli usando i seguenti comandi:
```text
$ wget https://github.com/Wicker25/Rpi-hw/archive/master.tar.gz -O rpi-hw.tar.gz
$ tar -zxvf rpi-hw.tar.gz
```

## <a name="compilare-la-libreria-con-cmake"/> Compilare la libreria con CMake
Una volta ottenuti gli ultimi sorgenti della libreria ed aver soddisfatto le dipendenze richieste è possibile procedere con la compilazione. Per prima cosa, spostati all'interno della cartella che contiene i sorgenti usando il comando:
```text
$ cd Rpi-hw*
```
Quindi lancia `cmake` per generare i makefiles necessari alla compilazione:
```text
$ cmake . -DCMAKE_INSTALL_PREFIX=/usr
```
Se il numero di revisione della Raspberry Pi non viene automaticamente riconosciuto puoi specificarlo manualmente aggiungendo agli argomenti di CMake la direttiva `RPI_REVISION`. Ad esempio:
```text
$ cmake . -DCMAKE_INSTALL_PREFIX=/usr -DRPI_REVISION=0x1234
```
In modo simile puoi decidere di compilare la libreria senza il supporto per *FreeType* o *GraphicsImage++*, attraverso le direttive `USE_FREETYPE` o `USE_MAGICK`. Ad esempio:
```text
$ cmake . -DCMAKE_INSTALL_PREFIX=/usr -DUSE_FREETYPE=OFF -DUSE_MAGICK=ON 
```
A questo punto puoi avviare la compilazione della libreria lanciando il comando:
```text
$ make
```
Inoltre, se lo desideri, puoi generare una copia della documentazione ufficiale attraverso lo strumento `doxygen`, attraverso il seguente comando:
```text
$ make doc
```

## <a name="installare-la-libreria"/> Installare la libreria
Non appena la compilazione della libreria è terminata, puoi installare la libreria sul tuo sistema operativo eseguendo il comando:
```text
$ sudo make install
```
Se stai utilizzando un sistema operativo basato su Debian, incluso Raspbian, potresti considerare l'utilizzo del comando `checkinstall` al posto di `make install`, in modo da costruire e successivamente installare un nuovo [pacchetto Debian](https://it.wikipedia.org/wiki/Deb) della libreria.

## <a name="compilare-gli-esempi"/> Compilare gli esempi
Insieme ai sorgenti di Rpi-hw vengono forniti alcuni programmi d'esempio che mostrano il funzionamento della libreria. Puoi compilarli in una sola volta eseguendo i seguenti comandi:
```text
$ cd examples
$ cmake .
$ make
```