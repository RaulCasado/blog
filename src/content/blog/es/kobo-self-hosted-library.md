---
title: 'Cómo convertí mi Kobo en el cliente de mi biblioteca autoalojada'
description: 'De quitar recomendaciones de la pantalla de inicio a montar dos flujos de lectura: KEPUB en Nickel para libros y CBZ por OPDS en KOReader para manga y cómic. Copias, decisiones, comandos y verificaciones reales.'
pubDate: '2026-09-13'
heroImage: '../../../assets/blog/kobo-library-cover.jpg'
heroImageAlt: 'Un lector de tinta electrónica mostrando una página de cómic en blanco y negro'
tags: ['linux', 'devops']
lang: 'es'
featured: false
---

## Todo empezó por dos tarjetas que no quería ver

Vale, mi Kobo funcionaba bien. Sincronizaba los libros del servidor, abría rápido y la batería aguantaba lo que se espera de un lector de tinta electrónica. El problema era mucho menos dramático, de los que dan un poco de vergüenza contar: cada vez que volvía a Inicio me enseñaba recomendaciones de la tienda, Kobo Plus y libros relacionados que no había pedido.

También tenía dos pestañas que no usaba, Libretas y Descubrir. Yo solo quería una pantalla limpia, un acceso directo a mi biblioteca y una forma cómoda de leer manga y cómics sin llenar el aparato. Nada del otro mundo, ¿no?

La lista de opciones creció mientras hablaba con Copilot. NickelMenu, KOReader, perfiles de lectura, orientación, EPUB, KEPUB, CBR, CBZ, OPDS y KoboPatch. En algún punto dejé de arreglar dos tarjetas molestas y me puse a diseñar cómo quería que el Kobo encajase en mi servidor doméstico. Cosas que pasan.

Había una condición que no estaba dispuesto a negociar: **todo tenía que ser reversible**. No quería sustituir el lector original, perder la sincronización que ya funcionaba ni aplicar un parche binario a ciegas porque una web hubiese reconocido el modelo.

Bueno, pues así quedó: dos lectores en el mismo aparato. Nickel, el software original de Kobo, sigue llevando las novelas y el ensayo. KOReader se ocupa del contenido fijo basado en imágenes. Y el servidor sigue siendo la única biblioteca.

## La conversación era una pista, no una prueba

Copilot hizo una primera exploración que me sirvió. Identificó el dispositivo como un Kobo Libra Colour N428 con firmware `4.45.23792`, preparó las copias iniciales, instaló un salvapantallas personalizado y ajustó la lectura nocturna. Me quedé con STIX Two Text, el tamaño en 29 y la luz frontal en 15. También me explicó a grandes rasgos en qué se diferencian NickelMenu, KOReader y KoboPatch.

Pero lo valioso de aquella conversación eran mis dudas. La instalación era lo de menos. Me preocupaba romper la sincronización con el servidor, perder la tienda oficial, llenar los 32 GB con cómics y acabar manteniendo un firmware modificado cada vez que Kobo publicase una actualización.

Exporté el chat completo a Markdown y ese archivo se convirtió en la especificación del trabajo. Antes de volver a tocar el dispositivo, revisé cada afirmación importante contra el estado real del Kobo, la configuración del servidor y los proyectos oficiales.

Y hacía falta. Un asistente puede proponerte una combinación razonable de herramientas y colarse en una versión, en una ruta o en el alcance de una opción experimental. Lo de "esto es reversible" tampoco vale de mucho si no hay una copia comprobada y una secuencia concreta para volver atrás.

Las fuentes que sobrevivieron a esa revisión fueron:

