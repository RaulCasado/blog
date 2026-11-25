---
title: 'La ROM que no era LineageOS: dos días con la tablet de mi padre'
description: 'Una Samsung Galaxy Tab 3 de 2013, un handshake USB que fallaba siempre, un hub que compré por un diagnóstico equivocado, y una ROM que resultó ser otra cosa distinta a lo que decía su nombre. Acabé volviendo a Android de fábrica, y fue la decisión correcta. Actualizado el 11 de septiembre: por qué se quedaba arrancando en recovery, por qué no hay tienda de apps posible en Android 4.4, y cómo se murió su memoria flash delante de mí.'
pubDate: '2026-09-09'
updatedDate: '2026-09-11'
heroImage: '../../../assets/blog/tab3-cover.jpg'
heroImageAlt: 'Una Samsung Galaxy Tab 3 mostrando su pantalla de inicio de fábrica, con ChatON, Dropbox, Polaris Office y Samsung Apps'
tags: ['linux']
lang: 'es'
---

Mi padre tiene una Samsung Galaxy Tab 3 de 7 pulgadas montada en el coche como pantalla. Ahí van Torque Pro para leer la centralita por OBD2, RealDash, HERE Maps descargado para moverse sin datos, un avisador de radares y un launcher de esos con botones enormes. Funciona. Va lenta, pero funciona.

La tablet es de 2013 y corre Android 4.4.2. Llevaba tiempo dándole vueltas a meterle una ROM moderna, sobre todo porque acababa de hacerlo con mi Mi A2 y me había quedado con ganas de más. En XDA encontré un hilo con una LineageOS 14.1 para el modelo exacto. Me descargué todo y me puse.

Spoiler: terminé restaurando el Android original de Samsung. No era el final que buscaba, pero creo que era el bueno.

## Un handshake que no llegaba nunca

El primer muro llegó enseguida. Para flashear una Samsung desde Linux se usa Heimdall, la alternativa libre a Odin. Pones la tablet en Modo Descarga, la conectas y Heimdall habla con el bootloader. Esa es la teoría.

Lo que yo tenía era esto, una y otra vez:

```
Initialising protocol...
Resetting device...
ERROR: Failed to send handshake!
ERROR: Protocol initialisation failed!
```

`libusb error -7`, o sea, timeout. Cero bytes transferidos.

Y aquí empieza la parte de la que no estoy orgulloso. En una sesión anterior había llegado a la conclusión de que el problema era el USB del portátil. Mi ThinkBook solo tiene controladoras xHCI, es decir, USB 3.0, y hay bastante gente por ahí diciendo que los bootloaders viejos de Samsung se llevan mal con eso. La solución que circula es meter un hub USB 2.0 por el medio, para que el aparato viejo no hable directamente con la controladora moderna.

Me compré el hub. Seis euros. Llegó, lo conecté y la tablet enumeró perfectamente a 480 Mbps a través de él.

Falló exactamente igual.

## Bajando un nivel

Cuando una teoría que parecía sólida se cae, lo peor que puedes hacer es buscar otra igual de plausible y volver a probar a ciegas. Yo llevaba ya el cable, dos puertos distintos, parar ModemManager por si acaparaba el puerto serie, probar con `sudo` y el hub. Cinco intentos, cinco fallos y ninguna medida real.

Así que dejé de adivinar y me puse a mirar qué pasaba de verdad en el USB. Escribí un programa en C de cien líneas que habla directamente con `usbfs`, el interfaz del kernel de Linux para dispositivos USB. Sin Heimdall y sin libusb por el medio, solo `ioctl` a pelo sobre `/dev/bus/usb/003/104`.

La idea era sencilla: el protocolo Odin empieza mandando cuatro bytes, `ODIN`, y esperando otros cuatro de vuelta, `LOKE`. Si consigo hacer eso yo mismo, el problema está en Heimdall. Si no lo consigo, está en la tablet.

Lo que salió fue mucho más interesante de lo que esperaba:

