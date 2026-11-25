---
title: 'Cómo le di una segunda vida a mi Xiaomi Mi A2 con una Custom ROM'
description: 'Guía completa sobre cómo instalé una Custom ROM en un Xiaomi Mi A2 abandonado por el fabricante. Actualizado en septiembre de 2026 con dos días de depuración: Error 7, contadores de slot, el límite de 768 MB de fastboot y un cuelgue de arranque que resultó ser un sistema de ficheros equivocado. Actualizado el 11 de septiembre con la cámara, que no funciona: por qué, y por qué no tiene arreglo con un módulo de Magisk.'
pubDate: '2026-09-07'
updatedDate: '2026-09-11'
heroImage: '../../../assets/blog/mi_a2.jpg'
heroImageAlt: 'Xiaomi Mi A2 con Custom ROM'
tags: ['linux']
lang: 'es'
---

## Actualización: 7 de septiembre de 2026

Escribí esto en febrero. Siete meses después me lié a actualizar el teléfono, y lo que iba a ser una tarde se convirtió en dos días de pelea con un móvil que se negaba a arrancar. Al final era **una sola línea de un fichero de configuración**. El problema fue llegar hasta ella: por el camino descarté media docena de teorías que no tenían nada que ver.

El post original sigue más abajo. Esto es lo que vino después.

### El punto de partida

El teléfono seguía con LineageOS 18.1, una build no oficial de diciembre de 2023 y Android 11. No iba mal, pero dos años sin parche de seguridad se notan.

Antes de tocar nada me llevé la primera lección: **hay que comprobar lo que tienes instalado, no lo que crees que tienes**. Yo estaba seguro de llevar una versión más nueva. `getprop ro.build.display.id` me bajó a la realidad en un segundo. Llevaba meses equivocado sobre mi propio móvil, que tampoco es tan raro.

Miré varias opciones y elegí **ArrowOS** por dos motivos: seguía publicando builds oficiales para `jasmine_sprout` y las críticas eran buenas.

### Antes de seguir: qué es una partición, y por qué esto lo explica todo

Vale, aquí toca parar. Todo lo que viene después se entiende mejor sabiendo esto, y en el post de febrero lo expliqué de pasada.

La memoria de un móvil **no funciona como un disco con carpetas** al estilo del ordenador. Es un chip, una eMMC de 64 GB en este caso, y viene **partido de fábrica en trozos de tamaño fijo: las particiones**. Cada trozo cumple una función. Mover ese reparto significa reescribir la tabla de particiones, y ahí te la juegas a dejar el teléfono inservible. El Mi A2 tiene **69 particiones**, aunque la mayoría no las toca nadie jamás.

![Mapa de particiones del Mi A2: los slots A y B duplicados, la userdata compartida, y las particiones que no existen en este dispositivo](../../../assets/blog/mi-a2-partitions.svg)

Las que importan en esta historia son cuatro:

- **`boot`**: aquí van el kernel de Linux y el ramdisk inicial. En este móvil también esconde el recovery, y eso ya te adelanto que no es lo normal.
- **`system`**: el Android de verdad, con su framework, sus apps de sistema y sus bibliotecas. Va montada en **solo lectura**, así que una app corriente no puede escribir ahí.
- **`vendor`**: la parte del fabricante y del chip. Drivers de Qualcomm, firmware del WiFi y, ojo con esto, **el `fstab`, el fichero que dice cómo se monta cada partición**.
- **`userdata`**: lo tuyo. Apps, fotos, ajustes, cuentas. Es la más grande de lejos, unos 50 GB de los 64.

Y luego hay un montón que ni sabía que existían: `modem`, con el firmware del 4G; `persist`, donde vive la calibración de sensores y cámara (si la borras, adiós autorrotación); `vbmeta`, con las firmas del arranque verificado; `misc`, donde el bootloader apunta el slot que toca; y varias del arranque temprano de Qualcomm con nombres sacados de un generador de contraseñas: `xbl`, `abl`, `tz`, `hyp`, `rpm`.

### Partición y sistema de ficheros no son lo mismo

Esta diferencia es la que me tuvo dos días despistado, así que voy a explicarla sin prisa.

Una **partición** es el sitio reservado. Un contenedor: de este byte a este otro, y aquí dentro va userdata.

Un **sistema de ficheros** es la forma de colocar cosas dentro de ese contenedor. Dónde queda el índice, cómo se enlazan los directorios, cómo se sabe qué está libre. Es un formato, como `.pdf` y `.docx` son dos maneras distintas de guardar un documento.

Dentro de una partición cabe cualquier sistema de ficheros, pero **el que la lee tiene que saber cuál es**. Piensa en un VHS y un DVD: los dos son "una peli", pero como metas el DVD en el vídeo, no ves nada. No hay nada roto; el aparato no sabe leer ese formato.

En esta historia salen dos:

- **ext4**: el de siempre en Linux, desde 2008. Serio, probado y aburrido, que aquí es un elogio. La mayoría de ROMs de Android lo usan para `system`, `vendor` y `userdata`.
- **f2fs**: *Flash-Friendly File System*. Lo hizo Samsung en 2012 pensando en memoria flash. Sobre el papel va mejor en un móvil porque está diseñado según cómo funciona la NAND. Hay ROMs que lo eligen para `userdata`.

Ninguno es el bueno. La gracia está en que **lo de dentro de la partición y lo que el sistema espera se correspondan**.

### Y ahora sí: qué son las particiones A/B

El Mi A2 es un dispositivo A/B, de esos que llaman de actualizaciones sin interrupción. Google lo estrenó con Android 7 y es obligatorio en Android One.

En lugar de una `system`, hay **dos copias**, `system_a` y `system_b`. Pasa lo mismo con `boot` y `vendor`. Arrancas desde un juego (el *slot activo*) y el otro se queda esperando.

Cuando cae una actualización, no se instala sobre lo que estás usando: **se escribe en el slot que no está activo**, mientras tú sigues a lo tuyo. Al reiniciar, el bootloader cambia de slot y ya tienes la versión nueva. Si algo ha salido mal y no arranca, **vuelve al slot de antes**, que está intacto.

Todo muy bonito, pero tiene tres efectos que me tocaron de cerca:

