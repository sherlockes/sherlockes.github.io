---
title: "Fallo del HDMI en Linux Mint"
date: "2026-12-10"
creation: "2026-12-10"
description: "He creado Fallo del HDMI en Linux Mint para compartir mis opiniones y conocimientos."
thumbnail: "images/20261210_fallo_del_hdmi_en_linux_mint_00.jpg"
disable_comments: true
authorbox: false
toc: false
mathjax: false
categories:
- "linux"
tags:
- "linux mint"
draft: false
weight: 5
---

Encender el ordenador y que la pantalla del monitor se quede en negro puede llegar a dar un poco de miedo. Esto me ha pasado desde hace unos días y aquí dejo la razón y como lo he arreglado.

<!--more-->

Tras unas primeras pruebas, parece que el problema está en el HDMI, ya que, a través de la terminal me puedo conectar a equipo y si lo conecto al monitor a través de la salida vga funciona con normalidad.

Ha llegado a un punto en el que puedo meter la contraseña del usuario a ciegas y al rato aparece el escritorio y después de un rato buscando solución he dado con la fuente del problema. Parece que la resolución (1920x1080) que Linux Mint y el GRUB envían al monitor a través del HDMI no está soportada.

> Mi monitor es un viejo LG M228WDP (de 2008), cuya resolución preferida según su EDID es 1680x1050 @ 59.88 Hz (119.00 MHz), no 1920x1080 (1920x1080 solo está en el bloque CEA de TV junto con 1920x1080i, que el driver i915 rechaza en cada sondeo con User-defined mode not supported: "1920x1080i").

Que está pasando en el arranque:
- A los ~3.75 s, el kernel (i915) fuerza el HDMI a 1920x1080p (/sys/class/graphics/fb0/modes = U:1920x1080p-0).
- A los ~4.73 s, Xorg (lightdm) ignora esa resolución y cambia HDMI-1 de golpe a 1680x1050.
Durante la espera en el login se producen re-sondeos de EDID en Xorg.0.log (22.5 s en este arranque, 13.3 s en el anterior), señal de que el enlace HDMI con el M228WDP no termina de enganchar
o re-negocia tras ese cambio brusco UEFI -> 1920x1080 forzado -> 1680x1050.
- An introducir la contraseña, (~47 s en este arranque; 216 s en el arranque -4), Cinnamon (cinnamon-settings-daemon + muffin) aplica ```.config/cinnamon-monitors.xml``` (que fija HDMI-1 como primario a 1680x1050 @ 59.88 Hz y deshabilita DP-1) y arranca el compositor OpenGL.
- Esa reconfiguración explícita vía XRandR + envío continuo de frames fuerza un nuevo modeset en HDMI-1, tras el cual el monitor sincroniza pasado unos segundos y muestra el escritorio.

Que he hecho para corregirlo:
- En el archivo ```/etc/default/grub``` he cambiado la línea
 ```GRUB_CMDLINE_LINUX_DEFAULT="quiet splash video=HDMI-A-1:1920x1080@60e"```
 y sustituido por esta
 ```GRUB_CMDLINE_LINUX_DEFAULT="video=HDMI-A-1:1680x1050@60e"```
- Actualizado en GRUB mediante ```sudo update-grub```
- Reiniciado ```sudo reboot```

Y sólo con esto ha quedado arreglado el problema.