```
[claim if1] ok
[set DTR/RTS if0] ok
[clear_halt 0x02] ok
[clear_halt 0x81] ok
GET_STATUS(ep 0x02) = 00 00
GET_STATUS(ep 0x81) = 00 00
[escribe ODIN ep 0x02] r=-1 Connection timed out
```

Hay que leerlo despacio, porque la contradicción es lo bonito del asunto. Puedo reclamar el interfaz. Puedo mandar peticiones de control y me contesta que sí a todas. Puedo preguntarles a los dos endpoints de datos por su estado y me responden `00 00`, que significa "estoy perfectamente, no estoy bloqueado".

Y luego les mando cuatro bytes y no pasa absolutamente nada. Ni un byte, en ninguna dirección, con esperas de hasta quince segundos.

Un USB tiene dos tipos de canal. El de control, que es el que usa el sistema para preguntarle al aparato quién es y configurarlo, y los de datos, que son por donde va la información de verdad. Aquí el de control iba como un reloj y los de datos estaban muertos. Eso descarta el cable, el puerto, la controladora y el hub de golpe, porque todos van por los mismos hilos. Si el control funciona, el hardware funciona.

O sea que el problema era la tablet. El bootloader enumeraba el USB, pintaba "Downloading..." en la pantalla y no atendía sus propios endpoints de datos.

## El culpable estaba en la primera línea del log

Con eso ya podía hacer la pregunta correcta: ¿qué hace Heimdall justo antes del handshake?

Lo pone en su propia salida, y yo lo había leído veinte veces sin verlo:

```
Resetting device...
ERROR: Failed to send handshake!
```

Heimdall resetea el USB antes de saludar. No es un descuido: es un parche deliberado. Hay una corrección conocida en el proyecto, de Jesse Chan, que añade ese reset porque arregla el flasheo en un montón de móviles modernos. Está en el fork de Grimler, que es el que trae Ubuntu.

![Los dos intentos de handshake comparados: con el reset de Heimdall el bootloader deja de responder por los endpoints de datos, y sin el reset contesta LOKE a la primera](../../../assets/blog/tab3-odin-handshake.svg)

Con este bootloader de 2013, el reset lo deja frito. Sigue enumerado y con la pantalla puesta, pero deja de escuchar por los endpoints de datos hasta que le quitas la batería del todo.

Mi programa en C funcionaba precisamente porque yo no había implementado el reset. Me pareció un paso innecesario y lo omití, así que el mérito fue de la pereza.

Es un parche que arregla el 95% de los dispositivos y rompe el 5% restante, y no hay ningún error en el código de nadie.

## Doce líneas de arreglo

Tenía dos opciones. Compilar Heimdall desde fuente quitando esa llamada, que implica instalar dependencias de desarrollo, o algo bastante más elegante.

`libusb_reset_device` se resuelve en tiempo de ejecución. Lo comprobé:

```bash
$ objdump -T /usr/bin/heimdall | grep reset_device
0000000000000000  DF *UND*  0000000000000000  libusb_reset_device
```

`*UND*` significa que el símbolo está sin definir en el binario y se busca al arrancar en la biblioteca. Eso quiere decir que puedo colarme por delante con `LD_PRELOAD` y darle mi propia versión.

```c
// sin_reset.c
int libusb_reset_device(void *dev_handle)
{
    (void) dev_handle;
    return 0;   // LIBUSB_SUCCESS, sin hacer nada
}
```

```bash
gcc -shared -fPIC -O2 -o sin_reset.so sin_reset.c
LD_PRELOAD=./sin_reset.so heimdall flash --RECOVERY twrp.img --no-reboot
```

Heimdall cree que ha reseteado el aparato, sigue con toda su lógica de protocolo intacta y el bootloader ni se entera. A la primera:

```
Resetting device...
>>> [sin_reset] libusb_reset_device interceptado y omitido
Protocol initialisation successful.
Session begun.
PIT file download successful.
RECOVERY upload successful
```

