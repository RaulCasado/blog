---
title: 'Me hice un OSINT a mí mismo: lo que encontré y lo que hice con ello'
description: 'Una auditoría de privacidad con mis propios datos: 22 repositorios, dos correos, un alias de gaming, tres brechas y un dominio caducado. Lo que salió, lo que borré y lo que no se puede borrar.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/osint-cover.jpg'
heroImageAlt: 'Una huella dactilar sobre un ratón de ordenador, símbolo de la identidad digital'
tags: ['security']
lang: 'es'
---

Hace unas semanas me puse a buscar mi propio nombre en Google como lo haría un desconocido. No para ver qué sale, sino para saber qué hay. Tengo GitHub, LinkedIn, un blog, un currículum descargable y unos cuantos años de cuentas antiguas. Quería saber si además de eso había cosas que no controlaba.

Esto es lo que encontré, lo que hice y lo que aprendí. No voy a poner mis datos personales, porque el post no va de ellos. Va de lo que cualquiera puede encontrar cuando tiene tu correo y una tarde libre.

## Cómo lo hice sin hacer nada raro

No usé nada ilegal. Todo fue con mis propias cuentas, fuentes públicas y herramientas de código abierto. Cuando una web pedía una verificación humana, la hacía yo o la dejaba. No intenté saltarme un captcha, no accedí a datos de otras personas y no compré una filtración.

La lista de comprobaciones fue esta:

- Buscar mi nombre completo, mi DNI, mis dos correos y mi teléfono en buscadores.
- Mirar el BOE, el BORME y directorios de empresas y autónomos.
- Revisar mi GitHub público, incluido el historial de commits de los 22 repositorios.
- Comprobar mis correos en Have I Been Pwned, a mano, porque el servicio tiene un captcha.
- Cruzar los resultados con las exportaciones de DeHashed que ya tenía de una revisión anterior.
- Pasar mis correos por Holehe y mis alias por Maigret.
- Lanzar un SpiderFoot contra mi propia web y un PhoneInfoga contra mi propio teléfono.
- Revisar los accesos OAuth de Google y las contraseñas guardadas en el navegador.

La parte más importante fue la última: revisar lo que yo mismo había autorizado sin acordarme.

## Lo que ya sabía: mi huella profesional

Si buscas mi correo profesional, llegas a mi GitHub, a mi web, a LinkedIn y a un currículum en PDF. En el GitHub está mi nombre, mi ciudad, mi formación, mi empleador y mi stack. En LinkedIn está todo eso y un historial más largo.

Esto no es una filtración. Es marca personal. Lo hice a propósito porque quiero que me encuentren cuando alguien busca un desarrollador. Pero también significa que cualquiera que tenga mi correo puede correlacionar mi identidad completa en dos clics. No hay anonimato posible, y eso es una decisión que tomé sin pensar demasiado cuando empecé.

Lo que sí me sorprendió fue encontrar un dominio personal antiguo, de esos que regalaban a estudiantes, todavía indexado en Google. El dominio ya no existía, pero la página seguía en caché con mi nombre y un "about me". No era un dato nuevo, pero era una puerta abierta a que alguien lo registrara y lo usara para suplantarme. Intenté recuperarlo, no pude, y lo dejé ir. El contenido ya era público en otros sitios y el impacto era bajo. Aun así, aprendí que los dominios también caducan y que Google no se olvida tan rápido.

## Lo que no sabía: el correo viejo

Mi correo profesional estaba limpio en Have I Been Pwned. Cero brechas. Ese fue un buen momento.

Mi correo antiguo de gaming no. Aparecía en tres brechas. Una era un agregado de direcciones sin contraseña. Otra era un foro antiguo de videojuegos con nombre, fecha de nacimiento y un hash de contraseña débil. La tercera era la que me hizo levantar de la silla: un listado de credential stuffing, es decir, una combinación de correo y contraseña que ya se había usado para intentar entrar en otras cuentas.

