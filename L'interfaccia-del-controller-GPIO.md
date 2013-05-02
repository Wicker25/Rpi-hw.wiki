**[Home](Home IT) > [Documentazione](Documentazione) > [L'interfaccia del controller GPIO](L'interfaccia del controller GPIO)** [(English)](The GPIO controller interface)

L'interfaccia più semplice al connettore GPIO è rappresentata dalla classe [**rpihw::gpio**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm). Si tratta di un struttura che ricalca in modo fedele il funzionamento del connettore, senza nessun tipo di astrazione. Una volta istanziata, avrai a disposizione diversi metodi per gestire i GPIO della tua Raspberry Pi.

- [Impostare la modalità di un GPIO](#impostare-la-modalita-di-un-gpio)
- [Impostare lo stato di un pin di uscita](#impostare-lo-stato-di-un-pin-di-uscita)
- [Leggere lo stato di un pin di ingresso](#leggere-lo-stato-di-un-pin-di-ingresso)

## <a name="impostare-la-modalita-di-un-gpio"/> Impostare la modalità di un GPIO
Il metodo [**setup**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm) permette di impostare la modalità di lavoro di un GPIO, ossia di decidere se quest'ultimo dovrà essere utilizzato come pin di ingresso o di uscita. I parametri richiesti sono il numero associato al GPIO e la nuova modalità di lavoro che gli si vuole assegnare.
```cpp
// Uso il namespace di Rpi-hw
using namespace rpihw;

// Istanzio l'interfaccia del controller GPIO 
gpio io;

// Imposto il GPIO #11 come pin di uscita
io.setup( 11, gpio::OUTPUT );

// Imposto il GPIO #9 come pin di ingresso
io.setup( 9, gpio::INPUT );
```

## <a name="impostare-lo-stato-di-un-pin-di-uscita"/> Impostare lo stato di un pin di uscita
Puoi modificare lo stato logico di un pin di uscita usando il metodo [**write**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm#a54dc3793f5580a0b1d30305092cac9f5). Quest'ultimo, oltre al numero del GPIO, richiede un parametro booleano che rappresenta il nuovo stato logico.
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
Con il metodo [**read**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm#a6606cdd185bcbc3364a1183bfb19fd98), invece, puoi leggere lo stato logico di un pin di ingresso.
```cpp
// Leggo lo stato del GPIO #9
bool state = io.read(9);
```