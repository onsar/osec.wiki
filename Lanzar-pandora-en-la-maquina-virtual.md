Estos pasos están probados con la versión de la máquina virtual debian_1_2.ova sobre Oracle VM VirtualBox. El primer paso es importar la máquina virtual indicada a VirtualBox y lanzarla.

En la maquina de Debian

    usr: pandora pass:pandora

Iniciar el servidor de Pandora. Si esta bien instalado se lanza al iniciar la máquina virtual

    /etc/init.d/pandora_server start

Arranca un proceso que se ve con 

    ps aux | grep pandora_server
    root      1772  0.1 12.4 909532 192424 ?  Ssl  07:33   1:00 /usr/bin/perl /usr/bin/pandora_server /etc/pandora/pandora_server.conf -D

Para poner en marcha uwsgi

    nohup uwsgi --http :7000 --wsgi-file /home/pandora/uwsgi/uwsgi_file_v02.py &
    exit

Para ver los procesos wsgi lanzados
 
    ps aux | grep py
    pandora   3314  0.0  0.8  49760 12456 ?        S    08:00   0:00 uwsgi --http :7000 --wsgi-file /home/pandora/uwsgi/uwsgi_file_v02.py

Ver los post que llegan

    tail -f nohup.out 

Para probar los post

    wget -qO- 192.168.1.138:7000 --post-data 'site=Arrabal&name=casa_o&value=18'

Para acceder a la consola

    http://192.168.1.138/pandora_console
    usr: admin pass: pandora