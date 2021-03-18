### Instalación de dependencias

1. Actualizar Raspberry

`sudo apt update`

nota: fijarse en la hora y fecha.

1. Instalación de github
 
`sudo apt-get install git`

2. Clonar repositorio

`git clone https://github.com/egromero/redlabgui.git`

3. Instalación pyqt5

`sudo apt-get install python3-pyqt5`

4. Instalación de pyqt5 web

`sudo apt-get install python3-pyqt5.qtwebkit`

5. Habilitar protocolo SPI 

`sudo raspi-config > Interfaces > Habilitar SPI`

* Clonar repositorio SPI
`git clone https://github.com/lthiery/SPI-Py.git`
* Volver a commit 8cce26b
`git checkout 8cce26b`
`cd SPI-Py`
`sudo python3 setup.py install`


Configuración para iniciar al prenderse. 

`sudo nano /etc/xdg/lxsession/LXDE-pi/autostart`

Agregar al final

`@python3 /home/pi/redlabgui/main.py`