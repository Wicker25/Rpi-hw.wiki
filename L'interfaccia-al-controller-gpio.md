**[Home](Home IT) > [Documentazione](Documentazione) > [L'interfaccia al controller gpio](L'interfaccia al controller gpio)** [(English)](GPIO controller interface)

L'interfaccia più semplice al connettore GPIO è rappresentata dalla classe `rpihw::gpio`. Si tratta di un struttura che ricalca in modo fedele il funzionamento del connettore, senza nessun tipo di astrazione.

Una volta istanziata, avremo a disposizione diversi metodi per gestire i GPIO. I tre metodi principali sono `setup`, `write` e `read`.
```cpp

```