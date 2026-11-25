---
title: 'Servidor de Minecraft con Docker en un PC viejo (Cobblemon + ZRAM)'
description: 'Cómo monté un servidor de Minecraft con mods (Cobblemon) usando Docker Compose en un PC antiguo con Ubuntu Server: ZRAM, flags de Aikar, mods por terminal y comandos de admin.'
pubDate: '2026-02-08'
heroImage: '../../../assets/blog/minecraft.webp'
heroImageAlt: 'Servidor de Minecraft con Docker'
tags: ['devops', 'linux']
lang: 'es'
---

## Introducción

Hace unas semanas me propuse algo que mucha gente piensa que necesita un servidor dedicado caro: montar un **servidor de Minecraft modded (Cobblemon)** estable para jugar con amigos. Lo hice en un PC viejo que tengo en casa y al que llamo cariñosamente "Servercito", con **Ubuntu Server**, sin gastar ni un euro en hosting.

Aquí cuento todo el proceso: cómo configuré Docker, cómo ajusté la RAM, cómo llevo los mods desde la terminal, algunos trucos de administración y los problemas que me fui encontrando. Si tienes un PC viejo por casa, igual te sirve lo que hice.

## La Filosofía "Low-Spec": No necesitas un super hardware

### El reto

Mi "Servercito" no es ninguna bestia. Es un PC antiguo, con recursos limitados, pero le llega para correr un servidor de Minecraft modded para un grupo pequeño de amigos. No hace falta el mejor hardware; con optimizar lo que tienes se llega bastante lejos.

### Gestión de memoria: ZRAM y Swap

Lo primero que me dio problemas fue la RAM. Java es un monstruo que se come la memoria, y si el sistema operativo se queda sin RAM, el **OOM Killer** (Out of Memory) de Linux mata el proceso sin preguntar. Para evitarlo:

- **ZRAM**: comprime la RAM en tiempo real. En vez de tener datos sin comprimir ocupando sitio, ZRAM crea un bloque de swap comprimido directamente en memoria. Así ganas margen antes de que el sistema empiece a tirar de disco.
- **Swap en disco**: la red de seguridad. Si ZRAM se llena, el sistema usa swap en disco antes de matar procesos.

### Monitorización con htop

`htop` se convirtió en mi mejor amigo. Es un monitor en tiempo real que te enseña cuánta RAM y CPU chupa cada proceso. Para detectar si el servidor se está quedando sin memoria no hay nada mejor.

```bash
htop
```

Un vistazo y ya sabes si el servidor va bien o si toca ajustar algo.

## El Corazón: Docker y Docker Compose

### Por qué Docker

Docker te deja levantar y tirar el servidor en segundos. Si algo se rompe, borras el contenedor y vuelves a empezar sin tocar tu sistema. Los backups son copiar una carpeta y ya. Y todo queda aislado, así que no tienes que instalar Java a pelo en el sistema.

### La imagen itzg/minecraft-server

Es la imagen de referencia para servidores de Minecraft en Docker. Soporta Vanilla, Fabric, Forge, modpacks de Modrinth y unas cuantas cosas más. Se configura entera por variables de entorno.

### docker-compose vs docker compose

Un detalle que lía a bastante gente:

- `docker-compose` (con guión): la versión antigua (v1), escrita en Python. Está deprecada.
- `docker compose` (sin guión): la versión moderna (v2), un plugin nativo de Docker escrito en Go. Más rápida, y la que deberías usar.

Si escribes `docker-compose` y funciona, seguramente tengas las dos instaladas. Aun así, usa `docker compose`.

### El docker-compose.yml

Este es el archivo que lo controla todo. Esta es mi configuración (adaptada):

