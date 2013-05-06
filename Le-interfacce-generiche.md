**[Home](Home IT) > [Documentazione](Documentazione) > [Le interfacce generiche](Le interfacce generiche)** [(English)](The generic interfaces)

La libreria Rpi-hw fornisce alcune interfacce di alto livello con cui è possibile inviare e ricevere dati attraverso il connettore GPIO. Un dispositivo, come vedremo in seguito, potrà essere guidato usando una classe che fa uso di queste interfacce.

## <a name="l-interfaccia-di-uscita"/> L'interfaccia di uscita
L'interfaccia generica per la scrittura nel connettore GPIO è fornita dalla classe [**rpihw::output**](http://www.rpihw.hackyourmind.org/classrpihw_1_1iface_1_1output.htm). Attraverso questa classe puoi scrivere su un insieme di pin di uscita come se si trattasse di una porta indipendente. Il metodo costruttore principale accetta come argomenti il numero totale dei GPIO che si vogliono utilizzare e di seguito la lista dei GPIO a partire dal bit meno significativo. La modalità dei GPIO verrà automaticamente cambiata.
```cpp
// Uso il namespace di Rpi-hw
using namespace rpihw;

// Creo un'interfaccia di uscita che usa i GPIO #14, #15, #18 e #25
iface::output out( 5, 14, 15, 18, 25 );
```
Una volta istanziata, puoi scrivere sull'intera interfaccia o su un suo singolo bit attraverso la funzione [**write**](http://www.rpihw.hackyourmind.org/classrpihw_1_1iface_1_1output.htm#a1c570c564fc46f6c4b94f98c45406019) ([2](http://www.rpihw.hackyourmind.org/classrpihw_1_1iface_1_1output.htm#a44c31c000f198a82d15eec6bd22cb701)).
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
L'interfaccia generica per la lettura dal connettore GPIO è fornita dalla classe [**rpihw::input**](http://www.rpihw.hackyourmind.org/classrpihw_1_1iface_1_1input.htm).