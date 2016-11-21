# Características principales
* La alimentación es de +15 -15 voltios

     > Operating at ± 12 V ≤ VC < ± 15 V will reduce the measuring range

* Current consumption ± 15 mA
* La salida es proporcional a la intensidad y va hasta 4 voltios para 300 Amperios
* El voltaje puede ser negativo si la intensidad de la corriente cambia

# Consideraciones de diseño
* Arduino solo mide tensiones positivas por lo tanto se debe sumar 4V al la salida
* El circuito mínimo necesario es un operacional configurado como sumador que sume 4 voltios
* INA122 es un circuito ideal para estas funcionalidades pero es un poco caro
* Para el sumador la tensión, la tensión de referencia debería ser ajustable por lo que hay que utilizar un divisor de tensión con un potenciómetro.
* Un circuito impreso ampliamente utilizado y barato es el LM324. Este circuito nos podría valer para todas las entradas analógicas


# Circuito ppara probar LEN HAS 100S

La alimentación del sensor se hara por medio de: MEJ1D0515SC
* Convertidor dc - dc aislado, Salida ±15V, ±33mA

El cirucito es un amplicicador no inversor por dos razones:
* Proporcionar alta impedancia de entrada (El sensor necesita >10K)
* Posibilitar el amento del rango (cambiando resistencias) que ha de ajustase lo mas cercano a los 5 voltios de entrada de Arduino.

Protecciones:
* Como la tensión es de 15 voltios debemos proteger el circuito con un cener.
* La entrada se hará con un cable por lo que es necesario protegerlo contra ruidos.

![circuito para pruebas](https://github.com/onsar/osec/blob/master/images/analogic_circuit_test.png)
