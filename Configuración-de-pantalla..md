Rotación:


Agregar la linea `display_rotate=1` al archivo de configuración `/boot/config.txt`

`sudo nano /boot/config.txt`

Una vez agregada la linea, presionar `ctrl+x -> y -> enter`

Luego buscar el archivo de calibración ubicado en `/usr/share/X11/xorg.conf.d/` Buscar el que contiene la configuración de la interfaz touch.
Se debe ver así. Agregando la linea de "option" 

`cd /usr/share/X11/xorg.conf.d/`

`sudo nano 40-lib...`

agregar la linea de `Option "Transforma..."` como el siguiente ejemplo.

```
Section "InputClass"
        Identifier "libinput touchscreen catchall"
        MatchIsTouchscreen "on"
        MatchDevicePath "/dev/input/event*"
        Driver "libinput"
        Option "TransformationMatrix" "0 1 0 -1 0 1 0 0 1"
EndSection
```
