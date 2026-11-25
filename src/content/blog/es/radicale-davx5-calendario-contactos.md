---
title: 'Radicale y DAVx⁵: el calendario se sincronizaba, pero el aviso no llegaba'
description: 'Separar servidor, sincronización y aplicación de calendario permitió encontrar por qué una cita podía llegar al móvil sin entregar su aviso. Lo que probé con Radicale, DAVx⁵ y Fossify.'
pubDate: '2026-10-25'
heroImage: '../../../assets/blog/radicale-agenda-stock.webp'
heroImageAlt: 'Agenda abierta con un calendario mensual y recordatorios escritos junto a un rotulador amarillo'
tags: ['linux', 'devops']
lang: 'es'
---

El evento estaba en el móvil y el recordatorio también. Esperamos a la hora que tocaba y la notificación no apareció.

Hasta ahí había comprobado que mi servidor recibía calendarios y contactos, y que DAVx⁵ se los llevaba a Android. Me faltaba una pieza: que la aplicación de calendario usara esos datos para avisar.

El 25 de octubre le había pedido a Claude alternativas autoalojadas para calendario, contactos y notas. Buscaba aplicaciones que pudiera usar desde el teléfono y aprovechar el servidor donde ya tenía mis servicios. A Nextcloud lo dejé fuera de la comparación: las fotos estaban en Immich y prefería empezar con algo pequeño. Aquí cuento el despliegue de calendario y contactos, desde las pruebas con datos desechables hasta la importación posterior de Google.

## Quién guarda la cita y quién tiene que avisar

**Radicale** es el servidor que conserva calendarios y libretas de contactos. Los clientes hablan con él mediante dos protocolos: **CalDAV** para calendarios y **CardDAV** para contactos. Son acuerdos sobre cómo consultar y modificar recursos.

Los eventos se guardan como archivos `.ics` y los contactos como vCard, normalmente `.vcf`. Una cita puede llevar inicio, fin y recordatorio, pero para que llegue al móvil y suene el aviso hacen falta más piezas.

**DAVx⁵** conecta esos protocolos con los proveedores de datos de Android, que son los almacenes del sistema donde miran las aplicaciones. La app con la que veo el mes no habla directamente con mi servidor: lee el calendario que DAVx⁵ ya ha sincronizado.

En mi instalación quedaron cuatro responsabilidades:

1. Radicale conserva los datos en el servidor.
2. DAVx⁵ los intercambia con Android.
3. Los proveedores de calendario y contactos los mantienen en el dispositivo.
4. Las aplicaciones los muestran y editan; la de calendario programa además sus avisos.