1. **No existe una partición de recovery.** Con dos copias de cada cosa, meter dos recovery era tirar espacio, así que el recovery va **dentro de `boot`**. De ahí que flashee TWRP en `boot` y que pueda probarlo en RAM con `fastboot boot` sin instalar nada.
2. **`userdata` no se duplica.** Es una sola, compartida. Tiene toda la lógica: no querrías que una actualización te dejara sin las fotos de la semana pasada. Pero también implica que **si `userdata` está mal, cambiar de slot no sirve de nada**. El problema viaja contigo. Eso fue justo lo que me pasó, y por eso reflashear el sistema no cambiaba nada.
3. **El bootloader cuenta los intentos de cada slot.** Si uno falla varias veces, lo marca como no arrancable y se va al otro. Ya volveré a esto, porque me robó unas cuantas horas.

### Error 7, o cuando la ROM pide particiones que no existen

Bajé ArrowOS 13.1, comprobé el checksum e hice backup. Al lanzar el sideload:

```
Error 7 (kInstallDeviceOpenError)
```

Probé con Lineage Recovery: igual. Puse un TWRP nuevo: igual.

En vez de seguir probando a ciegas, saqué el `payload.bin` con `payload_dumper` y miré qué esperaba encontrar el paquete. Esto:

```
boot, system, vendor, product, system_ext, odm
```

Y esto es lo que tiene mi móvil:

```
boot, system, vendor
```

`product`, `system_ext` y `odm` **no existen en el Mi A2**. Es de 2018, vino con Android 8.1 y por entonces esas particiones todavía no eran la norma. Tampoco admite particiones dinámicas, así que no se pueden crear a posteriori. `update_engine` intentaba abrir tres dispositivos que no están y se daba por vencido.

Lo comprobé listando entero `/dev/block/bootdevice/by-name/`. En XDA había más gente con el mismo error y el mismo comentario: "con la 12.1 no pasa". Era un fallo de empaquetado de esa build.

### Segundo intento: ArrowOS 12.1

Esta vez abrí el manifiesto **antes** de flashear. Solo `boot`, `system` y `vendor`, y los tamaños encajaban. Una build pensada para este hardware.

La instalación salió redonda: "Step 1/2, Step 2/2, Done processing script file". Ni un error.

Reinicié, salió el logo de ArrowOS y ahí se plantó.

### El desvío tonto: a fastboot le faltaba un binario

Antes de eso había hecho un `fastboot -w` para limpiar userdata y me topé con esto:

```
Erasing 'userdata'   OKAY
mke2fs failed with status 1
```

El borrado iba, pero reconstruir el sistema de ficheros no. Resulta que **el paquete `fastboot` de Debian/Ubuntu no trae el binario `mke2fs`** que debería estar en `/usr/lib/android-sdk/platform-tools/`. No era el móvil ni la ROM: era un fallo de empaquetado de la distribución.

Lo apañé creando una imagen ext4 del tamaño exacto de la partición con el `mke2fs` del sistema y flasheándola con `fastboot flash userdata`. Media hora tirada por algo que no tenía relación con el problema real.

### El contador de reintentos que no sabía que existía

En algún punto el teléfono empezó a enseñarme pantallas que se contradecían: "Can't load Android system", y a veces decía que el slot activo era el B, cuando yo lo había instalado todo en el A.

Le di vueltas un buen rato hasta que se me ocurrió mirar:

```bash
fastboot getvar slot-retry-count:a
# slot-retry-count:a: 0
```

En A/B, el bootloader concede un número finito de intentos por slot. Cuando se acaban, **se cambia solo al otro**, y el otro en mi caso estaba vacío. Por eso las pantallas raras: yo pensaba que estaba depurando ArrowOS y el teléfono intentaba arrancar la nada.

Se arregla con una línea, de esas que si no conoces te cuestan la tarde:

```bash
fastboot set_active a   # además de fijar el slot, resetea el contador a 7
```

Si estás peleándote con un arranque que falla, pon ese contador a cero **antes** de juzgar la ROM. Yo descarté builds que seguramente estaban bien.

### 768 MB, el límite del que nadie te avisa

Para asegurarme de que no quedaban restos de la 13.1, saqué `boot.img`, `system.img` y `vendor.img` del payload de la 12.1 y los flasheé a pelo por fastboot, sin instalador.

`boot` y `vendor` entraron. `system`, que son 3 GB, se quedó ahí. Ni error, ni timeout, ni nada. El comando no acababa nunca.

```bash
fastboot getvar max-download-size
# max-download-size: 805306368   → 768 MB
```

El bootloader no traga más de 768 MB de golpe. Hay que pasar la imagen a formato *sparse*, que la parte en trozos:

```bash
sudo apt install android-sdk-libsparse-utils
img2simg system.img system_sparse.img
fastboot flash system system_sparse.img
```

Lo que me cabrea no es el límite, es que **fastboot se calle**. Se queda ahí, tú piensas que va lento, y no hay manera de saber que se ha atascado.

### Logs que descartaban todo menos lo importante

Con las particiones limpias, el contador en 7 y userdata recién formateada, seguía sin arrancar. Diez minutos de logo. Veinte. Nada.

Hacían falta logs, pero en un móvil que no arranca `adb` normal no sirve de mucho. El logcat vive en la RAM de esa sesión, así que reiniciar a TWRP para mirar te borra justo lo que quieres ver.

Lo único que aguanta un reinicio es el log del kernel, en `pstore`. Se lee con este truco:

```bash
fastboot boot twrp.img   # arranca TWRP en RAM, sin flashear nada
adb pull /sys/fs/pstore/console-ramoops-0
```

El log terminaba limpiamente en el segundo 17. Sin panic, sin error, sin pista.

Repetí la operación con el cable USB desconectado, por si el controlador se colgaba al hablar con el PC. Mismo resultado.

Eso dejaba dos cosas claras: **el kernel arranca bien** y el problema aparece después, en la parte de Android que ya no queda en ese log. Mientras tanto, `adb devices` veía el móvil como `unauthorized` sin desconectarse. O sea, `adbd` estaba vivo. El arranque llegaba lejos, pero se quedaba ahí.

### La causa real era un sistema de ficheros

Al día siguiente, ya en TWRP, quise montar `/data` para meter a mano la autorización de ADB y poder sacar un logcat en directo. Me contestó esto:

```
mount: '/dev/block/bootdevice/by-name/userdata'->'/data': No such device
```

"No such device" suena a partición rota. No lo estaba. Miré el superbloque tal cual:

```bash
blkid /dev/block/mmcblk0p69
# TYPE="f2fs"
```

Después monté `vendor` en lectura para leer el fstab de la ROM que llevaba instalada:

```bash
mount -o ro /dev/block/bootdevice/by-name/vendor_a /vendor
cat /vendor/etc/fstab.qcom
```

```
/dev/block/bootdevice/by-name/userdata  /data  ext4  ...  wait,check,formattable,fileencryption=ice
```

**ext4.** Y la partición estaba en **f2fs**.

Ahí estaba todo. `init` quería montar `/data` como ext4, no podía, y sin `/data` no hay Zygote, ni SystemServer, ni launcher. El kernel iba perfecto (de ahí el log limpio), `adbd` salía del ramdisk (de ahí el `unauthorized`) y el arranque se quedaba clavado.

El f2fs lo arrastraba de LineageOS 18.1. Y lo peor es que **los "format data" y los factory reset reformatean conservando el sistema de ficheros que ya hay**. Puedes resetear mil veces: no lo ibas a arreglar así.

¿Y por qué el error no decía nada útil? Porque el kernel del TWRP oficial para este móvil **no lleva f2fs compilado**. Se comprueba en un segundo:

```bash
cat /proc/filesystems
# ext3, ext2, ext4, vfat, msdos... y ni rastro de f2fs
```

Cuando el kernel no conoce un sistema de ficheros, `mount` devuelve `ENODEV` y lo imprime como "No such device". No quiere decir que el dispositivo no exista; quiere decir que no sabe qué hacer con él.

### El arreglo, después de dos días

```bash
adb shell "mke2fs -F -t ext4 -b 4096 -L data -M /data /dev/block/mmcblk0p69"
adb shell "e2fsck -fp /dev/block/mmcblk0p69"
fastboot set_active a
fastboot reboot
```

Usé el `mke2fs` de TWRP porque su `/etc/mke2fs.conf` trae el perfil conservador de Android: sin `64bit` ni `metadata_csum`, que es lo que espera un kernel de Android 12 en un cacharro de 2018.

El primer arranque tardó cuatro minutos (normal al formatear `/data`, hay que crear la estructura y aplicar el cifrado) y salió el asistente de bienvenida.

```
ro.arrow.version = Arrow-v12.1-jasmine_sprout-OFFICIAL-20221119-VANILLA
sys.boot_completed = 1
/dev/block/mmcblk0p69 on /data type ext4
```

### Cómo supe que ext4 era lo correcto, y no al revés

Había dos maneras de resolver el desajuste y solo una valía. Merece la pena contarlo.

El conflicto: partición en f2fs, fstab pidiendo ext4. En teoría puedes cambiar cualquiera de los dos. Podría haber editado el fstab para que pidiera f2fs y dejar la partición tranquila.

No cuela, por tres motivos:

1. **`vendor` va en solo lectura**, y no es un capricho: forma parte de la imagen que la ROM comprueba al arrancar. Tocarla es meterse en el arranque verificado.
2. Aunque consiguiera escribir, **la siguiente ROM me lo pisaría** y volvería al mismo sitio sin acordarme de por qué.
3. Y lo de fondo: el fstab **no es un gusto, es lo que esa ROM sabe montar**. Si ArrowOS 12.1 pone ext4, es porque se compiló con ext4 para `userdata`. No hay nada que asegure que su kernel lleve f2fs. Forzarlo es cambiar un fallo conocido por otro que no conoces.

Por eso la partición se adapta a la ROM y no al contrario. **El fstab de la ROM instalada manda**, y esa es la regla que me quedo.

### Lo que no hice, y por qué

Contar los caminos que descarté me parece tan útil como contar el que funcionó. Cuando estás atascado, la mitad del trabajo es decidir qué **no** vas a intentar.

No escribí a mano la autorización de ADB en `/data/misc/adb/adb_keys`. Era mi idea estrella para tener un logcat en vivo: dejo el PC pre-autorizado, y en cuanto arranque `adbd` me conecto aunque el sistema se cuelgue luego. Muy bonito, pero para escribir en `/data` hay que montarla, y no montaba. El plan moría en el primer paso. Y la ironía es que el motivo por el que no podía montarla **era justo el problema que intentaba diagnosticar**.

No reparticioné para hacer sitio a `product`, `system_ext` y `odm`. Así habría podido instalar ArrowOS 13.1. La tabla GPT de la eMMC se puede reescribir, pero no sobra espacio: habría que quitárselo a otra partición. Y un error ahí es de los que dejan el móvil muerto del todo. Todo para pasar de Android 12 a 13. No vale la pena.

No convertí el móvil en Mi 6X. Es el mismo hardware y da acceso a más ROMs, sí. Pero hay que flashear MIUI y firmware de otro dispositivo, con anti-rollback en medio: si te saltas una versión, el bootloader se queda como 6X y no hay vuelta. Además, muchas ROMs de este teléfono ya son unificadas para `jasmine_sprout` y `wayne`, así que el cambio promete más de lo que luego da.

No dejé que la ROM se reformateara sola. Esto me escuece. El fstab lleva `formattable`, que en teoría deja a `init` reformatear `/data` si el montaje falla. Debería haberse resuelto solo. No pasó. Sospecho que el cifrado por ficheros (`fileencryption=ice`) tiene algo que ver, pero no lo he comprobado y no pienso inventarme el motivo. Ahí queda el cabo suelto.

No usé el `mke2fs` del PC. Podría haber hecho la imagen ext4 en el portátil y flashearla por fastboot. Preferí el `mke2fs` que lleva TWRP dentro del móvil, con su `/etc/mke2fs.conf` conservador: sin `64bit` ni `metadata_csum`. El `mke2fs` moderno de Ubuntu activa esas cosas por defecto y el kernel de Android 12 de 2018 puede no entenderlas. Habría creado un ext4 perfecto sobre el papel y el móvil no habría sabido montarlo. El mismo error, con otra ropa.

