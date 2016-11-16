Las condiciones de trabajo del sensor son:
* El sensor de presión utilizado es: XMLP010BD71V
* La tensión de alimentación nominal son 24 voltios
* Este sensor de presión mide de 0 a 10 bar y da una salida de 1 a 10 voltios
* La presión difícilmente superará los 3 bar (máximo en una caldera domestica) aunque puede llegar a 0 (con fugas en el circuito)

No es necesario adaptar la entrada analógica aunque si necesitamos protección contra sobretensión en caso de que el sensor por avería o sobrepresión nos diera mas de 5 voltios.
* La precisión de la medida, según catálogo:	0,5 % (0,05 bar, 0,05 V)
* La precisión del arduino sobre 5 voltios (entrada analógica) : 0,05 V (1024 medias sobre 5V)
* El circuito de sobretensión lo formarían un Zener y una resistencia. 
    * Zener: 1N4733A is a 5.1 V, 1 W
    * Resistencia: 1K
    * Fuente: [stackexchange](http://arduino.stackexchange.com/questions/13126/best-way-to-protect-a-digital-or-analog-input-from-12volts)

Es necesario prevenir el ciruito de ruidos de radifrecuencia y wifi.
* En diferentes foros se aconseja incluir condensadores de 100nF en las entradas analógicas
    * Este condensador presenta una impedancia de 400 x 10exp-6 ohmios a las frecuencas wifi
* Fuente: [stackexchange](http://electronics.stackexchange.com/questions/68817/sensor-decoupling-and-noise-reduction)

En necesario incluir una resistencia a desde GND a las entradas analógicas para que den cero cuando no tengamos nada conectado. Para que no les afecte las tensiones residuales