Semanas de bloqueo resueltas sin recompilar nada y sin ser root. Pocas cosas me han dado más satisfacción en mucho tiempo.

## Y entonces instalé la ROM

TWRP dentro, copia de seguridad de todo y a instalar la LineageOS 14.1 que llevaba semanas esperando en la carpeta de descargas.

El primer tropiezo fue menor: el instalador abortó con `ERROR: 7`. Su script comprueba que el dispositivo se llame `lt02wifi`, y TWRP se identifica como `lt02` a secas. Es el mismo aparato; la build de TWRP es genérica para toda la familia. Se arregla con dos líneas en el `updater-script` y volviendo a empaquetar el zip.

Instaló bien y arrancó. Lo primero que hice fue mirar qué se había instalado exactamente:

```
ro.build.display.id = cm_lt02wifi-userdebug 4.4.4 KTU84Q
ro.build.version.release = 4.4.4
ro.build.version.sdk = 19
ro.modversion = 11-20150107-UNOFFICIAL-lt02wifi
ro.build.date = Tue Jan 6 2015
```

CyanogenMod 11, Android 4.4.4, de enero de 2015.

El fichero se llamaba `lineage OS20231007wifi07it.zip`, y el hilo de XDA hablaba de LineageOS. Dentro había CyanogenMod, el proyecto del que salió LineageOS, pero cuatro versiones grandes de Android por detrás.

La tablet venía de fábrica con 4.4.2. Después de todo aquello había subido a 4.4.4. Dos décimas.

## Rayas en la pantalla

Por si el chasco fuera poco, la pantalla apareció con franjas de rayas por el medio. Mi padre lo describió como "se ve como si se estuviese muriendo", y no se quedó corto.

Lo primero era descartar lo obvio: el panel estaba bien. Se veía perfecto en TWRP, en el Modo Descarga y en el Android de Samsung. Cuando tres entornos distintos pintan bien y solo falla uno, el problema no es el hardware.

El kernel reporta `panel_id=0x00000004` en la línea de arranque. La Tab 3 salió con varios paneles según el lote, y el kernel de CyanogenMod para este modelo no lleva bien esa variante. Es un fallo conocido, con reportes en XDA desde hace años, y el hilo de desarrollo de CM11 para este modelo está marcado como abandonado.

Podría haberme puesto a buscar un kernel alternativo. Pero paré a pensar qué estaba ganando exactamente: un Android 4.4.4 en lugar de un 4.4.2, sin las apps de Samsung y con la pantalla rota. Todo eso a cambio de meterme en compilar kernels para un chip que nadie mantiene desde 2015.

## Buscando en serio si existía algo mejor

Antes de rendirme quise saber si de verdad existía una LineageOS para este aparato o si me había inventado la expectativa.

No existe. La tablet lleva un Marvell PXA988, que no es Qualcomm ni Exynos. Marvell abandonó el chip pronto y no publicó lo necesario; el consenso de la comunidad es que este modelo no pasa de KitKat. En GitHub hay código de kernel abierto, con diecisiete commits y cinco estrellas, que deja claro el nivel de actividad.

Lo que circula por los foros como LineageOS para este modelo es, casi siempre, lo mismo que me pasó a mí.

## Volver atrás, que también es una decisión

A mi padre no le gustó. Con razón: la pantalla se veía mal y la tablet no hacía nada nuevo.

Restaurar fue lo más fácil del proyecto, porque el bloqueo del principio ya estaba resuelto. Descargué el firmware oficial exacto que traía, `T210XXBOB1`, y lo flasheé con Heimdall.

Aquí hay un detalle que sí me parece importante: no flasheé los gestores de arranque. El firmware trae `PBL.bin` y los dos `loke_*.bin`, que son el arranque primario y secundario. Son las únicas particiones que, si se corrompen a medias, te dejan un ladrillo irrecuperable. Y como nunca las había tocado, seguían intactas. Escribí solo kernel, recovery, sistema, caché y las preinstaladas.

