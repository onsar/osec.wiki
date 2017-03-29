# Características principales
* La transmisión por wifi se hace con el módulo ESP-7 8266.
* Como trabajamos con Arduino UNO se han utilizado la librería WeeESP8266 que permite utilizar los pines 2 y 3 como puerto serie para conectar al módulo ESP-7
* ESP-7 8266.da muchos problemas si se alimenta a la salida de 3,3 voltios. Es imprescindible conectalo a la salida de 5V.
* El sistema mejora considerablemente si se mantiene una chequeo de la comunicación con ESP-7 cada cierto tiempo con `setOprToStation`

# Pruebas
* Desconectando y conectando la wifi en periodos de 1, 5 y 10 minutos:

    --> El sistema de transmisión se ha recuperado perfectamente
* Desconectando y conectando la alimentación en periodos de 1 y 5 minutos 

    --> El sistema de transmisión se ha recuperado perfectamente

* Los niveles de señal de wifi adecuados para el funcinamiento son: 

(en el portatil conectado al arduino)

** -53 ok

** -67 ok

** -76 ok

** -75 NOok

** -76 ok

** -77 Nook

** -78 Nook,ok

** -79 NOok, ok

** -82 NOok

# Bugs
* He observado que cuando cambia el dev/ttyACM y se conecta adecuadamente el Arduino se reinicia
* Si no se ha cerrado la correctamente la conexión el servidor esta esperando y el sistema no termina de funcionar.

    --> Es necesario que el Servidor tenga una temporización para que libere la conexón y espere una nueva de Arduino.