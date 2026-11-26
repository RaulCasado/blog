---
title: 'Cómo adelgacé mi portátil sin reinstalar Ubuntu'
description: 'Auditoría de arranque, telemetría, snaps y batería en un ThinkBook con Ubuntu: de 27,7 s a 22,9 s, de 6,6 GB a 5,6 GB de snaps y menos servicios. Lo que medí, lo que rompí y lo que dejé pendiente.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/laptop-cover.jpg'
heroImageAlt: 'Un portátil con código en la pantalla sobre un escritorio'
tags: ['linux', 'devops']
lang: 'es'
---

Mi portátil es un Lenovo ThinkBook 16 G7 ARP, con un Ryzen 5 7535HS, 16 GB de RAM y Ubuntu 26.04. Un día tardaba 27,7 segundos en arrancar y no sabía por qué. Tenía tres navegadores, 19 snaps, servicios que no usaba y una carpeta de snapshots de Firefox de 1,46 GB. No quería reinstalar. Quería medir.

Esto es lo que encontré, lo que cambié y lo que todavía queda.

## El diagnóstico: 27,7 segundos y 34 servicios

Lo primero fue separar el arranque total del arranque en espacio de usuario. El total eran 27,7 s. El de usuario, 12,45 s. Ahí estaba la primera pista: el sistema tardaba más en levantar servicios que en cargar el kernel.

Los números de partida:

- 34 servicios del sistema en ejecución.
- 19 snaps instalados.
- 35 montajes squashfs.
- 6,6 GB en `/var/lib/snapd`.
- 14.017 MB de RAM visibles, no 16 GB, porque `kdump` reservaba 512 MB.

No había telemetría enviando datos. Eso lo comprobé antes de tocar nada. Lo que había eran componentes dormidos, servicios sin uso y peso de Snap. Que no envíe datos no significa que no ocupe.

## Lo que desactivé y por qué

La lista larga:

- `apport` y `whoopsie`: los volcados de fallos pueden contener memoria de procesos y `whoopsie` los sube a Canonical. Los deshabilité y purgué. Efecto secundario: sin `apport`, un programa que falle deja un fichero `core` en su directorio de trabajo.
- `motd-news.timer` y `apt_news`: las únicas consultas periódicas a Canonical. Fuera.
- `ubuntu-report`: envía datos de hardware al cambiar de versión. Fuera.
- `ModemManager`: no tengo módem.
- `thermald`: es de Intel y la CPU es AMD. No tiene sentido.
- `cups-browsed`: solo descubre impresoras de red. No la uso.
- `NetworkManager-wait-online`: retrasaba el arranque 6,9 segundos. Fuera.

También purgué `gnome-weather`, `gnome-characters`, `gnome-font-viewer`, `gnome-logs`, `ubuntu-docs` y `gnome-initial-setup`. No toqué los paquetes de accesibilidad (`orca`, `brltty`, `speech-dispatcher`) porque no sé cuándo los voy a necesitar y no molestan.

El escritorio siguió intacto. Ese era el miedo: quitarte telemetría y acabar sin GNOME. No pasó.

## Lo que cambié de paquete

VS Code estaba como snap *classic*. Un snap classic no aísla nada, así que sus capas no aportaban; además corría con `--no-sandbox` y por X11. Lo pasé al `.deb` de Microsoft. La configuración vive en `~/.config/Code` y `~/.vscode`, fuera del snap, así que no perdí nada.

`btop` estaba como snap y como apt. Me quedé con apt. Papirus estaba duplicado en snap y apt; me quedé con apt. Firefox ya estaba bien: `.deb` de Mozilla con un pin que bloquea el paquete puente de Ubuntu.

La limpieza asociada fue más grande que los paquetes:

- Un snapshot de Firefox de 1,46 GB.
- Una caché de `pnpm` obsoleta que bloqueó el primer `snap remove code`.
- Los backups `Code.bak` y `.vscode.bak`, 6,3 GB.
- Revisiones antiguas de snaps que seguían montadas.

También moví Docker del repositorio de `questing` (25.10, deshabilitado) al de `resolute`, para no quedarme sin actualizaciones de seguridad. Deshabilité `containerd` como servicio permanente: `docker.service` lo arranca cuando hace falta. `glances` estaba corriendo como servidor local de 55 MB y no lo usaba nadie; ahora se lanza a mano.

`lynis` tenía un timer diario que costaba 2 minutos 14 segundos de CPU y 507 MB de RAM. Lo pasé a semanal y acabé desinstalándolo. No era un servicio, era un trabajo pesado que no me daba nada que no supiera.

Y journald no tenía límite: ocupaba 1,3 GB con registros desde diciembre de 2025. Le puse 500 MB y quedó en 496 MB.

## El resultado

| Medida | Antes | Después |
|---|---:|---:|
| Arranque total | 27,7 s | 22,9 s |
| Arranque en espacio de usuario | 12,45 s | 8,68 s |
| Servicios del sistema | 34 | 29 |
| Snaps | 19 | 16 |
| Montajes squashfs | 35 | 30 |
| `/var/lib/snapd` | 6,6 GB | 5,6 GB |
| journald | 1,3 GB | 496 MB |

Es una sola medición en cada momento, no un laboratorio. No puedo decir que el arranque sea siempre 4,8 segundos más rápido. Puedo decir que la diferencia se midió así y que el cambio de `NetworkManager-wait-online` explica buena parte.

Tampoco puedo comparar el consumo de batería antes y después, porque la carga de trabajo era distinta en cada medición. Esa parte la dejé para otro día.