No restauré LineageOS 18.1. Era la salida segura y la tenía a mano: zip descargado, proceso probado, ROM funcionando. La dejé porque quería entender el fallo, no esquivarlo. Si el móvil hubiera sido la herramienta de trabajo de alguien con prisa, habría hecho lo contrario.

### Epílogo: el USB que no era el USB

Al día siguiente, con el móvil ya en marcha, me encontré con algo que merece contarse: **me equivoqué de diagnóstico, y el error enseña más que el acierto**.

Lo conecté al ordenador y no salía. Cargaba, la pantalla estaba encendida, pero el PC no lo veía ni como almacenamiento ni como nada. Mismo cable, mismo puerto que la víspera.

El kernel decía esto:

```bash
dmesg | grep -i usb
# usb 3-1: new full-speed USB device number 86 using xhci_hcd
# usb 3-1: Device not responding to setup address.
# usb 3-1: device not accepting address 86, error -71
```

Comparado con el día anterior, el contraste parecía definitivo:

| | Velocidad negociada | Resultado |
|---|---|---|
| El día antes | `high-speed` (480 Mbps) | Todo funcionaba |
| Ese día | `full-speed` (12 Mbps) | `error -71` |

Mi razonamiento: la velocidad USB se negocia por señalización eléctrica en los cables de datos, en hardware, antes de que el sistema operativo entre en juego. Si un aparato que iba a 480 Mbps pasa a 12, la señal se ha degradado. `error -71` es `EPROTO`, un fallo de protocolo de capa física. Y en XDA había **hilos enteros sobre el Mi A2 con ese síntoma**: carga pero no transfiere, con el puerto o la placa auxiliar como sospechosos.

Cuadraba todo. Dije que era el conector, que la pelusa se compacta y empuja el cable lo justo para que los pines de datos del centro no toquen y los de corriente de los extremos sí, y recomendé limpiarlo con un palillo.

Me equivoqué.

Lo desmontó entrar en fastboot. Si el problema fuera de la ROM, en fastboot iría; si fuera del conector, fallaría. En fastboot **Android no está corriendo**, solo el bootloader.

```bash
# móvil apagado: Volumen abajo + Encendido
fastboot devices
# d9cb7e   fastboot

fastboot boot twrp.img
# Sending 'boot.img' (32164 KB)   OKAY [ 0.923s]
```

32 MB en 0,9 segundos son unos **35 MB/s**, USB 2.0 de verdad. Y el kernel esta vez dijo `new high-speed USB device`. El conector estaba impecable.

Eran **dos problemas a la vez**, y ninguno físico:

1. **El gadget USB de Android se había colgado.** Los `error -71` y la bajada a full-speed salían del controlador del sistema, no del cable. Por eso fallaba con dos cables: el problema iba dentro del móvil. Un reinicio lo arregló.
2. **El modo USB no llevaba transferencia de archivos**, que era el síntoma original:

```bash
adb shell getprop sys.usb.config
# adb
```

Solo `adb`, sin `mtp`. Android arranca en "sin transferencia de datos" y hay que activarlo a mano en la notificación del USB, algo que se pasa por alto fácilmente en una build sin GApps, donde la notificación es más discreta. Se cambia así:

```bash
adb shell svc usb setFunctions mtp
```

El identificador pasó de `18d1:4ee7` (solo ADB) a `18d1:4ee2` (MTP + ADB) y el móvil apareció como dispositivo de archivos. Para dejarlo fijo: **Ajustes → Sistema → Opciones de desarrollador → Configuración USB predeterminada → Transferencia de archivos**.

Lo que saco de haberme equivocado: tenía evidencia real (la caída de velocidad), una explicación técnica correcta (la señalización es de capa física) y confirmación externa (los hilos de XDA). Tres cosas que apuntaban al mismo lado. Y la conclusión era falsa.

El fallo: **que un síntoma encaje con una explicación no demuestra esa explicación**. Los hilos de XDA hablaban de un síntoma parecido, no de mi caso. Lo que faltaba no era más evidencia a favor, era **un experimento que separase las dos hipótesis**. Entrar en fastboot lo era, y costaba treinta segundos.

Desde entonces, cuando una teoría me parece redonda, me pregunto qué experimento la tumbaría. Si no se me ocurre ninguno, no estoy diagnosticando: estoy juntando pistas que me dan la razón.

### Root con Magisk, ya que el fastboot estaba vivo

Como el móvil estaba en fastboot, aproveché para instalar Magisk. En A/B y sin partición de recovery, el truco es arrancar TWRP en memoria, sin flashearlo:

```bash
# TWRP en RAM: no toca ninguna partición
fastboot boot twrp.img

# copia de seguridad del boot actual, por si acaso
adb shell "dd if=/dev/block/bootdevice/by-name/boot_a of=/tmp/boot_backup.img bs=1048576"
adb pull /tmp/boot_backup.img

# instalar Magisk
adb push magisk.zip /tmp/magisk.zip
adb shell "twrp install /tmp/magisk.zip"
```

El instalador se apaña con el slot activo y parchea el `boot` que toca:

```text
- Current boot slot: _a
- Stock boot image detected
- Patching ramdisk
- Flashing new boot image
- Done
```

Ojo con este móvil: el recovery vive en `boot`, así que flashear Magisk pisa esa partición. Por eso conviene tener una copia del `boot` y por eso TWRP se arranca en RAM en lugar de instalarlo.

### Todos los comandos, juntos

Para quien llegue con el mismo problema, aquí va el resumen.

Diagnóstico:

```bash
# qué ROM y qué versión corre de verdad
adb shell getprop ro.build.display.id

# tipo de sistema de ficheros real de cada partición
adb shell blkid /dev/block/mmcblk0p69

# qué espera montar la ROM instalada (la fuente de la verdad)
adb shell "mount -o ro /dev/block/bootdevice/by-name/vendor_a /vendor"
adb shell cat /vendor/etc/fstab.qcom

# qué sistemas de ficheros sabe montar el kernel del recovery
adb shell cat /proc/filesystems

# qué particiones existen físicamente
adb shell ls /dev/block/bootdevice/by-name/

# intentos de arranque que le quedan al slot
fastboot getvar slot-retry-count:a
fastboot getvar slot-successful:a

# log del kernel del arranque anterior (sobrevive al reinicio)
fastboot boot twrp.img
adb pull /sys/fs/pstore/console-ramoops-0
```

