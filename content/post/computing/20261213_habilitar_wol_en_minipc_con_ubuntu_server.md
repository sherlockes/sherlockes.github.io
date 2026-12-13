---
title: "Habilitar WOL en minipc con Ubuntu Server"
date: "2026-12-13"
creation: "2026-12-13"
description: "He creado Habilitar WOL en minipc con Ubuntu Server para compartir mis opiniones y conocimientos."
thumbnail: "images/20261213_habilitar_wol_en_minipc_con_ubuntu_server_00.jpg"
disable_comments: true
authorbox: false
toc: false
mathjax: false
categories:
- "linux"
- "sherver"
tags:
- "bash"
draft: false
weight: 5
---

He colocado un minipc con Ubuntu Server en el falso techo del pasillo a modo de servidor casero. Está conectado con cable a la red pero estoy teniendo problemas para despertarlo usando wake on lan.

<!--more-->

Tras una breve conversación con Gemini, he dado con la solución, para esto nos conectaremos al equipo via ssh y realizaremos las siguientes modificaciones:

### 1. Activar WoL en este momento
```bash
sudo ethtool -s enp2s0 wol g
```

> No mostrará nada en pantalla si todo va bien.

---
### 2. Crear el archivo para que siga activado tras reiniciar

La forma más clara es abrir el editor `nano`:

``` bash
sudo nano /etc/systemd/network/10-enp2s0-wol.link
```

Dentro del editor, pegamos exactamente este contenido:

``` ini
[Match]
MACAddress=00:e0:4c:4b:9e:8c
[Link]
NamePolicy=keep kernel database onboard slot path
AlternativeNamesPolicy=database onboard slot path
MACAddressPolicy=persistent
WakeOnLan=magic
```
> En la línea "MACAddress=" tendrás que pegar la MAC de la tarjeta de red que tiene el cable conectado.


Para guardar y salir de `nano`:

- Pulsa `Ctrl + O` y luego `Enter` (para guardar).
- Pulsa `Ctrl + X` (para salir).

---
### 3. Comprobar que quedó bien

Ejecuta esto para verificarlo:

```bash
sudo ethtool enp2s0 | grep -i wake
cat /sys/class/net/enp2s0/device/power/wakeup
grep 02:00.0 /proc/acpi/wakeup
```

