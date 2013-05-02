**[Home](Home IT) > [Documentazione](Documentazione) > [L'interfaccia del controller gpio](L'interfaccia del controller gpio)** [(English)](GPIO controller interface)

L'interfaccia più semplice al connettore GPIO è rappresentata dalla classe [**rpihw::gpio**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm). Si tratta di un struttura che ricalca in modo fedele il funzionamento del connettore, senza nessun tipo di astrazione. Una volta istanziata, avrai a disposizione diversi metodi per gestire i GPIO della tua Raspberry Pi.

Tra i metodi principali troviamo: [**setup**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm), [**write**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm#a54dc3793f5580a0b1d30305092cac9f5) e [**read**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm#a6606cdd185bcbc3364a1183bfb19fd98).

Il metodo [**setup**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm) permette di impostare la modalità di un GPIO, ossia per decidere se quest'ultimo verrà utilizzato come pin di ingresso o di uscita.
```cpp
using namespace rpihw;

// Istanzio l'interfaccia del controller GPIO 
gpio io;

// Set the output GPIO to the LED
io.setup( 11, gpio::OUTPUT );
```



http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm#a63e5e328af13db74a9205f64c9c94d51