El arreglo:

```bash
# formatear userdata a ext4 con el perfil conservador de Android
adb shell "mke2fs -F -t ext4 -b 4096 -L data -M /data /dev/block/mmcblk0p69"
adb shell "e2fsck -fp /dev/block/mmcblk0p69"

# resetear el contador de reintentos del slot (vuelve a 7)
fastboot set_active a
fastboot reboot
```

Para imágenes grandes por fastboot:

```bash
# el bootloader no acepta más de 768 MB de una vez
fastboot getvar max-download-size
# max-download-size: 805306368

# convertir a formato sparse para trocear la transferencia
sudo apt install android-sdk-libsparse-utils
img2simg system.img system_sparse.img
fastboot flash system system_sparse.img
```

Para mirar una ROM antes de flashearla, que es lo que me habría ahorrado el Error 7:

```bash
pip install payload_dumper
payload_dumper payload.bin
# y comprobar que las particiones del payload existen en el dispositivo
```

### Lo que me llevo de todo esto

Lo primero: compara lo que hay con lo que la ROM espera. Si una ROM A/B se queda en el logo y el kernel arranca limpio, mira el tipo de cada partición con `blkid` y compáralo con el `fstab` de la ROM. Son tres comandos. A mí me habrían ahorrado dos días. Me pasé reflasheando `boot`, `system` y `vendor` cuando el problema no estaba en ninguna de las tres.

Lo segundo: un mensaje de error también puede engañarte. "No such device" me hizo pensar en corrupción, y era una capacidad que le faltaba al kernel del recovery.

Lo tercero: un factory reset no arregla todo. No cambia el sistema de ficheros, y eso choca con la idea de que resetear lo deja como nuevo.

Y lo cuarto: los logs del kernel llegan hasta donde llega el kernel. Un `console-ramoops` limpio no significa que el arranque vaya bien; significa que el problema está más adelante, fuera de ese log.

### ¿Y por qué no Android 15?

Ya que estaba, miré si podía subir a algo más moderno. Así estaba `jasmine_sprout` en septiembre de 2026:

| ROM | Máximo | Estado |
|---|---|---|
| ArrowOS | 13.1 | Proyecto parado; esa build rota en este móvil |
| crDroid | Android 12 | Sin builds desde enero de 2022 |
| PixelExperience | Android 13 | Proyecto cerrado en 2024 |
| LineageOS oficial | 18.1 | Sin mantenedor, sin builds |
| LineageOS 22.1 no oficial | **Android 15** | Existe, pero el hilo está cerrado y el dev lo abandonó |

Lo curioso es que **el aparato sí aguanta Android 15**. El device tree oficial de LineageOS tiene la rama `lineage-22.2`, y su `BoardConfig.mk` dice esto:

```makefile
AB_OTA_PARTITIONS += boot system vendor
```

Justo las tres particiones que tiene el Mi A2. `product` y `system_ext` van dentro de `system` como carpetas con enlaces, que es la forma correcta en un dispositivo viejo. De hecho ArrowOS 12.1 ya lo hace: ahora mismo hay un `/product -> /system/product`.

Así que la 13.1 no era un límite del hardware. Era una build mal montada.

Sobre lo del Mi 6X que conté en el post original: sigue siendo posible, pero matizo. Muchas ROMs ya son unificadas para `jasmine_sprout` y `wayne`, así que no siempre ganas tantas puertas. Y el anti-rollback puede dejar el bootloader como 6X sin vuelta atrás.

¿Compilar LineageOS 22.2 yo mismo? Se podría, y el árbol está listo. Son unos 300 GB entre fuentes y objetos (Android se lleva dentro el kernel, Chromium para el WebView y su toolchain) y AOSP pide 32 GB de RAM. Mi portátil tiene 13 GB y nada de swap. La compilación se moriría de memoria a las tres horas. Queda pendiente.

### Dónde estoy ahora

ArrowOS 12.1, Android 12, funcionando y con root por Magisk. El parche de seguridad es de octubre de 2022, que no es para tirar cohetes, pero el móvil lo usa mi padre a diario y prefiero estable y probado a una build abandonada con problemas de WiFi conocidos.

Dos días para cambiar una línea de un fstab. Eso sí, ahora sé por qué fallaba, que era lo que quería.

---

## Actualización: 11 de septiembre de 2026 — la cámara

Cuatro días después de dar el teléfono por bueno, va y resulta que la cámara no funciona. Abres Camera Go, error, y no hay imagen. Ni trasera ni frontal.

Pensé que era la app. No, y el camino hasta entenderlo deja un par de lecciones que valen más que el problema.

### Lo primero: el sistema no tiene cámaras

`dumpsys media.camera` no se anda con rodeos:

```
Number of camera devices: 0
Number of normal camera devices: 0
```

Y en el log, Camera Go no falla: informa.

```
E pck: No cameras available
```

Probar otra app habría sido perder el tiempo. El sistema no tiene ninguna cámara que ofrecer.

### El hardware está perfecto, y así lo comprobé

Los mensajes buenos salen al arrancar, así que hay que pillarlos desde el segundo cero:

```bash
adb reboot
adb wait-for-device
timeout 150 adb logcat -b all > arranque.txt
```

Y aparece esto:

```
wayne_imx376_sunny_back_i_eeprom_format_afdata:
  [xiaomi af otp] AF OTP(horizontal) DAC: macro 710 infinity 301
wayne_imx486_sunny_i_read_info: module_id = 0x1, 2018-8-19
wayne_imx376_sunny_front_i_eeprom_checksum: Checksum good, sum:3913
wayne_imx376_sunny_front_i_eeprom_format_wbdata: AWB : r/gr = 0.550781
```

Son los tres módulos de cámara contestando por I2C y soltando su calibración de fábrica: fecha de fabricación (agosto de 2018), checksums correctos, balance de blancos y matrices de corrección de lente. Un sensor muerto no contesta eso.

El kernel también estaba bien: 24 `/dev/v4l-subdev*` y sus nodos de medios.

Hardware bien, kernel bien y cero cámaras. El fallo estaba entre medias.

### Dónde muere

Justo después de leer la calibración:

```
QCamera : sort_camera_info: Number of cameras 0 sorted 0
QCamera : QCamera2Factory: 0 camera devices detected!
```

Y un poco antes, la pista buena:

```
sensor_sdk_util_get_i2c_freq_mode: Invalid i2c_freq_mode = 4
```

El driver del sensor dice que habla I2C en modo 4 y el gestor le responde que ese modo no existe. Dos piezas que deberían entenderse y no se entienden.

### La causa: ArrowOS cambió el motor pero dejó las piezas de Xiaomi

Para confirmarlo comparé `vendor` de ArrowOS 12.1 con el de LineageOS 18.1, la ROM anterior. La saqué del `payload.bin` y la abrí con `debugfs`, sin tocar el móvil.

| | ArrowOS 12.1 | LineageOS 18.1 |
|---|---|---|
| Ficheros en `/vendor/lib` | **752** | **1799** |

Menos de la mitad. Y fichero a fichero, entre los que están en las dos:

- Las **306 `libchromatix_*`**, los datos de calibración de Xiaomi, son **idénticas**.
- El driver `libmmcamera_wayne_imx376_sunny_back_i.so` también: 831.156 bytes en las dos.
- Pero **81 de las 97 `libmmcamera*` comunes cambian de tamaño**, y las de ArrowOS son siempre más pequeñas.

| Librería | ArrowOS | LineageOS |
|---|---|---|
| `libmmcamera2_sensor_modules.so` | 1.113.468 | **1.579.136** |
| `camera.sdm660.so` (el HAL) | 1.177.420 | **1.442.456** |

Ahí se veía el dibujo. **ArrowOS se quedó los drivers de sensor y la calibración de Xiaomi, pero cambió el motor de cámara por otra compilación.** Los blobs de Xiaomi hablan un dialecto que ese motor no entiende, y de ahí el `Invalid i2c_freq_mode = 4`.

Buscando después, era un fallo conocido de esa build: el hilo de XDA de ArrowOS 12.1 para `jasmine_sprout` está cerrado, varios usuarios contaban lo mismo de "No cameras available" y el mantenedor desapareció. Se arregló en ArrowOS 13, que es justo la build que aquí no se puede instalar.

### El intento de arreglo, y dos errores míos que merece la pena contar

La idea era sencilla: si falta el motor bueno, lo pongo encima con un módulo de Magisk. Sin tocar particiones y con vuelta atrás.

Primer intento: copié todas las `libmmcamera*` y el `camera.sdm660.so` de LineageOS 18.1. El servicio pasó de cero cámaras a no arrancar, reiniciándose cada cinco segundos.

```
dlopen failed: library "lib_lowlight.so" not found: needed by camera.sdm660.so
```

Había filtrado por nombre y `lib_lowlight.so` no empieza por `libmmcamera`. Error de novato.

Lo correcto es no adivinar y mirar las dependencias reales:

```bash
readelf -d libreria.so | grep NEEDED
```

Y tirar del hilo, porque las dependencias tienen más dependencias. Así salieron **16 librerías más**, todas blobs de Xiaomi que ArrowOS había quitado: `lib_lowlight.so`, `libarcsoft_beautyshot.so` (29 MB), `libmibokeh_660.so` (35 MB), `libMiWatermark.so`, `libvidhance.so`, `libXMFD_AgeGender.so`...

Eso confirmaba el diagnóstico: ArrowOS cambió el motor y además se llevó por delante los blobs que necesita.

Segundo intento: 120 librerías, ninguna dependencia pendiente. El mismo error. El fichero estaba ahí (lo veía con `ls`) y el enlazador decía que no.

La explicación no se olvida:

```
lib_lowlight.so   →  u:object_r:system_file:s0     ← mal
/vendor/lib       →  u:object_r:vendor_file:s0     ← lo correcto
/vendor/lib/hw    →  u:object_r:vendor_hal_file:s0
```

**Magisk etiqueta como `system_file` todo lo que metes en `system/`.** Si el fichero sustituye a uno que ya existe, hereda su etiqueta, y por eso las `libmmcamera*` iban bien. Los **nuevos** no tienen de dónde heredar. Y el HAL de cámara vive en un dominio de SELinux que solo lee `vendor_file`, así que para él esas librerías no existían.

Se arregla en el `customize.sh`:

```bash
set_perm_recursive $MODPATH/system/vendor/lib 0 0 0755 0644 u:object_r:vendor_file:s0
set_perm $MODPATH/system/vendor/lib/hw 0 0 0755 u:object_r:vendor_hal_file:s0
```

Un truco para verlo sin root: desde `adb shell`, los ficheros mal etiquetados se leen sin problema y los buenos salen como `-?????????`. Si ves los tuyos y no los del sistema, la etiqueta está mal.

### El muro de verdad

Con todo corregido, el HAL de Xiaomi **arrancó**. Leyó el fabricante del módulo:

```
QCamera : MIPreview: mManufacturer = longcheer
```

Y se murió un paso después:

```
mct_shimlayer_process_module_init: Failed to open config node. errno 21
```

El stack de LineageOS no encuentra el nodo de configuración del kernel. Con el módulo, el kernel sacaba 1 `/dev/media` y 21 subdispositivos; sin él, 4 y 24, porque los nodos extra los creaba la parte del HAL de ArrowOS que sí funcionaba.

Total, que había cambiado una incompatibilidad por otra.

- El HAL de **ArrowOS** no entiende los blobs de **Xiaomi**.
- El HAL de **LineageOS** no entiende el kernel de **ArrowOS**.

Para usar LineageOS haría falta su kernel, y eso ya es instalar LineageOS. **En espacio de usuario no hay arreglo.** Quité el módulo, que dejaba el servicio reiniciándose en bucle y gastando batería para nada.

### Qué me llevo

Que un HAL de Android no es una pieza suelta: es un contrato entre el kernel, los blobs del fabricante y la capa de Qualcomm. Cambias una y a veces sale; si las tres vienen de sitios distintos, no hay módulo que lo salve.

Y una regla que me habría ahorrado dos intentos: **no elijas las librerías por el nombre**. `readelf -d` y a cerrar el árbol de dependencias. El nombre miente.