No era una filtración catastrófica. No había DNI, ni dirección, ni datos bancarios. Pero era una contraseña que yo había reutilizado en algún sitio, y eso es lo que convierte una brecha vieja en un problema actual. La cambié, la comprobé en Pwned Passwords y revisé que no estuviera en ninguna otra cuenta. También activé el segundo factor en las cuentas que lo permitían.

La lección no es "cambia la contraseña". Eso ya lo sabía. La lección es que una cuenta que ya no usas sigue siendo tuya, y sigue siendo un punto de entrada.

## Los 22 repositorios de GitHub

Esta parte me daba miedo. Cloné mis 22 repositorios públicos, con todo el historial, y los escaneé buscando claves de AWS, tokens, claves privadas, cadenas de conexión y ficheros `.env`.

Resultado: cero secretos. Cero ficheros `.env` en todo el historial. El único hallazgo fue una clave pública SSH en un ejercicio de 42, que es exactamente lo que parece: una clave pública, no privada. No sirve para entrar en ningún sitio.

Dormí mejor esa noche. No porque sea un genio de la seguridad, sino porque el historial de Git es un sitio donde la gente deja cosas sin querer y yo no lo había hecho.

## El teléfono: aburrido, que es lo que quieres

Busqué mi número en los directorios de spam españoles. En dos accesibles no aparecía. En el tercero, el sitio me bloqueó por navegación automatizada y no intenté sortearlo. En buscadores tampoco estaba indexado.

Eso es aburrido. En una auditoría de privacidad, aburrido es bueno.

## El alias de gaming: la separación que creía tener

Durante años usé un alias para videojuegos, foros y cosas frikis. Mi idea era mantenerlo separado de mi identidad profesional. No lo conseguí del todo.

Un agregador tipo IDCrawl devolvía un montón de perfiles con mi alias. La mayoría eran ruido, gente con nombres parecidos o cuentas que no tenían nada que ver. Pero Maigret encontró dos perfiles con el alias exacto, uno de ellos con un nombre que me identificaba. Ninguno tenía datos catastróficos, pero la separación que yo creía que existía no era tan limpia.

No borré todo. Revisé qué seguía usando, qué no y qué merecía la pena mantener. La conclusión es que un alias no es un anonimato. Es una etiqueta. Si lo usas durante años, acaba pegándose a ti.

## LinkedIn: la puerta que estaba abierta

LinkedIn tenía activado el descubrimiento por correo y por teléfono. Eso significa que cualquiera que tuviera mi email o mi número, aunque los hubiera sacado de una brecha, podía encontrar mi perfil completo. No era un fallo de LinkedIn. Era una opción que venía así y que yo nunca había mirado.

La cambié a "solo visible para mí" y "nadie", respectivamente. También restringí la visibilidad del email del perfil y desactivé que mis contactos pudieran exportarlo. Son tres ajustes que se hacen en cinco minutos y que reducen bastante la superficie.

Hay una cosa que decidí no cambiar: el empleador en GitHub. Está más detallado en LinkedIn, que es donde de verdad importa para un proceso de selección. Ocultarlo solo en GitHub no reducía el riesgo real, solo me daba la sensación de hacer algo.

## La casa también cuenta

Mientras revisaba mi identidad digital, miré el router. Tenía dos puertos reenviados al servidor de casa para servicios que ya no necesitaban estar expuestos. Los dos llevaban ahí más tiempo del que quería admitir. Los cerré y cambié la contraseña del router.

También aparecieron tres dispositivos "unknown" conectados al WiFi. La primera reacción es pensar que alguien se ha colado. Identifiqué las MAC: un enchufe Tuya, la tele y un móvil con MAC aleatoria. No había intruso. Había una casa moderna con aparatos que no se identifican bien. Aun así, aprendí que la privacidad no termina en los perfiles: un puerto abierto en el salón vale más que muchos correos antiguos.

