Rotación:


Agregar la linea `display_rotate=1` al archivo de configuración `/boot/config.txt`

`sudo nano /boot/config.txt`

Luego buscar el archivo de calibración ubicado en `/usr/share/X11/xorg.conf.d/` Buscar el que contiene la configuración de la interfaz touch.
Se debe ver así. Agregando la linea de "option" 

`cd /usr/share/X11/xorg.conf.d/`

```
Section "InputClass"
        Identifier "libinput touchscreen catchall"
        MatchIsTouchscreen "on"
        MatchDevicePath "/dev/input/event*"
        Driver "libinput"
        Option "TransformationMatrix" "0 1 0 -1 0 1 0 0 1"
EndSection
```


Python Boot:
En `raspi-config` activar el autologin de desktop. 
Editar el archivo `profile` ubicado en `/etc/profile`
Agregar la linea:
```bash
python3 /home/pi/redlabgui/main.py
```