La cámara sigue sin ir. La solución de verdad sería volver a LineageOS 18.1, con kernel y vendor coherentes, y eso es reflashear y perder los datos. Es el móvil diario de mi padre, casi no usa la cámara, y prefiero no tocarlo. A veces lo correcto es dejarlo quieto.

---

## El post original (febrero de 2026)

## Introducción

En un cajón tenía un **Xiaomi Mi A2** criando polvo. El hardware está perfecto; fue Xiaomi el que dejó de darle soporte hace años. Se quedó en Android 10, sin parches ni actualizaciones, y cada vez más apps dejaban de ser compatibles.

Antes que tirarlo o dejarlo morir, le puse una **Custom ROM** para estirarle la vida. Iba a ser sencillo y acabó siendo una sucesión de ROMs equivocadas, enlaces muertos, proyectos abandonados y GApps que no funcionaban. Al final salió, y el teléfono quedó perfectamente funcional con un Android moderno.

Te cuento los problemas que me encontré, cómo los resolví y lo que instalé después para tener un móvil útil sin Google.

## Por qué una Custom ROM

Cuando el fabricante pasa de un dispositivo, hay tres salidas:

1. **Aguantarlo como está**: sin parches y con apps que van cayendo.
2. **Comprar otro**: fácil, caro y generas más basura.
3. **Ponerle una Custom ROM**: otra vida con Android actualizado.

La tercera es la que más me gusta si te apetece aprender y cacharrear. Y de paso generas menos residuos electrónicos.

## Conociendo el dispositivo: Xiaomi Mi A2

Antes de flashear nada, hay que saber qué tienes entre manos:

- **Nombre en código**: `jasmine_sprout`
- **Programa**: Android One (el Android "puro" de Google)
- **Sistema de particiones**: **A/B** (ya volveré a esto)
- **Último Android oficial**: Android 10
- **Estado**: End of Life (EOL), sin soporte del fabricante

El nombre en código (`jasmine_sprout`) es el dato que necesitas. Con eso buscas ROMs y recoveries. Si pones "Xiaomi Mi A2" a secas, te pueden aparecer resultados del Mi A2 Lite, que es otro dispositivo completamente distinto.

### ¿Qué son las particiones A/B?

Los móviles antiguos tienen una sola partición de sistema. El Mi A2 tiene **dos**, slot A y slot B. Arranca de una y la otra se usa para actualizar. Eso trae consecuencias:

- **No hay recovery aparte**: comparte espacio con el boot.
- **TWRP no siempre se lleva bien**: en algunos A/B da guerra.
- **Hay que flashear en el slot bueno**: si te equivocas, puedes acabar con un sistema que no arranca.

## Preparación: Herramientas desde Linux

Todo desde **Ubuntu**. Para estas cosas es más cómodo que Windows: ni drivers raros ni programas de terceros.

```bash
sudo apt install adb fastboot
```

Con eso vas sobrado. En Windows toca instalar drivers USB de Xiaomi, el SDK de Android y cruzar los dedos. En Linux enchufas y ya.

### Verificar la conexión

```bash
# Con el teléfono conectado y depuración USB activada
adb devices

# Debería mostrar algo como:
# List of devices attached
# XXXXXXXX    device
```

Si sale `unauthorized`, acepta el aviso de depuración en el móvil.

## Paso 1: Desbloquear el Bootloader

El bootloader decide qué software puede arrancar. De fábrica viene bloqueado para que no le instales software no oficial.

### Activar las opciones de desarrollador

1. Ve a **Ajustes → Acerca del teléfono**
2. Toca **Número de compilación** 7 veces seguidas
3. Vuelve a Ajustes y verás **Opciones de desarrollador**
4. Activa **Desbloqueo OEM** y **Depuración USB**

### Desbloquear

```bash
# Reiniciar en modo bootloader
adb reboot bootloader

# Desbloquear (ESTO BORRA TODOS LOS DATOS)
fastboot flashing unlock
```

**IMPORTANTE**: esto **borra el teléfono entero**. Haz copia de todo. Y te quedas sin garantía, aunque en un móvil de 2018 da un poco igual.

Confirma en la pantalla con volumen y power.

## Paso 2: La odisea de encontrar la ROM correcta

Aquí empieza la aventura. Encontrar una ROM para un trasto abandonado no es tan fácil como parece.

### Intento 1: LineageOS Oficial

Primero **LineageOS**, la más conocida y fiable. Entré en su web, busqué el Mi A2 y nada. **El soporte oficial de jasmine_sprout estaba retirado (EOL)**. Ya no hay builds oficiales.

### Intento 2: PixelExperience

Luego **PixelExperience**, que imita un Pixel. Pero **el proyecto cerró**. Ya no existe. Quedan forks como PixelOS, pero no tenían soporte para el Mi A2.

### Intento 3: El enlace equivocado

En un foro encontré un enlace pintón. Lo bajé, leí las instrucciones y... era una ROM para un **Samsung Galaxy S5**. Sí, me descargué la ROM equivocada entera. Lección: **comprueba el nombre en código** antes de flashear.

### Intento 4: XDA al rescate

Hice lo que debería haber hecho al principio: buscar `jasmine_sprout` en **XDA Developers**.

Di con un hilo de **LineageOS 18.1 Unofficial** mantenido por un dev de la comunidad. No es oficial, pero actualiza a menudo y los usuarios hablan bien.

## Paso 3: Instalar el Recovery

Para una Custom ROM hace falta un **recovery** propio. Es un mini sistema con el que flasheas, haces backups y formateas particiones.

### TWRP vs Lineage Recovery

Dos opciones:

- **TWRP**: el más famoso, táctil y con muchas opciones. En A/B puede dar problemas.
- **Lineage Recovery**: más soso, de texto, pero se lleva bien con A/B.

Elegí **Lineage Recovery** porque era el que recomendaba el dev de la ROM.

### Flashear el Recovery

```bash
# Asegurarte de estar en modo bootloader
adb reboot bootloader

# Flashear el recovery en la partición boot
fastboot flash boot recovery.img

# Reiniciar en recovery
fastboot reboot recovery
```

### El truco de "Reboot to Recovery"

En A/B hay que tener cuidado: después de flashear el recovery, **no reinicies normal**. Usa "Reboot to Recovery" desde el recovery o desde fastboot. Si reinicias normal, el sistema puede pisarte el recovery recién puesto.

