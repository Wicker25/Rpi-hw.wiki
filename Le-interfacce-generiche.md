**[Home](Home IT) > [Documentazione](Documentazione) > [Le interfacce generiche](Le interfacce generiche)** [(English)](The generic interfaces)

La libreria Rpi-hw fornisce alcune interfacce di alto livello con cui è possibile inviare e ricevere dati attraverso il connettore GPIO. Un dispositivo, come vedremo in seguito, potrà essere guidato con una classe che fa uso di queste interfacce.

## <a name="l-interfaccia-di-uscita"/> L'interfaccia di uscita
L'interfaccia generica per la scrittura nel connettore GPIO è fornita dalla classe [**rpihw::output**](http://www.hackyourmind.org/rpi-hw/classrpihw_1_1iface_1_1output.htm). Attraverso questa classe puoi scrivere su un insieme di pin di uscita come se si trattasse di una porta indipendente. Il metodo costruttore principale accetta come unico argomento la lista dei GPIO a partire dal bit meno significativo. La modalità dei GPIO verrà automaticamente cambiata.
```cpp
// Uso il namespace di Rpi-hw
using namespace rpihw;

// Creo un'interfaccia di uscita che usa i GPIO #14, #15, #18 e #25
iface::output out( { 14, 15, 18, 25 } );
```
Una volta istanziata, puoi scrivere sull'intera interfaccia o su un suo singolo bit attraverso la funzione [**write**](http://www.hackyourmind.org/rpi-hw/classrpihw_1_1iface_1_1output.htm#a7c6dd12ef88398fc92d8c398a11ff356) ([2](http://www.hackyourmind.org/rpi-hw/classrpihw_1_1iface_1_1output.htm#a0752d367f1ad894b07a378290b9efc60)).
```cpp
// Scrivo un nibble di dati (uscita = 1111)
out.write( 0x0F );

// Scrivo un altro nibble di dati (uscita = 1010)
out.write( 0x0A );

// Scrivo sul bit meno significativo (uscita = 1011)
out.write( 0, gpio::HIGH );

// Scrivo sul terzo bit più significativo (uscita = 1111)
out.write( 2, gpio::HIGH );

```


## <a name="l-interfaccia-di-ingresso"/> L'interfaccia di ingresso
L'interfaccia generica per la lettura dal connettore GPIO è fornita dalla classe [**rpihw::input**](http://www.hackyourmind.org/rpi-hw/classrpihw_1_1iface_1_1input.htm).