La [introducción de DAVx⁵](https://www.davx5.com/manual/introduction.html) explica esa separación, y a mí me sirvió para el diagnóstico: si el evento ya estaba en Android, tocaba seguir su recorrido hasta la aplicación que debía notificar.

Después de elegir Radicale todavía pregunté si aquello era para calendario, para contactos o para las dos cosas. Era para las dos. Tantos nombres en la comparativa no me habían dejado clara la arquitectura.

## Por qué empecé por Radicale

Miramos Radicale, Baïkal, Davis, Xandikos y EteSync. La selección inicial salió de la documentación; el servicio que desplegamos y medimos fue Radicale.

Me encajaba como servicio pequeño que guarda archivos y sigue la estructura Docker del resto del servidor. Su [interfaz web](https://radicale.org/) sirve para administrar colecciones, por ejemplo crear una libreta o un calendario. Para consultar el mes o editar contactos seguiría usando clientes.

Baïkal era la más fácil de situar: trae administración web y su [instalación](https://sabre.io/baikal/install/) usa PHP, servidor web y una base de datos, que puede ser SQLite. Si ya tuviera ese stack o necesitara esa administración, sería una opción a valorar. Aquí preferí empezar con el servicio de archivos que me resolvía lo inmediato.

Davis y Xandikos se quedaron como alternativas investigadas, sin pruebas propias con mis clientes. EteSync planteaba otra decisión: cifrado de extremo a extremo, de modo que ni el servidor pudiera leer el contenido. No llegamos a probar si encajaba.

La opción que elegí no tiene ese cifrado de extremo a extremo. HTTPS protege el transporte y la red privada limita el acceso, pero los datos pasan por Radicale. Si algún día necesito que el servidor no los conozca, tendré que replantear la arquitectura.

Tampoco medimos el consumo de todas las alternativas. Lo que me llevó a Radicale fue el encaje; la comparación no era una carrera de rendimiento entre servidores.

## El despliegue y las primeras comprobaciones

Le pedí a Claude que lo montara siguiendo la estructura de los contenedores que ya tenía y que mirase si el firewall podía estorbar.

Quedó desplegado **Radicale 3.9.0**, con la imagen construida desde el proyecto. Los datos y la configuración viven en almacenamiento persistente, fuera del contenedor: si recreo el programa, la agenda debería seguir ahí.

El acceso quedó en la red privada de Tailscale, una *tailnet* entre mis dispositivos. Tailscale Serve ponía la entrada HTTPS y el certificado hacia el servicio local, y Radicale seguía llevando su autenticación y sus permisos. No hacía falta publicar la agenda en internet para usarla desde el teléfono.

En reposo rondaba **30 MiB de RAM**. Comprobamos que sin credenciales o con una contraseña incorrecta respondía `401`, y que con credenciales válidas devolvía un `207` al consultar recursos con `PROPFIND`. En DAV, esa petición pide propiedades y puede traer un estado por recurso.

Desde el portátil funcionaban el certificado y el acceso privado; la vía directa que probamos desde la LAN rechazaba la conexión. Son pruebas puntuales: no pudimos leer toda la configuración del firewall porque pedía contraseña.

Con eso tenía un servidor accesible y la autenticación funcionando. Faltaba validar el cliente y los avisos.

## Configurar Android exige elegir la cuenta correcta

Instalé DAVx⁵, configuramos la cuenta y creé un calendario y una libreta. Después hay que seleccionar las colecciones y activar la sincronización. Si el cliente deja una colección desmarcada, aunque exista en el servidor, no se descarga.

También importa dónde guardo lo que creo. Un contacto que añado a una cuenta local o de Google no pasa por eso a ser un contacto de DAVx⁵. Para probar la subida elegimos a propósito la cuenta de destino.

El móvil lleva HyperOS, así que revisamos los permisos de calendario, contactos y notificaciones, y también lo de batería e inicio automático. Dejé DAVx⁵ sin restricciones de batería y comprobé el autoinicio.

Los permisos y el trabajo en segundo plano son cosas distintas: poder leer el calendario no significa que el sistema vaya a dejar que la sincronización corra a tiempo. Durante los ensayos usamos «Sincronizar ahora», que sirve para montar el recorrido, pero todavía teníamos que verlo funcionar sin tocar nada.

## Las pruebas de ida, vuelta y borrado

Antes de importar mis datos trabajamos con elementos desechables:

| Prueba | Resultado observado |
| --- | --- |
| Evento y contacto creados en el servidor | Llegaron a las cuentas correspondientes del móvil |
| Evento y contacto creados en la cuenta DAVx⁵ del móvil | Aparecieron como `.ics` y `.vcf` en Radicale |
| Revisión del horario | La zona `Europe/Madrid` y las horas se conservaban correctamente |
| Borrado de elementos de prueba en el servidor | Se propagó al móvil al sincronizar |

Eso es **sincronización bidireccional**: los cambios viajan desde cualquiera de los dos lados. Un evento que estuviera en ambos sitios pero una hora desplazado seguiría estando mal, así que también miramos la hora.

En nuestro ensayo quitamos archivos del almacén de prueba. Si repites la comprobación, usa una colección aparte y borra solo su evento o su contacto desde un cliente. No hace falta tocar el almacenamiento interno de una agenda real para ver si el borrado se propaga.

El borrado también enseñó el límite de la sincronización como red de seguridad: un error viaja igual de bien. Una copia tiene que servir para recuperar una versión anterior aunque los demás dispositivos ya hayan recibido el cambio.

## Aislar el fallo del recordatorio

La primera prueba con aviso la hicimos con Google Calendar. El evento había llegado y el recordatorio estaba registrado, pero la notificación no salió. La causa exacta se quedó sin diagnosticar.

Decidí probar **Fossify Calendar**, instalada desde F-Droid, que es un repositorio de aplicaciones para Android. Empezamos con un evento creado en el propio móvil, sin servidor. Así sacábamos del ensayo a Radicale y DAVx⁵: quería saber si esa app era capaz de notificar en aquel estado del teléfono.

El evento local sí notificó. Faltaba ver si Fossify recogía el calendario remoto.

Al principio solo enseñaba su calendario local. Los permisos ya estaban, pero faltaba activar **Ajustes → CalDAV → Sincronizar CalDAV** y elegir el calendario del sistema que alimentaba DAVx⁵.

Durante el diagnóstico yo había interpretado ese ajuste como una segunda conexión directa a Radicale. La prueba me corrigió: Fossify reutilizaba los datos de Android. No hacía falta otro camino de sincronización; la app solo tenía que leer la cuenta correcta.

Repetimos el recorrido completo: crear un evento en Radicale, descargarlo con DAVx⁵, abrirlo en Fossify y ver si programaba su aviso. La **notificación apareció alrededor de las 21:59, hora de Madrid**.

## La importación posterior y los eventos que parecían faltar

Después de esa batería importamos una exportación de Google a las colecciones de Radicale. Desde el móvil revisamos la libreta de contactos y los eventos recientes.

Al comparar calendarios, Android enseñaba menos eventos que el servidor. Parecía una pérdida de datos, pero el hueco coincidía con la **ventana histórica configurada de DAVx⁵, de 90 días**. Los eventos anteriores seguían en Radicale; simplemente quedaban fuera del intervalo que se había descargado el teléfono.

El conteo solo vale si comparas el mismo conjunto. Antes de reimportar y montar duplicados, hay que mirar si el cliente está filtrando por fechas o si de verdad faltan archivos en el destino.

Esa importación no significa que la migración esté terminada. Aquí no he confirmado la retirada de Google ni que todos los casos complejos hayan quedado bien: recurrencias, cumpleaños, grupos, fotografías y calendarios auxiliares necesitan sus propias pruebas. Tampoco sustituye al ensayo del recordatorio con el móvil sin tocar.

## Los dos tiempos de espera que todavía importan

En la prueba que sí notificó, **abrimos Fossify** para que cargara el evento y programara la alarma. La configuración que vimos tenía una actualización periódica de dos horas.

Así que hay dos pasos que pueden meter espera: DAVx⁵ descarga el evento y la app de calendario lo procesa para programar el aviso. Que el primero funcione no marca el tiempo que tardará el segundo.

Una cita de la semana que viene da margen; otra creada desde el portátil diez minutos antes podría llegar demasiado tarde a la aplicación que tiene que avisar. Que funcionara al abrirla a mano no resuelve ese caso.

Esta es la prueba que falta, y cualquiera puede adaptarla, siempre sobre un calendario de ensayo:

1. Crear desde otro dispositivo un evento sin datos personales, con hora y recordatorio definidos; por ejemplo, para dentro de 30 minutos, con aviso cinco minutos antes.
2. Anotar la hora de creación y decidir de antemano qué retraso sería aceptable.
3. Dejar el móvil como se usaría normalmente, sin abrir DAVx⁵ ni Fossify ni forzar la sincronización.
4. Observar si aparece el aviso y a qué hora. Después comprobar si el evento llegó al proveedor de Android, para distinguir descarga de programación.
5. Repetir tras reiniciar y al cambiar de red.

Es un protocolo propuesto, no una batería ya superada. Y una sola notificación no marca una latencia máxima: el caso que me interesa es el evento remoto reciente mientras el teléfono trabaja por su cuenta.

## Qué me convence del montaje y qué sigue pendiente

Radicale resolvió el almacenamiento y DAVx⁵ llevó contactos y eventos entre el servidor y Android. La importación posterior añadió datos reales, y dar con el límite de 90 días evitó que confundiera un filtro del cliente con una pérdida en el servidor.

Fossify llegó a entregar un aviso, pero solo he probado ese recorrido abriendo la aplicación. Por eso todavía no puedo tratar el calendario como sustituto fiable para recordatorios urgentes creados desde otro dispositivo.

La **copia de seguridad sigue pendiente**. La idea es guardar datos y configuración fuera del disco del servicio y probar una restauración. Mientras no haya una copia que se pueda recuperar, tener varios dispositivos sincronizados mantiene el mismo riesgo de borrado propagado.

Para alguien con un servidor propio, Android y una agenda personal, esta separación deja elegir servidor y aplicaciones por separado y localizar dónde falla el recorrido. También obliga a mantener permisos, sincronización en segundo plano y copias. Si buscas invitaciones, agenda web integrada o garantías de aviso que no tengas que comprobar y mantener, lo que he probado aquí se queda corto.

Antes de confiarle esos recordatorios me quedan dos tareas concretas: repetir el ensayo remoto sin tocar el móvil y recuperar una copia en un entorno aparte. Esas dos decidirán si el montaje encaja en mi día a día.

*Foto de portada: [Estée Janssens en Unsplash](https://unsplash.com/photos/white-planner-with-pen-on-top-mO3s5xdo68Y), bajo la [licencia Unsplash](https://unsplash.com/license). Fotografía de archivo sobre calendarios y recordatorios.*