## Paso 4: Instalar la ROM

Ya en el recovery, es fácil:

```bash
# Desde el recovery, activar el modo sideload
# (seleccionar "Apply update" → "Apply from ADB")

# Desde tu PC, enviar la ROM
adb sideload lineage-18.1-jasmine_sprout.zip
```

Espera a que acabe (unos minutos) y **no reinicies todavía**.

## Paso 5: El drama de las GApps

Aquí vino uno de los líos gordos. Para tener Play Store y servicios de Google hay que poner **GApps** aparte, porque LineageOS no las trae por temas legales.

### El problema

Probé varias:

- **MindTheGapps**: error al instalar.
- **LiteGApps**: los mismos errores.
- **NikGApps**: tampoco.

En el hilo de XDA vi que **a mucha gente le pasaba lo mismo con esta ROM**. Era un problema conocido y sin solución clara entonces.

### La decisión

Dos caminos:

1. Seguir probando combinaciones de ROM + GApps.
2. Usar el teléfono **sin Google** y tirar de alternativas.

Elegí el segundo. Y fue una de las mejores decisiones. De eso hablo más abajo.

## La opción nuclear: Convertir Mi A2 en Mi 6X

Un dato que descubrí investigando: el **Mi A2** y el **Mi 6X** son **el mismo hardware**. La diferencia es que uno trae Android One y el otro MIUI.

En XDA hay quien **convierte el Mi A2 en Mi 6X** flasheando el firmware del 6X. Así se abren más ROMs, porque el 6X (`wayne`) tiene más comunidad, incluidas ROMs con Android 14 y 15.

No lo hice porque LineageOS ya me iba bien, pero es una opción si quieres más variedad.

## Paso 6: Root con Magisk (Opcional)

Si quieres root, **Magisk**:

1. Baja el APK de su GitHub oficial.
2. Cambia `.apk` por `.zip`.
3. Flashea el zip desde el recovery con `adb sideload`.

```bash
# Renombrar
mv Magisk-v27.0.apk Magisk-v27.0.zip

# Flashear desde recovery
adb sideload Magisk-v27.0.zip
```

Magisk da root systemless: no toca la partición del sistema, así que las actualizaciones futuras son menos dolorosas.

**¿Para qué quieres root?** Para quitar bloatware, usar apps que lo piden (Titanium Backup, AdAway), personalizar a fondo o poner módulos como Viper4Android para el audio.

## Paso 7: Apps alternativas - Vida sin Google

Esta fue la parte que más me sorprendió. Se puede llevar un teléfono perfectamente sin servicios de Google.

### Aurora Store - Play Store sin cuenta Google

**Aurora Store** es otro cliente de Play Store. Bajas apps de Play Store **sin cuenta de Google** y sin los servicios instalados.

- Cuenta anónima
- Las mismas APKs que la oficial
- Interfaz limpia, sin bloatware
- Actualizaciones automáticas

### NewPipe - YouTube sin anuncios ni rastreo

**NewPipe** es un cliente de YouTube abierto que no usa la API de Google:

- **Sin anuncios** (ni bloqueador hace falta)
- **Reproducción en segundo plano** (lo que cobra Premium)
- **Descarga de vídeo y audio**
- **Sin cuenta de Google**
- Importa tus suscripciones de YouTube

Para mí es mejor que la app oficial en varias cosas.

### Otras apps útiles

- **F-Droid**: tienda de código abierto, con muchas apps de privacidad y utilidades.
- **Obtainium**: actualiza apps bajándolas de GitHub/GitLab.

## Problemas que tuve y cómo los solucioné

### "No puedo encontrar mi dispositivo con adb"

**Problema**: `adb devices` no mostraba nada.

**Solución**: revisar que la depuración USB estaba activa y que había aceptado el aviso en el móvil. En Linux a veces hacen falta reglas udev:

```bash
# Crear regla udev para Xiaomi
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="2717", MODE="0666", GROUP="plugdev"' | sudo tee /etc/udev/rules.d/51-android.rules
sudo udevadm control --reload-rules
```

### "El recovery no arranca"

**Problema**: después de flashear el recovery, arrancaba el sistema normal.

**Solución**: en A/B hay que vigilar los slots. Usé `fastboot --set-active=a` para ponerme en el bueno y reinicié directo a recovery, sin pasar por el sistema.

### "La ROM no instala por firma"

**Problema**: el recovery rechazaba la ROM por la firma.

**Solución**: en Lineage Recovery, desactivar la verificación de firma antes de instalar. Es lo normal con ROMs no oficiales.

### El bootloop

**Problema**: después de instalar, el teléfono se reiniciaba en bucle con el logo.

**Solución**: formatear data desde el recovery (se borra todo) y volver a flashear. Los bootloops suelen venir de restos del sistema viejo que no encajan con la ROM nueva.

## Disclaimers importantes

Antes de lanzarte:

- **Garantía**: desbloquear el bootloader te la quita.
- **Brick**: si sale mal, puedes dejar el móvil inservible (aunque el Mi A2 es difícil de matar del todo gracias al modo EDL).
- **Backup**: saca fotos, contactos y todo lo importante.
- **Lee**: pásate por el hilo de XDA entero antes de flashear. Los comentarios valen oro.
- **Batería**: al menos un 70%.

## Conclusión

Empezó como "instalo una ROM y listo" y acabó en horas de buscar, probar y aprender. Mereció la pena:

- **Android actualizado**, no el Android 10 abandonado.
- **Más rápido** que el original (las Custom ROMs suelen ir más finas).
- **Sin bloatware**.
- **Apps alternativas** que en varios casos son mejores.
- **Conocimiento** de cómo funciona Android por dentro.

Un móvil que iba al cajón sirve hoy para navegar, ver vídeos, escuchar música, mensajería y bastante más.

Si tienes uno viejo criando polvo, pruébalo antes de tirarlo. Ahorras dinero, generas menos basura electrónica y aprendes cosas que mucha gente no llega a ver.

---

*Si te surge alguna duda o quieres contar tu experiencia con Custom ROMs, me tienes en [LinkedIn](https://linkedin.com/in/raul-casado) o [GitHub](https://github.com/RaulCasado).*
