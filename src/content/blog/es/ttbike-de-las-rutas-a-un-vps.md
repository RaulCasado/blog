---
title: 'La web de mi padre: de una idea a un VPS'
description: 'Astro con SSR, SQLite, un CMS propio, Docker y Caddy. Las decisiones, los problemas y lo que todavía no funciona en la web de rutas de mi padre.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/ttbike-cover.jpg'
heroImageAlt: 'Una bici apoyada en una pasarela de madera junto al mar'
tags: ['web_development', 'devops']
lang: 'es'
---

Mi padre tiene una web de rutas en bici en Málaga. Un día me pidió que la llevara en serio. No quería una plantilla que se quedara vieja a los dos meses, ni depender de mí para cambiar el texto de una ruta. Quería enseñar sus salidas, sus fotos y poder publicar una ruta nueva sin llamarme un domingo por la tarde. La web está en [ttbikemalaga.com](https://ttbikemalaga.com). Esto es lo que hay debajo, lo que salió mal y lo que todavía no está fino.

En 2025 escribí una guía de [localhost a producción](/es/blog/publish-page). Aquella terminaba en Netlify. Esta es la segunda parte: un VPS, una base de datos, un CMS y un formulario que manda correos de verdad.

## La decisión incómoda: no WordPress

La opción obvia era WordPress. Lo pensé en serio. Hay un tema, un plugin de galería, un formulario y en una tarde tienes algo parecido.

El problema no era montarlo. Era mantenerlo. WordPress trae un ecosistema enorme y también una superficie enorme: plugins que se actualizan, temas que se rompen, comentarios que hay que moderar y un panel que mi padre tendría que aprender. Para una web con seis rutas y un puñado de páginas, me parecía demasiado barco para un charco.

Así que hice lo que probablemente no le recomendaría a todo el mundo: un CMS propio. Pequeño, con las cosas que él necesita y nada más. La web es Astro en modo servidor, con una base SQLite y un panel de administración. No hay Postgres, no hay Redis, no hay un CMS headless de esos que necesitan tres servicios para arrancar. Un fichero SQLite, un contenedor y Caddy delante.

Es una decisión con trampa. Si mañana la web crece, quiere una tienda, reservas o un blog con decenas de autores, el CMS propio se queda corto. Lo asumo. Para este caso, el contenido cabe en una tabla y el dueño solo necesita editar rutas, fotos y textos. Cuando el problema es pequeño, la herramienta pequeña gana.

## El stack

- **Astro 7 en modo servidor**, con el adaptador de Node. La home y las fichas de ruta leen de la base en cada petición, y el panel de administración necesita servidor. No era un blog estático.
- **SQLite** con `better-sqlite3`. El esquema se aplica al abrir la conexión, así que un fichero nuevo queda listo sin migraciones manuales. Para seis rutas y unas decenas de fotos, sobra.
- **Sharp** para las imágenes. Se suben fotos grandes y la web genera versiones en WebP y AVIF con varios anchos, `width`, `height` y `loading="lazy"`.
- **Docker Compose** con dos servicios: la app y Caddy. Caddy termina HTTPS, comprime y hace de proxy inverso.
- **Un VPS de Netcup** con Debian, 4 vCores, 8 GB de RAM y 160 GB de SSD. Es más máquina de la que necesita la web, pero también es el sitio donde quería aprender a montar esto.
- **Cloudflare solo como DNS**, sin proxy. Luego cuento por qué.
- **Zoho Mail** para recibir el correo del dominio y **Resend** para enviar el formulario. Son dos piezas distintas y las dos hacen falta.
- **restic** para las copias y un vigilante que comprueba la web.

No todo esto lo elegí el primer día. Algunas piezas llegaron después de romper algo.

## El CMS: que mi padre pueda editar sin miedo

El panel tiene rutas, páginas, galería y libro de visitas. Cada ruta tiene título, slug, provincia, municipio, tipo, dificultad, distancia, desnivel, fotos, mapa y un texto con un subconjunto de Markdown. El editor no acepta HTML libre: párrafos, listas, negrita, cursiva y enlaces con `https://` o rutas internas. Todo lo demás se escapa.

Hay tres cosas que parecen menores y me dieron más trabajo que el formulario:

**Los slugs.** Si mi padre cambia el título de una ruta, la URL no debería romperse. Las rutas antiguas se guardan en una tabla y responden con un 301 a la nueva. Suena simple hasta que te das cuenta de que el slug también cambia si cambia la provincia, y que dos triggers de SQLite tienen que mantener la tabla sin crear bucles.

**Las migraciones.** La semilla crea las rutas de partida, pero no puede pisar lo que él ya ha editado. Cada migración comprueba el valor original y solo actúa si sigue intacto. Si alguien cambió el texto desde el panel, no se toca. Es la diferencia entre actualizar la web y borrarle el trabajo a mi padre.

**El estado de borrador.** Una ruta puede estar publicada o en borrador. La web pública no la ve, el panel sí. Suena obvio, pero es la función que más usa. Publica cuando quiere, no cuando yo despliego.

Cuando la web tenía 206 tests, la suite tardaba lo que tardaba, pero me dejaba dormir. Ahora pasa de 250. No todos cubren el panel, porque las capas de VS Code y los formularios se prueban a mano, pero la parte que guarda y lee los Markdown sí está cubierta.

## El domingo que LaLiga tumbó la web

Al principio puse Cloudflare con proxy. Es lo que hace todo el mundo: caché en el borde, protección contra bots, HTTPS gratis. La web funcionaba.

Un domingo por la tarde dejó de cargar. Desde el wifi de casa y desde los datos del móvil. Mi primer pensamiento fue que Movistar estaba haciendo de las suyas. El VPS respondía, el certificado estaba bien y desde el propio servidor la web daba 200. Entonces no era el servidor.

Era LaLiga. Durante los partidos, España bloquea por DNS un montón de IPs de Cloudflare, y como Cloudflare comparte IPs entre miles de webs, nuestra web caía con ellas. No era un fallo de configuración. Era una decisión externa que nos había tocado de lado.

Lo arreglé quitando el proxy. Los registros A y AAAA apuntan directos al VPS, Cloudflare sigue gestionando el DNS y Caddy sirve la web con su certificado de Let's Encrypt. Perdí la caché en el borde, el Bot Fight Mode y el firewall que solo dejaba entrar a Cloudflare. Gané que la web funcione un domingo de partido.

No es la configuración más elegante. Es la que funciona en España. Si algún día vuelvo al proxy, sé que el problema puede volver.

## El correo: el VPS no puede mandar SMTP

El formulario de contacto tenía que enviar correos. Parecía fácil: una cuenta de Zoho, un SMTP y ya está.

El VPS no puede. Netcup bloquea los puertos 25, 465 y 587 de salida. Lo probé con Gmail, con Zoho y con un par de servicios más. Todos bloqueados. Los puertos alternativos de algunos proveedores sí abren, pero no quería montar la web sobre un puerto raro que un día deja de funcionar.

La solución fue separar recibir de enviar. Zoho recibe el correo del dominio por MX. Resend envía el formulario por API HTTPS. El VPS solo habla con `api.resend.com:443`, que sí está abierto. En el DNS hay un SPF que combina Zoho y Resend, DKIM para cada uno y un DMARC en `p=none` mientras miro los informes.

El formulario tiene honeypot, marca firmada, límite por IP y topes globales. No guarda el mensaje ni registra la IP en los logs. Si Resend falla, el visitante ve un error y el mensaje no se pierde en una cola invisible. Si mi padre no contesta, es porque no quiere, no porque el correo se haya quedado en el limbo.

La lección: autoalojar el correo es otro deporte. Recibir es fácil. Enviar con reputación, SPF, DKIM y DMARC es un mantenimiento que no quería para una web de seis rutas. Un servicio de envío por API es la pieza aburrida que prefiero.

## El login que funcionaba en local y no en producción

Este me tuvo entretenido una tarde. En local, el login del panel funcionaba. En producción, el POST se rechazaba con un error que no decía mucho.

Astro tiene una comprobación de origen (`checkOrigin`) para evitar CSRF. Detrás de Caddy, el host y el protocolo no eran los que Astro esperaba. La petición llegaba como `http://` o con un host interno, y Astro la trataba como si viniera de otro sitio. La solución fue declarar el dominio real en `allowedDomains`, con `protocol: 'https'`, y asegurarme de que Caddy pasa el host correcto.

El mismo día apareció el problema de la IP. Con Cloudflare y Caddy por delante, el límite de intentos de login y el antispam contaban la IP del proxy, no la del visitante. Caddy tiene que confiar solo en los rangos de Cloudflare y pasar `CF-Connecting-IP` como `X-Forwarded-For`. Astro lee la primera IP de esa cabecera. Si confías en cualquier proxy, cualquiera puede falsificarla.

Son cosas que no aparecen en localhost. Por eso conviene probar el login, el formulario y el límite de intentos en el dominio real antes de decir que la web está terminada.

## La auditoría de rendimiento: 29 fotos que nadie veía

En noviembre hice una auditoría de las 18 URLs públicas y la calculadora. Tres pasadas por página, móvil y escritorio, con Lighthouse y con Playwright. El resultado general era bueno: 35 de las 38 celdas de Lighthouse estaban en 98 o más. Pero había tres agujeros.

El primero era `/rutas/` en móvil: 75 de puntuación, 7 segundos de LCP y 40 peticiones. La causa era absurda. Las fichas de ruta están plegadas y dentro de cada ficha hay fotos. El navegador las descargaba aunque no se vieran. Eran 29 fotos, 1,14 MB, el 78,5 % del peso de la página en escritorio. La solución es no meter el `<img>` en el DOM hasta que se abre la ficha, con `<template>` o carga diferida de verdad. Está pendiente.

El segundo era `/eventos/`. El iframe de Google Calendar añadía 21 peticiones y unos 630 KB, el 75 % del peso de la página. En móvil elevaba el TBT a 685 ms. La solución es cargarlo solo al pulsar o cuando la sección se acerca a la pantalla. También está pendiente.

El tercero era `/el-tiempo/`. Si Open-Meteo y AEMET no responden, la página puede tardar 6 segundos en el primer visitante por dos timeouts de 3 segundos. Con caché caliente responde en 4 o 5 ms. La solución es bajar el timeout y enseñar un estado de "no hay datos" antes de bloquear la página.

También descubrí que la cabecera se servía a 1.000 px en móvil cuando bastaba con 750 px: 51,5 KB frente a 26,2 KB, y justo en el elemento LCP de seis URLs. Ese cambio es fácil y aún no está hecho.

La web no es lenta en general. Tiene tres sitios concretos donde se le va la vida. Esa es la diferencia entre mirar la nota media y mirar las páginas que la gente usa.

## Los backups y el vigilante

Hago copias periódicas de la base de datos y las fotos con restic y las compruebo con `restic check`. He restaurado una copia a un directorio temporal y comparado las tablas y las fotos. Funciona.

Para una web pequeña me sirve, pero todavía no cumple la regla 3-2-1.

El vigilante comprueba la web y avisa por Telegram si encadena varios fallos. También avisó en falso el día del bloqueo de LaLiga, porque comprobaba la web desde casa a través de Cloudflare. Ahora que no hay proxy, ese falso positivo no debería repetirse. Digo "debería" porque los avisos nunca son tan fiables como uno cree.

## Lo que todavía no está bien

- Las fotos ocultas de `/rutas/` y el iframe de `/eventos/` siguen sin optimizar.
- La cabecera de 1.000 px en móvil sigue ahí.
- El bloque de fotos de la home funciona, pero con una sola foto queda pequeño y pegado a la izquierda.
- El revisor visual de devflow solo mira los primeros 900 px de la página. Nos hizo pensar que un bloque de la portada no existía cuando sí existía. Eso es un problema de la herramienta, no de la web, pero me costó un rato.
- DMARC sigue en `p=none`. Endurecerlo a `quarantine` es una tarea para cuando los informes estén limpios.
- No hay un repositorio remoto del código. Es la deuda más grande de todo el proyecto.
- Los acuerdos de tratamiento de datos de Resend, Zoho y Cloudflare no los he revisado con calma.

## Lo que me llevo

La web de mi padre no es un portfolio. Es una herramienta de trabajo. Esa diferencia me ha cambiado la forma de programar. Cuando algo falla, no falla una demo: falla el sitio donde alguien mira si hay salida el domingo.

Aprendí que un CMS propio puede ser la decisión correcta si el problema es pequeño y estable, y una trampa si el problema crece. Aprendí que SQLite es suficiente para muchas más cosas de las que la gente admite. Aprendí que Cloudflare no siempre es la respuesta, sobre todo si tu país bloquea sus IPs los domingos. Y aprendí que el dueño de la web es el mejor QA: si no puede publicar una ruta sin llamarme, el CMS ha fallado, aunque los tests estén verdes.

Todavía quedan cosas. Las iré contando aquí.

## Échale un vistazo a la web

En [ttbikemalaga.com](https://ttbikemalaga.com/) puedes ver las rutas, sus mapas y las fotos de las salidas. Si entras desde el móvil, prueba a buscar una ruta que harías. Si te cuesta encontrar el mapa o saber cómo es el recorrido, cuéntamelo.
