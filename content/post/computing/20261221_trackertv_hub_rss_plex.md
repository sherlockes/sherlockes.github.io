---
title: "TrackerTV, hub RSS y Plex para trackers"
date: "2026-12-21"
creation: "2026-12-21"
description: "He creado TrackerTV, una webapp para gestionar los medios audiovisuales de los trackers, para compartir mis opiniones y conocimientos."
thumbnail: "images/20261221_trackertv_hub_rss_plex_00.jpg"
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
- "plex"
- "rss"
- "telegram"
draft: true
weight: 5
---

Entre los feeds RSS de los trackers, el catálogo de Plex y los torrents que estoy sedeando, cada vez tenía más pestañas abiertas para controlar lo mismo. Por esto me he creado mi propia aplicación mediante un contenedor docker que corre en el vps. Se trata de [TrackerTV].

<!--more-->

La idea es muy sencilla, tener en una sola página web todo lo que necesito para gestionar los medios audiovisuales que consigo de los trackers:

- **Feeds RSS**: revisa periódicamente los feeds de los trackers y me avisa por [Telegram] cuando aparece algo que coincide con las reglas que tengo definidas para cada feed, sin tener que estar pendiente de entrar a mirar.
- **Catálogo de Plex**: importa el contenido de mis servidores [Plex] para saber de un vistazo qué tengo, qué he visto y qué me falta por ver.
- **Nuevos episodios**: cruza el catálogo con lo que va apareciendo en los trackers y me dice qué capítulos nuevos hay disponibles de las series que sigo.
- **Archivar**: detecta las películas y series ya vistas que más espacio ocupan para poder liberar disco.
- **Sedeo**: se conecta a [qBittorrent] y me muestra el estado de los torrents que estoy compartiendo, avisando de los que tienen fallos o ya no están registrados en el tracker.

Todo esto desde una interfaz pensada para usarla desde el teléfono, en castellano o en inglés, que se puede cambiar desde los ajustes.

![Dashboard RSS][image-01]

![Nuevos episodios][image-02]

![Panel de sedeo][image-03]

La app la tengo corriendo en un vps mediante docker detrás de un proxy inverso con npm, como el resto de mis contenedores. Está hecha con Python y FastAPI, guarda todo en una base de datos sqlite y en el propio repositorio de Github tienes toda la info para ponerla en marcha, incluidas las capturas de la vista móvil.

Eso sí, la aplicación no tiene autenticación propia, así que no es buena idea exponerla directamente a internet. En mi caso sólo es accesible a través del proxy inverso con acceso controlado.

Y nada más, gracias a la IA y la inversión en un vps cualquier cosa que necesites la tienes en producción en unos pocos días.

### Enlaces de interés
- [TrackerTV en Github](https://github.com/sherlockes/trackertv)

[TrackerTV]: https://github.com/sherlockes/trackertv
[Telegram]: https://telegram.org
[Plex]: https://www.plex.tv
[qBittorrent]: https://www.qbittorrent.org

[image-01]: /images/20261221_trackertv_hub_rss_plex_01.jpg
[image-02]: /images/20261221_trackertv_hub_rss_plex_02.jpg
[image-03]: /images/20261221_trackertv_hub_rss_plex_03.jpg