- [NickelMenu](https://pgaskin.net/NickelMenu/), que añade acciones y menús sin parchear directamente los archivos del sistema.
- [NickelHome](https://github.com/nicoverbruggen/NickelHome), que oculta widgets concretos de la pantalla de Inicio.
- [KOReader](https://github.com/koreader/koreader), que mantiene un paquete específico para Kobo y documenta su instalación en estos dispositivos.
- [Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated), que ya gestionaba mi biblioteca, la ingesta y Kobo Sync.

KoboPatch se quedó fuera de la primera fase. No encontré un conjunto de parches que declarase soporte exacto para aquel firmware. Que una herramienta web reconozca tu lector no significa que tenga parches preparados para sus binarios. Preferí montarlo con piezas que pudiera quitar por separado.

## Una copia no cuenta hasta que se verifica

El Kobo aparece en Linux como una unidad FAT. Copiarla con `rsync` era lo fácil. Lo que me importaba era saber si la copia contenía lo mismo que el dispositivo y si su base de datos se podía abrir.

El procedimiento equivalente fue este, con rutas genéricas:

```bash
rsync -a --info=progress2 '<KOBO_MOUNT>/' '<BACKUP_DIR>/'

find '<BACKUP_DIR>' -type f -print0 \
  | sort -z \
  | xargs -0 sha256sum > '<BACKUP_MANIFEST>'

sha256sum --check '<BACKUP_MANIFEST>'
sqlite3 '<BACKUP_DIR>/.kobo/KoboReader.sqlite' 'PRAGMA quick_check;'
```

La copia nueva tenía 270 archivos y ocupaba unos 138 MB. Todos los SHA-256 coincidieron y SQLite devolvió `ok`.

Hay un detalle que se pasa por alto con facilidad. Al abrir una base SQLite pueden aparecer archivos temporales `-wal` y `-shm`. No estaban en el origen, así que esperé a cerrar la conexión y los quité de la copia. El inventario volvió a los mismos 270 archivos.

Puede sonar a obsesión, y un poco lo es, pero todo esto importa el día que toca restaurar. Un directorio llamado `backup` no demuestra que sus ficheros estén completos. Un manifiesto comprobado y un `quick_check` sí te dan una base bastante mejor.

## Tres herramientas, tres trabajos distintos

La solución dejó de parecer un "mod de Kobo" en cuanto separé las responsabilidades.

**NickelMenu** es el lanzador. Añade accesos al menú original: abrir la biblioteca web, cambiar el Wi-Fi, girar la pantalla, dormir, reiniciar, ir a Mis libros o arrancar KOReader. No sustituye a Nickel y no convierte formatos.

**NickelHome** toca la composición de Inicio. Su trabajo es esconder las tarjetas promocionales que NickelMenu no controla.

**KOReader** es otro lector. Lo abro cuando quiero manga, cómic o PDF y lo cierro cuando quiero volver a Kobo. Tiene navegador OPDS, recorte, zoom y perfiles por carpeta.

La barra inferior quedó así:

```text
Inicio · Libros · Actividad · Utilidad
```

Dentro de Utilidad dejé accesos a la biblioteca del servidor, KOReader, libros, colecciones, estadísticas, Wi-Fi, orientación, reposo y reinicio. Con dos acciones más recupero las tarjetas y las pestañas sin desinstalar nada.

La parte relevante de NickelHome es pequeña:

```text
nhm_enabled:1
hide_home_row1col2_enabled:1
hide_home_row2col2_enabled:1
hide_home_row3_enabled:1
```

Estas posiciones dependen de la versión de la interfaz, así que no las copié y me olvidé del tema. Reinicié, reconecté el Kobo y leí el log de NickelHome. El mod confirmó que había cargado en `4.45.23792` y que había ocultado las tres zonas esperadas. Después miré la pantalla con el aparato en la mano.

## Preparar el paquete antes de preparar el susto

Descargué versiones concretas y guardé los archivos fuente junto a un manifiesto:

- NickelMenu 0.6.0.
- NickelHome 0.6.
- KOReader 2026.07.1.

El paquete de Kobo de KOReader 2026.07.1 está en las [releases oficiales](https://github.com/koreader/koreader/releases/tag/v2026.07.1). La documentación de [instalación en Kobo](https://github.com/koreader/koreader/wiki/Installation-on-Kobo-devices) también avisa de que Nickel puede intentar indexar directorios ocultos desde el firmware 4.17.

Para evitarlo añadí esto a la sección `[FeatureSettings]` de la configuración del Kobo:

```ini
ExcludeSyncFolders=(\.(?!kobo|adobe).+|([^.][^/]*/)+\..+)
```

NickelMenu y NickelHome traían cada uno su `KoboRoot.tgz`. Inspeccioné los dos, fusioné el contenido y generé un solo paquete de actualización. KOReader se copió en `.adds/koreader`. Dentro no había ningún binario de KoboPatch.

El despliegue siguió el mecanismo normal de actualización del lector:

```bash
cp '<MERGED_KOBOROOT>' '<KOBO_MOUNT>/.kobo/KoboRoot.tgz'
rsync -a '<PAYLOAD>/.adds/' '<KOBO_MOUNT>/.adds/'
sync
udisksctl unmount -b '<KOBO_DEVICE>'
udisksctl power-off -b '<KOBO_DEVICE>'
```

Al reconectarlo, `KoboRoot.tgz` ya no estaba. Era lo esperado: el actualizador se lo había comido. Conté los archivos de KOReader, revisé las configuraciones y leí el log de NickelHome. Hasta que no vi ese log, no me quedé tranquilo. Solo entonces di la instalación por buena.

## EPUB, KEPUB, CBR y CBZ sin la sopa de siglas

Esta parte me lió más que la instalación, en parte porque los nombres parecen de la misma familia y no lo son.

Un **EPUB** contiene texto adaptable. Si subo el tamaño de la letra, los párrafos se vuelven a componer. Es el archivo normal que descargo y subo al servidor.

Un **KEPUB** sigue siendo ese libro, pero preparado para el motor de Kobo. Se lleva mejor con los capítulos, las estadísticas, el tiempo restante y otras funciones del lector. CWA conserva el EPUB y genera una copia KEPUB. Kobo Sync le ofrece esa copia al lector nativo.

Un **CBR** suele ser un RAR lleno de imágenes. Un **CBZ** suele ser un ZIP lleno de imágenes. Cada imagen es una página. Cambiar el tamaño de la letra no tiene sentido, porque la letra forma parte del dibujo.

Y **CWA** no es un formato. Son las siglas de Calibre-Web-Automated, el servicio que vive en el servidor.

Mi flujo normal quedó intacto:

```text
Windows -> almacenamiento portátil -> portátil -> CWA recibe EPUB
                                             -> conserva EPUB
                                             -> genera KEPUB
                                             -> Kobo Sync
                                             -> Nickel
```

Para manga y cómics añadí otro:

```text
RAR o CBR -> validar -> CBZ -> CWA -> OPDS -> KOReader
```

El manga no lo convertí a KEPUB. El CBZ conserva las páginas, es fácil de inspeccionar y KOReader puede recortarlo y ajustar la dirección de lectura.

## Los CBR que no eran CBR

La primera prueba real llegó en dos RAR. Uno tenía una colección de cómics y el otro, tres tomos de manga. Entre los dos sumaban 124 archivos interiores.

`7z` pudo leer casi todo, pero se quejó de un método no soportado en 17 elementos del paquete grande. Tampoco instalé otro descompresor en el sistema por una tarea puntual. Extraje un paquete de `unrar` dentro del workspace y ejecuté su binario desde allí.

Primero probé los archivos exteriores sin extraerlos:

```bash
'<LOCAL_UNRAR>' t '<COLLECTION_ARCHIVE>.rar'
'<LOCAL_UNRAR>' t '<MANGA_ARCHIVE>.rar'
```

Los dos pasaron. Después validé cada archivo interior y apareció la gracia: 95 eran RAR de verdad, pero 29 eran ZIP con extensión `.cbr`. Renombrar extensiones a ciegas habría dejado una colección muy mona en el explorador y muy mentirosa por dentro.

La firma del archivo decidió qué extractor usar. También quité un acceso directo publicitario `.url` que venía dentro del paquete. Los RAR originales quedaron sin tocar.

Escribí un script para normalizar cada libro. Hacía esto:

1. Detectar RAR o ZIP por el contenido.
2. Extraer solo imágenes.
3. Ordenarlas de forma natural.
4. Abrir cada una con Pillow para comprobar que era válida.
5. Renombrarlas como `0001.jpg`, `0002.jpg` y así sucesivamente.
6. Crear un CBZ con `ZIP_STORED`.
7. Añadir `ComicInfo.xml` con serie, número, autor, editorial, idioma y sentido de lectura.

Usé `ZIP_STORED` porque JPEG y PNG ya están comprimidos. Volver a comprimirlos dentro del ZIP ahorra poco y cuesta tiempo. Tampoco redimensioné ni recodifiqué las imágenes. Quería conservar el material recibido y dejar cualquier ajuste visual al lector, que para eso está.

El resultado fueron 124 CBZ, 4.618 páginas y unos 3 GB. Había 4.568 JPEG, 50 PNG y 196 páginas apaisadas. Estas últimas importan porque incluyen dobles páginas.

Miré muestras de las dos series, generé un manifiesto SHA-256 y comprobé los 124 archivos antes de mandarlos al servidor.

## CWA necesitaba una regla nueva, no otro servidor

La biblioteca ya funcionaba con CWA, así que montar Kavita u otro servicio solo para cómics habría duplicado cuentas, copias y mantenimiento. CWA ya admite CBZ y CBR. El problema era su conversión automática, que tenía EPUB como destino.

Antes de cambiarlo hice copias consistentes de `cwa.db`, `app.db` y `metadata.db` con la API de backup de SQLite. Copiar un `.db` mientras otro proceso escribe puede dejar una foto incoherente; `Connection.backup()` evita ese riesgo.

La única preferencia que modifiqué fue la lista de formatos que no deben convertirse:

```text
auto_convert = 1
auto_convert_target_format = epub
auto_convert_ignored_formats = cbz,cbr
```

Los libros normales siguen entrando como EPUB y generando KEPUB. Los cómics se incorporan como CBZ o CBR.

Subí primero todo a un directorio de staging. El patrón de transferencia y verificación fue:

```bash
rsync -a --info=progress2 '<READY_DIR>/' '<SERVER>:<STAGING_DIR>/'
scp '<SHA256_MANIFEST>' '<SERVER>:<STAGING_DIR>/SHA256SUMS'
ssh '<SERVER>' "cd '<STAGING_DIR>' && sha256sum --check SHA256SUMS"
```

El servidor confirmó 124 archivos y 3 GB. Aun así no los mandé todos a la ingesta. Copié un cómic y un manga, miré los logs y consulté `metadata.db`. CWA escribió que el formato estaba excluido de conversión y añadió los dos como `CBZ`.

Solo entonces entraron los otros 122. Durante el proceso conté dos cosas cada 15 segundos: filas CBZ dentro de Calibre y ficheros pendientes en la carpeta de ingesta. El contador terminó en `CBZ=124` y `PENDING=0`, con el contenedor sano.

## Los metadatos demostraron por qué existe el piloto

El contenido entró bien, pero CWA no entendió `ComicInfo.xml` como yo esperaba. El primer cómic apareció con autor desconocido y el primer manga se tomó "Tomo 01" como si fuese el autor. Tiene gracia hasta que te toca arreglarlo.

Hice otra copia de `metadata.db` y preparé un script con dos modos. Sin argumentos solo construía el plan y exigía 124 correspondencias únicas. Con `--apply` llamaba a `calibredb set_metadata` para cada libro.

Las tablas de relaciones de Calibre no las escribí a mano. Usé su interfaz oficial:

```bash
docker exec calibre-web-automated \
  calibredb set_metadata \
  --with-library=/calibre-library '<BOOK_ID>' \
  --field 'title:<TITLE>' \
  --field 'authors:<AUTHOR>' \
  --field 'series:<SERIES>' \
  --field 'series_index:<INDEX>' \
  --field 'tags:<Manga-or-Comics>' \
  --field 'languages:spa' \
  --field 'publisher:<PUBLISHER>'
```

Calibre terminó con 121 libros en la serie de cómic y 3 en la de manga. Las etiquetas `Comics` y `Manga` hacen de carpetas virtuales en CWA y OPDS. En disco, Calibre sigue organizando por autor y título, que es su modelo normal.

## Verificar la envoltura no bastaba

CWA reescribió los ZIP al aplicar sus servicios y metadatos, así que el SHA-256 de cada CBZ completo cambió. Un hash distinto podía ser una modificación legítima de `ComicInfo.xml` o una página rota.

Abrí los 124 CBZ del servidor, ejecuté la prueba CRC del ZIP y calculé el SHA-256 de cada imagen de dentro. Luego comparé cada página con su fuente normalizada.

```text
ARCHIVES_OK=124
PAGES_IDENTICAL=4618
QUICK_CHECK=ok
```

Las 4.618 páginas eran idénticas byte a byte. Habían cambiado la envoltura ZIP y los metadatos, no las imágenes.

Hice un snapshot final de las tres bases y volví a lanzar `PRAGMA quick_check`. CWA seguía sano.

## Dos perfiles y un catálogo OPDS

Al Kobo copié solo dos archivos piloto, uno de manga y otro de cómic. Juntos ocupaban unos 170 MB. Copiar 3 GB por USB no tenía sentido después de montar un flujo bajo demanda.

KOReader recibió dos perfiles automáticos:

| Ajuste | Comics | Manga |
| --- | --- | --- |
| Dirección | Izquierda a derecha | Derecha a izquierda |
| Reflujo | Desactivado | Desactivado |
| Recorte | Automático | Automático |
| Ajuste | Contenido completo | Contenido completo |
| Vista | Una página | Una página |
| Pie | Oculto | Oculto |

El plugin de perfiles aplica una configuración al abrir un documento cuya ruta contiene un texto determinado. Los libros bajo `/Comics/` reciben el primer perfil y los que están bajo `/Manga/`, el segundo.

Tampoco añadí rotación automática de dobles páginas. Había 196 imágenes apaisadas, pero una regla que gire cualquier página ancha puede acertar con una doble y molestar con una portada o una composición especial. Dejé un acceso de orientación para decidirlo al leer.

El catálogo OPDS de CWA quedó precargado en KOReader sin contraseña. Pones la contraseña en el dispositivo la primera vez. Desde el diálogo de descarga puedes elegir la carpeta local y bajar un CBZ.

"Bajo demanda" necesita una aclaración: se descarga el tomo completo que selecciono. No se transmite una página cada vez y tampoco baja la colección entera. Para mí, ese punto intermedio es el correcto.

## El aviso que no arreglé porque no hacía falta

Durante la ingesta, CWA intentó guardar checksums para la sincronización de progreso de KOReader y registró `no such table: book_format_checksums`.

La función de progreso entre dispositivos estaba desactivada. El código de CWA crea esa tabla cuando la activas, pero el procesador de ingesta intentaba calcular el checksum igualmente. No afectó al archivo, a OPDS, a Kobo Sync ni a la importación.

Podía haber creado la tabla a mano para callar el log. Habría sido un mal arreglo: metería un esquema que la aplicación espera gestionar cuando active la función. Documenté el aviso y lo dejé estar. Si algún día necesito sincronización de progreso entre dos instalaciones de KOReader, la activaré en CWA y dejaré que haga su migración.

## Cómo queda ahora

El Kobo sigue siendo un Kobo. Las novelas aparecen en la biblioteca nativa, usan KEPUB y conservan la integración de siempre. Inicio ya no parece el escaparate de una tienda. La pestaña Utilidad concentra lo que antes andaba repartido por menús.

Cuando quiero manga, abro KOReader. Elijo un tomo desde OPDS, lo guardo bajo `/Manga/` y el perfil cambia el sentido de lectura. Para un cómic occidental uso `/Comics/` y el avance vuelve a ser de izquierda a derecha.

Hay una copia completa del dispositivo, tres puntos de restauración de las bases del servidor, los paquetes originales, los hashes, el staging y los scripts de normalización. Los RAR originales siguen intactos.

Instalar tres herramientas fue lo vistoso. Lo que de verdad me sirvió fue dar a cada una un trabajo limitado y comprobar cada frontera: firmware, archivo, base de datos, red y dispositivo. Si una actualización rompe NickelHome, puedo quitarlo sin perder KOReader. Si KOReader deja de interesarme, Nickel y Kobo Sync siguen ahí. Si CWA interpreta mal otro paquete, el piloto lo enseñará antes de que entren cien archivos.

Para mí, reversible significa que cada fallo tiene una salida conocida, aunque nada me libre de que algo falle.

*Imagen de portada adaptada a partir de una [fotografía CC0 de freestocks.org](https://commons.wikimedia.org/wiki/File:Reading_on_an_e-book_reader_(Unsplash).jpg).*