La comprobación que me dejó tranquilo del todo: antes de empezar había volcado las particiones de la tablet a mi PC. El `boot.img` del firmware descargado y los primeros 7.770.368 bytes de mi volcado tienen el mismo MD5. Byte a byte, era exactamente su software.

## Lo que sí mereció la pena

Con la tablet ya de vuelta en su Android de siempre, quedaba lo que en realidad quería mi padre: que fuera más rápida.

Una Samsung de 2013 trae relleno para aburrir. Conté 226 paquetes de fábrica. Ocho eran solo de la nube de Samsung, cinco de AllShare para DLNA, ChatON (mensajería que Samsung cerró en 2015), GameHub, VideoHub, HelpHub, Dropbox preinstalado, Flipboard, widgets de Yahoo con sus demonios en segundo plano, ocho paquetes de impresión y varios modos de fábrica.

Todo eso en un aparato con 832 MB de RAM que se usa para mirar un mapa mientras conduces.

Primero probé el atajo, desactivar paquetes por ADB sin root. En este Samsung no funciona: `pm disable` falla y además dispara un volcado de diagnóstico de 7,6 MB en lugar de decirte que no tienes permiso.

Pero resulta que tampoco hace falta root. Con TWRP puesto puedes montar `/system` en escritura y borrar los APK directamente, que es más limpio que instalar un gestor de superusuario que luego se queda ahí para siempre. Copié cada fichero a mi PC antes de borrarlo, para poder deshacerlo, y quité 126 ficheros contando los `.odex`.

Dejé a propósito el teclado de Samsung, los Ajustes, la interfaz del sistema, el launcher, Play Store y los servicios de Google. Cargarme el teclado habría sido un final tonto para la tarde.

Los números, medidos en la tablet antes y después:

| | Antes | Después |
| --- | --- | --- |
| Paquetes instalados | 226 | 126 |
| Espacio usado en `/system` | 1,29 GB | 1,06 GB |
| RAM libre con la tablet en reposo | 16 MB | 122 MB |

El de la RAM es el que importa. Dieciséis megas libres en un aparato de 832 significa tirar de swap para abrir cualquier cosa. Ahora hay margen de verdad.

Y un regalo inesperado: el `system.img` oficial de Samsung no trae `install-recovery.sh`, el script que reinstala el recovery de fábrica en cada arranque. El sistema original de la tablet sí lo tenía; el del firmware descargado, no. Así que TWRP se queda puesto para siempre y puedo entrar cuando quiera sin reflashear nada.

## Lo que me llevo

Un nombre de fichero no es información. Me fié de que un zip se llamara "lineage OS" y de que un hilo del foro dijera lo mismo. Mirar el `build.prop` dentro del zip son diez segundos, y me habría ahorrado el proyecto entero. Es el mismo error que cometí con el Mi A2, cuando di por hecho que tenía una versión de LineageOS más nueva de la que realmente tenía. Dos veces el mismo fallo en seis meses.

Una custom ROM no es automáticamente mejor, y esta es la que más me ha costado tragar. Venía de una experiencia buenísima con el Mi A2, donde salté de Android 10 a Android 12 con un chip de Qualcomm bien soportado y una comunidad activa. Aquí el salto era de 4.4.2 a 4.4.4, con un chip que nadie mantiene. La ROM de la comunidad tenía menos relleno, sí, pero también un kernel que no sabía pintar la pantalla. Y el relleno se puede quitar sin cambiar de sistema, que es justo lo que acabé haciendo.

Cuando una teoría se cae, baja un nivel en vez de buscar otra. Gasté seis euros y varios días en la hipótesis del USB porque sonaba razonable y había gente en internet respaldándola. El programa en C que me dio la respuesta lo escribí en veinte minutos. Debería haber sido lo primero, no lo último. Medir es casi siempre más rápido que suponer, aunque parezca más trabajo.

Guarda todo antes de tocar nada y no toques el bootloader. Las copias del principio son las que me dejaron volver atrás con calma en lugar de con prisa. Dejar los gestores de arranque en paz convirtió cada intento fallido en un contratiempo en vez de en una tablet muerta. En todo el proceso no hubo un momento en el que no supiera cómo volver.