## Los accesos que había olvidado

Revisé los accesos OAuth de Google. Había una app de un evento, un contador de la Google I/O, con permiso para leer mi cuenta. No tenía nada malo, pero era un proyecto de un desarrollador anónimo, alojado en un dominio de Firebase y sin mantenimiento. No la necesitaba. La revoqué.

También miré las contraseñas guardadas en el navegador. Ahí aparece la vida digital de uno: cuentas de Microsoft antiguas, un dominio de estudiante, un portal de empleo. La mayoría eran legítimas y de bajo riesgo. El problema no es cada una por separado, sino la suma. Cada cuenta antigua es un punto más de correlación.

## Lo que pedí borrar

Con los datos en la mano, hice tres solicitudes de supresión por RGPD:

- A un broker de datos que tenía un registro mío con nombre y empresa.
- A otro que lo tenía con nombre parcial y datos enmascarados.
- A un portal de empleo donde había subido el currículum años atrás.

También revisé mi CV público. No tenía datos sensibles innecesarios, así que lo dejé como estaba. No todo consiste en borrar. A veces consiste en decidir qué merece la pena mantener.

La cuenta antigua de Facebook es otro capítulo. Encontré un perfil que ya no usaba, conseguí recuperarlo y pedí la eliminación. Facebook da 30 días para cancelar la solicitud, así que lo apunté en el calendario y no volví a iniciar sesión. Si vuelves a entrar durante ese plazo, puedes cancelar sin querer la eliminación. Es una trampa fácil de pisar.

## Lo que no se puede borrar

Hay cosas que no se pueden eliminar. Tu nombre en el BOE si sales en una lista, tu historial público de GitHub, una mención en la web de un antiguo cliente, una foto que subió otra persona. La privacidad no es un botón de borrar. Es una gestión de superficie.

Lo que sí puedes hacer es reducir lo que depende de ti:

- Usa contraseñas distintas y un gestor de contraseñas.
- Activa el segundo factor en el correo y en las cuentas importantes.
- Revisa cada seis o doce meses qué cuentas siguen vivas.
- Mira los accesos OAuth y las contraseñas guardadas en el navegador.
- Separa el correo profesional del de gaming, pero asume que la separación no es perfecta.
- No publiques tu teléfono, tu DNI ni tu dirección si no hace falta.
- Si una web te pide datos para un servicio que no vas a usar, no los des.

Y una cosa más: no hagas OSINT sobre otras personas sin una base legal y su consentimiento. Esto lo hice sobre mí. Si lo haces sobre alguien que no te lo ha pedido, no es una auditoría, es otra cosa.

## Lo que me llevo

La conclusión más útil es que lo peligroso casi nunca es espectacular. No fue un hacker en una habitación oscura. Fue una contraseña reutilizada, un correo viejo, un dominio caducado y una opción de LinkedIn que venía marcada por defecto.

También aprendí que la huella profesional no es un accidente. Yo la construí. Me gusta que me encuentren, pero ahora sé exactamente qué se ve cuando alguien me busca. Esa diferencia entre "creo que sé" y "lo he comprobado" es toda la auditoría.

Y una cosa que casi me pasa a mí: el informe también puede filtrar. Yo sustituí los datos por marcadores en el texto, pero se me colaron URLs con el teléfono y correos en una tabla. Si publicas una auditoría, revisa las URLs, las cabeceras, los nombres de fichero y las capturas, no solo los párrafos.

Si nunca te has buscado, hazlo. No hace falta contratar a nadie. Con una tarde, tus propias cuentas y un poco de paciencia se aprende bastante. Y si encuentras algo que no te gusta, casi siempre hay algo que puedes hacer, aunque no sea borrarlo todo.

*Foto de portada: [Immo Wegmann en Unsplash](https://unsplash.com/photos/white-and-gray-magnifying-glass-raLWowGMCWw), bajo la [licencia Unsplash](https://unsplash.com/license).*
