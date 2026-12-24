---
title: "HostMon, monitorización de hosts en varias redes"
date: "2026-12-24"
creation: "2026-12-24"
description: "He creado HostMon, una webapp para monitorizar el estado de mis hosts en varias redes y ubicaciones, para compartir mis opiniones y conocimientos."
thumbnail: "images/20261224_hostmon_monitorizacion_de_hosts_00.jpg"
disable_comments: true
authorbox: false
toc: false
mathjax: false
categories:
- "Sherver"
- "computing"
tags:
- "apps"
- "docker"
- "python"
- "monitorizacion"
- "tailscale"
- "zerotier"
- "telegram"
draft: true
weight: 5
---

Entre la red de casa, la de la otra ubicación, el vps y las redes virtuales que unen todo, cada vez tenía más equipos repartidos y ninguna forma rápida de saber si estaban vivos o se había caído algo. Por esto me he creado mi propia aplicación mediante un contenedor docker que corre en el vps. Se trata de [HostMon].

<!--more-->

La idea es muy sencilla, tener en una sola página web el estado de todos mis hosts, estén en la red que estén:

- **Varias redes y ubicaciones**: cada host puede tener su ip local, de [ZeroTier], de [Tailscale] y de [WireGuard], agrupado por ubicación y por red.
- **Varias formas de comprobar**: ping, acceso ssh, las apis de ZeroTier y de [Headscale] o el estado de WireGuard. Para el móvil y el portátil uso el modo multi-red, que lo marca online si responde por cualquiera de sus redes.
- **Redes remotas sin acceso directo**: si un host está en una lan remota a la que no llego directamente, HostMon elige como jump host cualquier equipo de esa subred accesible por Tailscale o ZeroTier y hace el ping a través de él.
- **Recuperación de ip por mac**: si el dhcp le cambia la ip local a un equipo, HostMon escanea la lan desde el jump host, busca su mac en la tabla arp, comprueba que la nueva ip responde con esa misma mac y actualiza la ficha él solo.
- **Avisos por [Telegram]**: cuando un host se cae o vuelve, con horarios por equipo para que el que se apaga por la noche no esté dando la lata, y silencio configurable.
- **Descubrimiento**: escanea los nodos de ZeroTier, Headscale y WireGuard, subredes completas y hasta importa los hosts de mi `~/.ssh/config`.

Todo esto desde una interfaz oscura pensada para usarla desde el teléfono, con las tarjetas de cada host, sus ips a un toque para copiarlas y filtros rápidos para ver solo los que están caídos.

![Lista de hosts][image-01]

![Detalle de un host][image-02]

![Redes][image-03]

La app la tengo corriendo en un vps mediante docker detrás de un proxy inverso con npm, como el resto de mis contenedores. Está hecha con Python y FastAPI, guarda todo en una base de datos sqlite y en el propio repositorio de Github tienes toda la info para ponerla en marcha, incluida la copia de seguridad de la configuración.

Eso sí, la aplicación no tiene autenticación propia, así que no es buena idea exponerla directamente a internet. En mi caso sólo es accesible a través del proxy inverso con acceso controlado. Y ojo con subir la base de datos o el `.env` a ningún repo, que ahí van las ips, las macs y los tokens de tus redes.

Y nada más, gracias a la IA y la inversión en un vps cualquier cosa que necesites la tienes en producción en unos pocos días.

### Enlaces de interés
- [HostMon en Github](https://github.com/sherlockes/hostmon)

[HostMon]: https://github.com/sherlockes/hostmon
[Telegram]: https://telegram.org
[ZeroTier]: https://www.zerotier.com
[Tailscale]: https://tailscale.com
[WireGuard]: https://www.wireguard.com
[Headscale]: https://headscale.net

[image-01]: /images/20261224_hostmon_monitorizacion_de_hosts_01.jpg
[image-02]: /images/20261224_hostmon_monitorizacion_de_hosts_02.jpg
[image-03]: /images/20261224_hostmon_monitorizacion_de_hosts_03.jpg