A veces el objetivo correcto no es el que te marcaste. Yo quería Android 7 en una tablet de 2013, y eso no existía. Lo que sí existía era quitarle cien paquetes de basura al Android que ya tenía y devolverle 106 MB de RAM. Menos épico, mucho más útil, y mi padre la nota más rápida.

La tablet sigue en el coche, con el mismo Android que salió de fábrica en 2015, sin la nube de Samsung, sin ChatON y sin los widgets de Yahoo. Aprendí más con el proyecto que fracasó que con el que salió bien.

*(Eso escribí el 9 de septiembre. Dos días después dejó de ser verdad: sigue leyendo.)*

## Actualización: 11 de septiembre de 2026

Dos días después de escribir esto volví a la tablet. Mi padre me dijo que la Play Store no le funcionaba y yo di por hecho que la culpa era de mi limpieza. No lo era. Tirando de ese hilo encontré algo bastante peor.

### Primero: la tablet se había quedado arrancando siempre en TWRP

No arrancaba Android. Daba igual el método (`adb reboot`, `adb reboot system`, `reboot` a secas), siempre volvía al recovery. El `uptime` confirmaba que reiniciaba de verdad, y la línea de comandos del kernel venía con `recovery_mode=1`, o sea que era el propio bootloader de Samsung el que elegía recovery.

Descarté lo obvio con pruebas: la partición del kernel estaba intacta (mismo MD5 que el firmware oficial), el BCB de la partición `MISC` estaba entero a ceros, no había ningún `/cache/recovery/command` pendiente y no había ninguna tecla encallada.

La causa resultó ser algo que no sabía: Samsung no guarda el modo de arranque en la partición `MISC`, como hace el Android estándar. Lo guarda en la partición `PARAM`. Comparando un volcado de `PARAM` con la copia que había hecho antes de empezar, apareció un registro nuevo llamado literalmente `samsung_bootmode_setting.inf`.

Lo que había pasado: alguien hizo un "Restablecer datos de fábrica" desde los Ajustes. Android escribe ahí el flag de "arranca en recovery" y reinicia. El recovery de Samsung habría hecho el borrado y habría limpiado el flag, pero el recovery ahora era TWRP, que no conoce ese flag y lo dejó puesto. Bucle permanente.

El arreglo fue este, con la copia que tenía:

```bash
adb push particiones/p7_PARAM.img /data/param_bueno.img
adb shell "dd if=/data/param_bueno.img of=/dev/block/mmcblk0p7 bs=4096; sync"
adb reboot
```

Y una regla que me apunto para siempre: con TWRP instalado en una Samsung, no hagas un reset de fábrica desde los Ajustes. Bórralo desde el propio TWRP.

### La Play Store no funciona, y la limpieza no tuvo nada que ver

Esto lo comprobé APK por APK, porque la sospecha era razonable. De los 126 ficheros que borré, ninguno era de Google Play. Seguían en su sitio `Phonesky.apk` (la tienda), `GmsCore.apk`, `GoogleServicesFramework.apk` y `GoogleLoginService.apk`. De Google solo quité apps de usuario: YouTube, Drive, Hangouts, Books, Play Games.

El motivo real lo saqué del `AndroidManifest.xml` de los propios APK:

| Paquete | Versión instalada |
| --- | --- |
| Play Store | **4.9.13** |
| Servicios de Google Play | **6.1.88** |

Las dos son de 2014. Google dejó de dar soporte a Android 4.4 hace años y sus servidores ya no hablan con clientes tan viejos: no se puede ni iniciar sesión. Restaurar el relleno de Samsung no habría cambiado nada; solo habría devuelto los 231 MB a Yahoo y AllShare.

### Ni F-Droid ni Aurora Store, y el motivo es distinto en cada una

