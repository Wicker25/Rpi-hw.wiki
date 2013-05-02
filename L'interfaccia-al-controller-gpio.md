**[Home](Home IT) > [Documentazione](Documentazione) > [L'interfaccia al controller gpio](L'interfaccia al controller gpio)** [(English)](GPIO controller interface)

L'interfaccia più semplice al connettore GPIO è rappresentata dalla classe [**rpihw::gpio**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm). Si tratta di un struttura che ricalca in modo fedele il funzionamento del connettore, senza nessun tipo di astrazione. Una volta istanziata, avrai a disposizione diversi metodi per gestire i GPIO della tua Raspberry Pi.

Tra i metodi principali troviamo: [**setup**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm), [**write**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm#a54dc3793f5580a0b1d30305092cac9f5) e [**read**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm#a6606cdd185bcbc3364a1183bfb19fd98).

Il metodo [**setup**](http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm) è utilizzato per impostare la modalità di un GPIO, ossia per dire al connettore se vogliamo util
```cpp

```



http://www.rpihw.hackyourmind.org/classrpihw_1_1gpio.htm#a63e5e328af13db74a9205f64c9c94d51