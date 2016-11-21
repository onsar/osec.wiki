# Características principales
* La alimentación es de +15 -15 voltios

     > Operating at ± 12 V ≤ VC < ± 15 V will reduce the measuring range

     > MEJ1D0515SC: Convertidor dc - dc aislado, Salida ±15V, ±33mA

* Current consumption ± 15 mA
* La salida es proporcional a la intensidad y va hasta 4 voltios para 300 Amperios
* El voltaje puede ser negativo si la intensidad de la corriente cambia

# Consideraciones de diseño
* Arduino solo mide tensiones positivas por lo tanto se debe sumar 4V al la salida
* El circuito mínimo necesario es un operacional configurado como sumador que sume 4 voltios
* INA122 es un circuito ideal para estas funcionalidades pero es un poco caro
* Para el sumador la tensión, la tensión de referencia debería ser ajustable por lo que hay que utilizar un divisor de tensión con un potenciómetro.
* Un circuito impreso ampliamente utilizado y barato es el LM324. Este circuito nos podría valer para todas las entradas analógicas


[Circuito para pruebas](https://github.com/onsar/osec/blob/master/images/analogic_circuit_test.png).

![circuito para pruebas](https://github.com/onsar/osec/blob/master/images/analogic_circuit_test.png)