```yaml
version: '3.8'

services:
  minecraft:
    container_name: minecraft-cobbleverse
    image: itzg/minecraft-server
    restart: unless-stopped
    ports:
      - "25565:25565"
    environment:
      EULA: "TRUE"
      TYPE: "MODRINTH"
      VERSION: "1.21.1"
      MEMORY: "6G"
      MODRINTH_MODPACK: "cobbleverse"
      MODRINTH_MODPACK_VERSION: "1.7.0c"
      MAX_PLAYERS: "5"
      ENABLE_WHITELIST: "true"
      WHITELIST: "TuUsuario"
      OPS: "TuUsuario"
      OVERRIDE_SERVER_PROPERTIES: "true"
      USE_AIKAR_FLAGS: "true"
      ENABLE_ROLLING_LOGS: "true"
      REMOVE_OLD_MODS: "true"
    mem_limit: 7g
    volumes:
      - ./data:/data
    tty: true
    stdin_open: true

  duckdns:
    image: lscr.io/linuxserver/duckdns
    container_name: duckdns
    environment:
      - SUBDOMAINS=tu-subdominio
      - TOKEN=tu-token-aqui
    restart: unless-stopped
```

Hay cuatro cosas que conviene mirar:

- `MEMORY: "6G"`: la RAM que le das al servidor de Java. Ajústala a tu hardware.
- `mem_limit: 7g`: el límite duro de Docker. Si el contenedor intenta pasar de 7GB, Docker lo corta. Así proteges el host si Java se emociona con la memoria.
- `USE_AIKAR_FLAGS: "true"`: activa los flags de Aikar, que ajustan el Garbage Collector de Java para servidores de Minecraft. Menos lag y menos picos de memoria.
- `OVERRIDE_SERVER_PROPERTIES: "true"`: hace que las variables de entorno machaquen el `server.properties` que ya exista. Sin esto, cambiar `MAX_PLAYERS` no serviría de nada si el archivo ya está creado.

### DuckDNS: IP dinámica resuelta

Si tu ISP te da IP dinámica (lo normal), necesitas un servicio de DNS dinámico para que tus amigos se conecten siempre a la misma dirección. **DuckDNS** es gratis y lo metí en el propio `docker-compose.yml` como otro servicio. Se actualiza solo, sin scripts ni cron.

## Gestión de Mods por Terminal: Ferium

### Qué es Ferium

Cuando el servidor no tiene interfaz gráfica (es un Ubuntu Server), llevar los mods a mano es un rollo. **Ferium** es una herramienta de línea de comandos para añadir, actualizar y quitar mods de Minecraft desde la terminal.

```bash
# Añadir un mod
ferium add lithium

# Actualizar todos los mods
ferium upgrade

# Listar mods instalados
ferium list
```

### Mods esenciales de rendimiento

Con hardware limitado, estos mods me parecen obligatorios:

- **Lithium**: optimiza la lógica del juego (IA de mobs, pathfinding, redstone). No cambia nada visualmente.
- **FerriteCore**: baja el consumo de RAM una barbaridad porque guarda mejor los datos internos.
- **ModernFix**: arregla unas cuantas ineficiencias del juego base. Complementa a Lithium.
- **Krypton**: optimiza la red. Comprime mejor los paquetes y gasta menos ancho de banda.

### Mods técnicos útiles

- **Chunky**: pregenera el mundo para que no haya lag cuando los jugadores exploran zonas nuevas. Generar chunks sobre la marcha es lo que más lag provoca.
- **Carpet Mod**: sirve para crear bots con `/player spawn` que mantienen zonas cargadas. Viene muy bien para granjas automáticas (como la de miel) sin tener un cliente conectado.

## Trucos de "Admin Ninja"

### Gestión sin entrar al juego

No hace falta abrir Minecraft para administrar el servidor. Desde la terminal:

```bash
# Añadir a alguien a la whitelist
docker exec -i minecraft-cobbleverse mc-send-to-console whitelist add NombreJugador

# Dar permisos de administrador
docker exec -i minecraft-cobbleverse mc-send-to-console op NombreJugador

# Ejecutar cualquier comando del servidor
docker exec -i minecraft-cobbleverse mc-send-to-console say Hola a todos!
```

### Inspeccionar datapacks sin descomprimir

Un truco que uso bastante: puedes mirar dentro de datapacks y JARs sin descomprimirlos con `unzip`. Me sirvió para ver los equipos de los líderes de gimnasio de Cobblemon y sus stats (IVs/EVs):

```bash
# Ver la lista de archivos dentro de un zip
unzip -l COBBLEVERSE-RCT-DP.zip

# Ver el contenido de un archivo específico sin extraer
unzip -p COBBLEVERSE-RCT-DP.zip ruta/al/archivo.json | python3 -m json.tool
```

