Para mostrar los datos de pantalla usamos el diplay LCD con conexión a través de I2C.

Para hacer esta conexión necesitamos conocer la dirección I2C de del display. Esta dirección es distinta para cada Arduino.

La dirección se puede descubrir usando el programa que esta en la [pagina oficial de Arduino](http://playground.arduino.cc/Main/I2cScanner). De este programa hay también una copia en el directorio de Herramientas que se llama i2c_directions.

Una vez que tenemos la dirección la cambiamos en el fichero FaboLCD.h sustituyendo el valor del define PCF8574_SLAVE_ADDRESS