## La batería: por qué escribí mi propio medidor

Quería saber qué programa se comía la batería. La pantalla de Android te lo dice; en Linux no es tan fácil.

Probé lo que había:

- `atop` y `sysstat` guardan histórico, pero no GPU AMD ni correlación con la batería.
- `powertop` solo hace fotos puntuales.
- Mission Center, GNOME Usage, `btop` y `nvtop` solo muestran el estado en directo.
- `amdgpu_top` no tiene histórico.
- `scaphandre` y RAPL en AMD solo estiman la potencia del paquete.
- `netdata` y Prometheus son demasiado para esto.
- `upower` guarda el porcentaje y la tasa de batería, pero no los procesos.

Así que escribí `energylog`, un script de Python que usa solo la librería estándar, lee `/proc` y `/sys` y no necesita root. Cada 30 segundos guarda:

- Batería: porcentaje, potencia instantánea, energía restante y si está enchufado.
- Sistema: CPU total, RAM, swap.
- GPU: motores 3D, cómputo y vídeo, VRAM y GTT.
- Por aplicación: segundos de CPU, segundos de GPU, segundos de vídeo y RAM residente.
- Suspensiones: cuánto tiempo y cuánta batería se perdió mientras dormía.

Los procesos se agrupan por aplicación. Todos los procesos de Firefox cuentan como `firefox`. Los intérpretes se nombran con su script, por ejemplo `python3:energylog.py`.

El coste del servicio es ridículo: unos 11 MB de RAM, menos del 0,1 % de CPU con un intervalo de 30 segundos, y una base de datos de unos pocos MB al día. Borra lo que tenga más de 30 días.

La parte honesta: Linux no puede medir los vatios de cada proceso. `energylog` estima. Toma el percentil 10 de la potencia en batería como consumo base, reparte el excedente entre las apps según CPU, GPU y vídeo, y acumula el resto en "(resto de procesos)". Sirve para comparar apps entre sí, no para dar cifras exactas en vatios-hora.

## Lo que salió de la batería

Después de un mes de muestras, la base tenía 34.174 registros, de los cuales 9.467 eran en batería. Eso son 78,9 horas acumuladas funcionando sin enchufar, frente a 205,9 horas enchufado.

Los números que más me sorprendieron:

- Potencia media en batería: **4,97 W**.
- Mínimo: **1,1 W**.
- Máximo: **39,1 W**.
- Típico por la tarde-noche: **3,4 a 3,7 W**.
- Típico en horas de trabajo: **6 a 13 W**.

Con una batería de 42 Wh, eso significa que a 3,4 W podría aguantar unas 12 horas, a 13 W unas 3 horas y a 39 W menos de una. La media de 5 W no es una autonomía: es la mezcla de un portátil en reposo y un portátil trabajando.

La salud de la batería también estaba bien: 40,91 Wh de carga completa frente a 45 Wh de diseño, un 90,9 %, y 103 ciclos. No es una batería nueva, pero no está para cambiar.

El servicio también registró 10 suspensiones, 42,2 horas en total. No encontré nada raro ahí, pero ahora puedo saber cuánta batería se pierde mientras el portátil duerme.

Los límites del invento: hay un retraso de hasta 5 minutos porque escribe cada 10 muestras; la GPU solo se atribuye a tus procesos; los procesos muy cortos son invisibles; y `power_now` es una lectura instantánea, no una media. La atribución por app es una estimación del excedente sobre el consumo base. Sirve para comparar, no para certificar.

## Lo que aprendí

**El arranque no es la batería.** Puedes quitar 5 segundos de arranque y no cambiar nada en el consumo. Son dos problemas distintos y merecen dos mediciones distintas.

**Snap no es el enemigo.** Un snap confinado tiene sentido para Telegram. Un snap *classic* de VS Code no aísla nada y añade capas. La pregunta no es "snap sí o no", es "qué me aporta este formato en esta app".

**Quitar telemetría no rompe el escritorio.** Purgué `apport`, `whoopsie` y `ubuntu-report` y GNOME siguió funcionando. Lo que sí puede pasar es que un fallo deje un `core` en el directorio actual. Es un intercambio consciente.

**Los límites por defecto no son límites.** journald podía llegar a 4 GB y ocupaba 1,3 GB. `kdump` reservaba 512 MB. `lynis` gastaba 2 minutos de CPU al día. Nada de eso se ve hasta que lo miras.

**El shell importa.** En zsh, un script con `PKGS="a b c"; apt ... $PKGS` no separa las palabras como en bash. Me pasó. La solución es usar arrays (`PKGS=(a b c)` y `"${PKGS[@]}"`), que funciona en los dos.

## Lo que queda

- Las revisiones antiguas de snaps siguen montadas. Snapd las mantiene por defecto y reaparecen con cada actualización.
- `kdump` sigue reservando 512 MB. Solo hace falta si analizas *kernel panics*; podría quitarlo.
- `/var/crash` conserva tres informes antiguos de Chrome y Firefox, unos 17 MB. Ya no se generarán más.
- Medir el arranque en frío con `hyperfine` y los vatios por app con `energylog` en reposo y con la misma carga. Eso sí sería un experimento.

No reinstalé Ubuntu. No compré un portátil nuevo. Solo miré qué había dentro y quité lo que no hacía falta. A veces eso es todo el truco.

*Foto de portada: [Dawit en Unsplash](https://unsplash.com/photos/laptop-displaying-code-on-a-desk-dTmj5aXbKp4), bajo la [licencia Unsplash](https://unsplash.com/license).*