Lo siguiente lógico era buscar una tienda alternativa. Las dos candidatas tienen versiones antiguas que sí instalan en Android 4.4: F-Droid 1.12.1 (`minSdk=14`) y Aurora Store 4.2.3 (`minSdk=19`), ambas sacadas del archivo histórico de F-Droid.

Instalarse no es lo mismo que funcionar. Para saberlo de antemano extraje el almacén de certificados de la propia tablet, sin tocarla, sacándolo del `system.img` oficial con `simg2img` y `debugfs`: 156 certificados, todos de 2015. Tiene `DST Root CA X3`, caducado el 30 de septiembre de 2021, y no tiene `ISRG Root X1`, la raíz de Let's Encrypt, que Android no incorporó hasta la 7.1.1.

Con eso se puede simular exactamente qué conexiones validaría la tablet:

```bash
openssl s_client -connect f-droid.org:443 -CAfile certificados_de_la_tablet.pem
```

| Servidor | ¿Lo valida? |
| --- | --- |
| `f-droid.org` y sus tres espejos oficiales | ❌ los cuatro fallan |
| `android.clients.google.com` | ✅ |
| `auroraoss.com` | ✅ |

O sea que F-Droid se instala pero no puede conectar ni con su propio repositorio ni con ningún espejo, porque toda su infraestructura va con Let's Encrypt.

Aurora parecía la buena, así que la instalé y la probé entera. Arranca perfectamente, con la interfaz en español, y el asistente funciona (hay que elegir "Native installer", porque el que trae por defecto pide Android 5.0+). Llega al inicio de sesión y ahí se queda: tanto "Anónimo" como "Anónima (insegura)" fallan con un mensaje mal traducido que dice "No Error". El log es más claro:

```
FUEL [POST:-1] https://auroraoss.com/api/auth
```

Código −1: la petición no llega a completarse. Los tres servidores exigen TLS 1.2, y Android 4.4 sabe hablarlo pero lo trae desactivado por defecto; la app tiene que activarlo a mano. Aurora 4.2.3 no usa OkHttp para esto (que sí lo activaría) sino Fuel, que va sobre `HttpURLConnection`, y ahí se queda en TLS 1.0.

Las dos mueren, pero por motivos distintos: F-Droid por el certificado, Aurora por la versión de TLS. En esta tablet no hay tienda posible. Lo que sí funciona es usar el PC como tienda: bajar los APK ahí, donde el TLS moderno sí va, y pasarlos con `adb install`. Escribí un script que busca en el índice de F-Droid la última versión compatible con `minSdk<=19` y la instala por USB. VLC 3.7.1 (la versión actual) y OsmAnd~ 4.0.9 todavía valen para KitKat.

### Segunda ronda de limpieza: 87 MB de procesos de Google

Puestos a ello, si la Play Store no puede funcionar, todo el bloque de Google es peso muerto. Esta vez lo medí bien, con `dumpsys meminfo`, que da PSS y descuenta lo que comparten los procesos. (La columna RSS de `ps` engaña: sumaba 1.528 MB en un aparato de 832.)

Había catorce procesos de Google corriendo, ocupando 87 MB de PSS entre todos. Ninguno servía para nada. Sumando la galería, el cliente de correo, la app de teléfono en una tablet solo-WiFi, Chrome y los widgets de reloj, salían unos 125 MB, sobre los 271 MB que usaba el sistema entero. Casi la mitad.

Preparé el borrado, 250 MB de `/system`, y lo apliqué desde TWRP.

### Y entonces se murió la memoria

Al reiniciar, los 250 MB estaban de vuelta. Los APK otra vez en `/system`, con su fecha original de 2015. Pero los de la primera ronda seguían borrados. O sea que no era un reflasheo: `/system` había vuelto exactamente al estado previo a las escrituras de ese día.

La respuesta estaba en el log del kernel del arranque anterior:

```
mmcblk0: command error, retrying timeout
mmcblk0: timed out sending r/w cmd command, card status 0x400d00
```

