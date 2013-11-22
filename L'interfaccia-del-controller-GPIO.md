**[Home](Home IT) > [Documentazione](Documentazione) > [L'interfaccia del controller GPIO](L'interfaccia del controller GPIO)** [(English)](The GPIO controller interface)

L'interfaccia più semplice per accedere al connettore GPIO è il singleton [**rpihw::gpio**](http://hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm). Si tratta di un struttura che ricalca in modo fedele il funzionamento del connettore, senza nessun tipo di astrazione. Una volta istanziata avrai a disposizione diversi metodi con cui poter gestire i GPIO della tua Raspberry Pi.

- [Impostare la modalità di un GPIO](#impostare-la-modalita-di-un-gpio)
- [Impostare lo stato di un pin di uscita](#impostare-lo-stato-di-un-pin-di-uscita)
- [Leggere lo stato di un pin di ingresso](#leggere-lo-stato-di-un-pin-di-ingresso)
- [Abilitare la resistenza pull-up/down di un pin di ingresso](#abilitare-la-resistenza-pull-up-down-di-un-pin-di-ingresso)

## <a name="impostare-la-modalita-di-un-gpio"/> Impostare la modalità di un GPIO
Il metodo [**setup**](http://hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm#a5c5980c651abee674919cf805f7217c2) permette di impostare la modalità di lavoro di un GPIO, ossia di decidere come quest'ultimo sarà utilizzato, se come pin di ingresso o di uscita. I parametri richiesti sono il numero identificativo associato al GPIO e la nuova modalità di lavoro che gli si vuole assegnare.
```cpp
// Uso il namespace di Rpi-hw
using namespace rpihw;

// Ottengo l'interfaccia del controller GPIO 
gpio &io = gpio::get();

// Imposto il GPIO #11 come pin di uscita
io.setup( 11, gpio::OUTPUT );

// Imposto il GPIO #9 come pin di ingresso
io.setup( 9, gpio::INPUT );
```

## <a name="impostare-lo-stato-di-un-pin-di-uscita"/> Impostare lo stato di un pin di uscita
Puoi modificare lo stato logico di un pin di uscita utilizzando il metodo [**write**](http://hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm#a6606cdd185bcbc3364a1183bfb19fd98). Quest'ultimo, oltre al numero identificativo del GPIO, accetta un parametro booleano che rappresenta il nuovo stato logico.
```cpp
// Imposto l'uscita del GPIO #11 al livello alto
io.write( 11, gpio::HIGH );

// Imposto l'uscita del GPIO #11 al livello basso
io.write( 11, gpio::LOW );

// Imposto l'uscita del GPIO #11 al livello alto
io.write( 11, 1 );

// Imposto l'uscita del GPIO #11 al livello basso
io.write( 11, 0 );
```

## <a name="leggere-lo-stato-di-un-pin-di-ingresso"/> Leggere lo stato di un pin di ingresso
Con il metodo [**read**](http://hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm#a21ae7f6bc5900a0562374bd6f6a847b4) puoi leggere lo stato logico di un pin di ingresso. Tale metodo accetta come unico parametro il numero identificativo del GPIO di cui si vuole leggere lo stato d'ingresso.
```cpp
// Leggo lo stato del GPIO #9
bool state = io.read(9);
```

## <a name="abilitare-la-resistenza-pull-up-down-di-un-pin-di-ingresso"/> Abilitare la resistenza pull-up/down di un pin di ingresso
I GPIO della Raspberry Pi hanno una resistenza interna di pull-up (o di pull-down) che può essere azionata per garantire il livello logico di un pin di ingresso, nel caso in cui si verifichi una situazione di alta impedenza o se il circuito ad esso collegato risulta aperto. E' possibile abilitare tale resistenza su un pin di ingresso usando il metodo [**setPullUpDown**](http://hackyourmind.org/rpi-hw/classrpihw_1_1gpio.htm#a09719f655c02ba5e16185f1680218fb6).
```cpp
// Uso la resistenza di pull-up sul GPIO #9
io.setPullUpDown( 9, gpio::PULL_UP );

// Uso la resistenza di pull-down sul GPIO #9
io.setPullUpDown( 9, gpio::PULL_DOWN );

// Disabilito le resistenze di pull-up/down sul GPIO #9
io.setPullUpDown( 9, gpio::PUD_OFF );
```