### Logs: tu ventana al servidor

```bash
# Ver los últimos 20 mensajes del log
docker logs --tail 20 minecraft-cobbleverse

# Seguir los logs en tiempo real (Ctrl+C para salir)
docker logs -f minecraft-cobbleverse

# Combinar ambos: últimos 20 + seguir en tiempo real
docker logs --tail 20 -f minecraft-cobbleverse
```

### Comandos básicos de Docker Compose

```bash
# Levantar el servidor (en segundo plano)
docker compose up -d

# Parar el servidor
docker compose down

# Ver el estado de los contenedores
docker ps

# Reiniciar el servidor
docker compose restart

# Ver los recursos que consume
docker stats minecraft-cobbleverse
```

## Problemas que tuvimos y cómo los resolvimos

### JSONs corruptos

Un día el servidor dejó de arrancar con un `JsonSyntaxException` en archivos de Cobblemon. Algunos JSON temporales se habían corrompido. Localicé los archivos rotos mirando el stack trace de los logs y los borré. El servidor los vuelve a generar al arrancar.

**Lección**: la carpeta `config/` no es lo mismo que los archivos temporales de la raíz de `data/`. Los de config se pueden editar; los temporales se pueden borrar sin miedo.

### La RAM: encontrar el equilibrio

Al principio le di demasiada RAM al servidor y el host se quedó sin memoria para funcionar. El OOM Killer se llevó el proceso por delante.

**Solución**: ajustar `MEMORY` (la RAM de Java) y `mem_limit` (el límite de Docker) dejando siempre algo para el sistema operativo. Si tienes 8GB en total, no le des 8GB al servidor. Dale 5 o 6GB y deja el resto para Linux, Docker y el overhead de Java.

### Crash loops por mods incompatibles

Alguna vez el servidor se quedó en bucle de crashes al añadir un mod nuevo. Cuando pasa eso, lee el crash report: te dice qué mod está dando por saco.

```bash
# Ver los últimos logs para encontrar el error
docker logs --tail 100 minecraft-cobbleverse | grep -i "error\|caused by\|crash"
```

### Permisos de Linux en volúmenes Docker

El clásico: Docker crea archivos con un usuario interno y luego no hay manera de tocarlos desde fuera. O al revés, restauras un backup con `sudo` y Docker ya no puede leer nada.

**Solución**: comprobar que los archivos de `./data` son de tu usuario:

```bash
sudo chown -R $USER:$USER ./data
```

La imagen `itzg/minecraft-server` es lista y arregla los permisos al arrancar, pero si restauras backups a mano, tenlo en cuenta.

## Alternativas si no tienes hardware

Si no tienes un PC viejo a mano, también hay opciones gratis:

- **Oracle Cloud Free Tier**: da instancias ARM (Ampere) con hasta 24GB de RAM y 4 CPUs gratis de forma permanente. Para un servidor de Minecraft sobra.
- **Servicios de hosting de Minecraft**: Aternos (gratis pero limitado) o servidores de pago como Apex Hosting.

Hacerlo tú tiene una ventaja: aprendes Linux, Docker, redes y administración de sistemas de verdad.

## Conclusión

Montar un servidor de Minecraft modded en un PC viejo con Docker no es ciencia espacial, pero tiene sus trampas. Lo que me llevo:

1. Docker aísla y simplifica. Levantar, tirar, hacer backups, todo queda más limpio.
2. Optimiza la RAM: ZRAM, flags de Aikar y límites de memoria bien puestos.
3. Los mods de rendimiento ayudan de verdad: Lithium, FerriteCore, ModernFix, Krypton.
4. Se puede administrar todo por terminal. No necesitas interfaz gráfica para nada.
5. No hace falta super hardware. Con un PC viejo y los ajustes correctos tienes un servidor estable para un grupo pequeño.

Y lo mejor es lo que aprendes por el camino: Linux, Docker, redes y administración de sistemas. Cosas que te sirven para mucho más que Minecraft.

---

*Si tienes alguna pregunta o quieres contar tu experiencia montando servidores, escríbeme por [LinkedIn](https://linkedin.com/in/raul-casado) o [GitHub](https://github.com/RaulCasado).*