129 timeouts de comando de escritura, empezando a los nueve segundos de arrancar TWRP. El `card status 0x400d00` deja la tarjeta en estado `rcv`: acepta el comando de escritura y nunca completa la transferencia. Las escrituras no llegaban a la flash, y al reiniciar ext4 reproducía el diario y volvía al último estado consistente.

Lo confirmé con cuatro pruebas:

1. Un fichero de 100 MB escrito desde Android con `sync` y MD5 verificado: tras reiniciar, `No such file or directory`.
2. 50 MB en `/cache`, MD5 correcto leído de la caché de memoria. Desmontar y volver a montar (lo que fuerza a leer de la flash de verdad) y el fichero ya no existía.
3. Ni las escrituras crudas funcionaban: `dd` de 512 KB directo al bloque, saltándose el sistema de ficheros, releído da otro MD5. No era ext4 ni el diario. Era el chip.
4. `e2fsck -fn` en `/data` terminaba con `WARNING: Filesystem still has errors`, y el superbloque de `/system` tenía como última escritura una hora antes de las borradas que yo creía haber hecho.

Descartado lo demás: batería al 100 % y a 4,189 V, 31,8 °C, y sin solo-lectura forzada por software.

Es el modo de fallo típico de una eMMC al final de su vida: se bloquea en solo-lectura por dentro pero sigue contestando que todo ha ido bien. Por eso `sync` no daba error y los `df` cuadraban: los estaba leyendo de la caché en RAM, no del chip.

Y explica de golpe todo lo raro de esa tarde: el asistente de configuración reapareciendo, la depuración USB apagándose sola dos veces y los 250 MB resucitando. Detrás de todo estaba el mismo fallo.

Lo que no explica es que fuera culpa nuestra. Escribimos unos cientos de megas entre el firmware, la limpieza y las pruebas; una eMMC sana aguanta terabytes a lo largo de su vida. El chip tenía once años y ya estaba agotado. Una sesión con más escritura de lo normal es justo el momento en que un chip al límite acaba de gastar su reserva. Iba a pasar igual.

### Qué me llevo de esta segunda parte

Que un `sync` devuelva éxito no significa que nada se haya guardado. Linux escribe en RAM y te dice que ya está. Si quieres saber si algo llegó al disco de verdad, desmonta y vuelve a montar, o reinicia. Todo lo que me confundió ese día venía de leer la caché creyendo que leía la flash.

Que el fabricante puede guardar cosas donde no esperas. Yo busqué el flag de arranque en `MISC` porque es donde lo pone Android. Samsung lo pone en `PARAM`. Media hora perdida por asumir que el estándar se cumple.

Y que a veces el diagnóstico correcto es que el aparato se ha muerto. Estuve un rato buscando qué había roto yo, porque era la explicación cómoda. La incómoda era mirar el log del kernel y aceptar que el chip estaba tirando las escrituras a la basura.

La tablet arranca y funciona, pero no puede guardar nada nuevo de forma fiable. Para pantalla de coche eso no vale: perdería los ajustes de Torque y los mapas descargados sin avisar. Así que ya no está en el coche. Una SM-T210 de segunda mano anda por veinte euros, y cambiar el chip implica desoldar un BGA por bastante más de lo que vale la tablet.

Quedaba una ironía: pasé dos días quitándole relleno a una tablet para que fuera más rápida, y acabó muriéndose de la partición donde vivía ese relleno. Aun así, volvería a hacerlo. Mi padre tuvo dos días de tablet rápida, y yo aprendí cómo arranca Samsung sus aparatos, por qué Let's Encrypt rompió media internet para los Android viejos y qué aspecto tiene una memoria flash cuando se muere.


---

*Si has peleado con Heimdall y una Samsung antigua, o quieres contarme tu experiencia, escríbeme por [LinkedIn](https://linkedin.com/in/raul-casado) o [GitHub](https://github.com/RaulCasado).*

---

*Portada: Samsung Galaxy Tab 3, foto de [Intel Free Press](https://commons.wikimedia.org/wiki/File:Samsung_Galaxy_Tab_3_10.1-inch_Android_Tablet.jpg), [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0).*
