---
title: 'Minecraft Server with Docker on an Old PC (Cobblemon + ZRAM)'
description: 'How I built a modded Minecraft server (Cobblemon) with Docker Compose on an old PC running Ubuntu Server: ZRAM, Aikar flags, CLI mod management and admin commands.'
pubDate: '2026-02-08'
heroImage: '../../../assets/blog/minecraft.webp'
heroImageAlt: 'Minecraft server with Docker'
tags: ['devops', 'linux']
lang: 'en'
---

## Introduction

A few weeks ago I set out to do something many people think needs an expensive dedicated server: set up a **stable modded Minecraft server (Cobblemon)** to play with friends. I did it on an old PC I have at home that I lovingly call "Servercito" (little server), running **Ubuntu Server**, without spending a single euro on hosting.

This post is about the whole process: how I set up Docker, how I tuned the RAM, how I manage mods from the terminal, a few admin tricks and the problems I ran into. If you have an old PC lying around, maybe some of this helps.

## The "Low-Spec" Philosophy: You Don't Need Super Hardware

### The Challenge

My "Servercito" is no beast. It's an old PC with limited resources, but enough to run a modded Minecraft server for a small group of friends. You don't need the best hardware; optimizing what you have goes a long way.

### Memory Management: ZRAM and Swap

The first thing that gave me trouble was RAM. Java is a memory-hungry monster, and if the OS runs out of RAM, Linux's **OOM Killer** (Out of Memory) kills the process without asking. To avoid that:

- **ZRAM**: compresses RAM in real time. Instead of keeping uncompressed data around, ZRAM creates a compressed swap block in memory. That buys you room before the system starts hitting the disk.
- **Disk Swap**: the safety net. If ZRAM fills up, the system uses disk swap before killing processes.

### Monitoring with htop

`htop` became my best friend. It's a real-time monitor that shows you how much RAM and CPU each process is eating. There's nothing better for spotting a server that's running out of memory.

```bash
htop
```

One glance and you know if the server is fine or if you need to change something.

## The Heart: Docker and Docker Compose

### Why Docker

Docker lets you spin the server up and tear it down in seconds. If something breaks, you delete the container and start over without touching your system. Backups are just copying a folder. And everything stays isolated, so you don't have to install Java directly on the system.

### The itzg/minecraft-server Image

It's the reference image for Minecraft servers on Docker. It supports Vanilla, Fabric, Forge, Modrinth modpacks and a few more things. You configure all of it through environment variables.

### docker-compose vs docker compose

A detail that trips up a lot of people:

- `docker-compose` (with hyphen): the old version (v1), written in Python. It's deprecated.
- `docker compose` (without hyphen): the modern version (v2), a native Docker plugin written in Go. Faster, and the one you should use.

If you type `docker-compose` and it works, you probably have both installed. Even so, use `docker compose`.

### The docker-compose.yml

This is the file that controls everything. Here's my configuration (adapted):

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
      WHITELIST: "YourUsername"
      OPS: "YourUsername"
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
      - SUBDOMAINS=your-subdomain
      - TOKEN=your-token-here
    restart: unless-stopped
```

There are four things worth checking:

- `MEMORY: "6G"`: the RAM you give the Java server. Adjust it to your hardware.
- `mem_limit: 7g`: Docker's hard limit. If the container tries to go over 7GB, Docker cuts it off. That keeps the host safe when Java gets greedy with memory.
- `USE_AIKAR_FLAGS: "true"`: enables Aikar's flags, which tune Java's Garbage Collector for Minecraft servers. Less lag, fewer memory spikes.
- `OVERRIDE_SERVER_PROPERTIES: "true"`: makes environment variables overwrite the existing `server.properties`. Without this, changing `MAX_PLAYERS` wouldn't do anything if the file already exists.

### DuckDNS: Dynamic IP Solved

If your ISP gives you a dynamic IP (the usual), you need a dynamic DNS service so your friends can always connect to the same address. **DuckDNS** is free and I put it in the `docker-compose.yml` itself as another service. It updates on its own, no scripts or cron.

## CLI Mod Management: Ferium

### What is Ferium

When the server has no graphical interface (it's an Ubuntu Server), managing mods by hand is a pain. **Ferium** is a command-line tool for adding, updating and removing Minecraft mods from the terminal.

```bash
# Add a mod
ferium add lithium

# Update all mods
ferium upgrade

# List installed mods
ferium list
```

### Essential Performance Mods

On limited hardware, I'd call these mandatory:

- **Lithium**: optimizes game logic (mob AI, pathfinding, redstone). No visual changes.
- **FerriteCore**: cuts RAM usage a lot because it stores internal data more efficiently.
- **ModernFix**: fixes a bunch of base game inefficiencies. Complements Lithium.
- **Krypton**: optimizes networking. Better packet compression and less bandwidth.

### Useful Technical Mods

- **Chunky**: pre-generates the world so there's no lag when players explore new areas. Generating chunks on the fly is what causes the most lag.
- **Carpet Mod**: lets you create bots with `/player spawn` that keep areas loaded. Handy for automatic farms (like honey farms) without a real client connected.

## "Admin Ninja" Tricks

### Managing Without Entering the Game

You don't need to open Minecraft to manage the server. From the terminal:

```bash
# Add someone to the whitelist
docker exec -i minecraft-cobbleverse mc-send-to-console whitelist add PlayerName

# Give admin permissions
docker exec -i minecraft-cobbleverse mc-send-to-console op PlayerName

# Run any server command
docker exec -i minecraft-cobbleverse mc-send-to-console say Hello everyone!
```

### Inspecting Datapacks Without Extracting

A trick I use a lot: you can look inside datapacks and JARs without extracting them with `unzip`. It helped me check Cobblemon gym leader teams and their stats (IVs/EVs):

```bash
# List files inside a zip
unzip -l COBBLEVERSE-RCT-DP.zip

# View a specific file's content without extracting
unzip -p COBBLEVERSE-RCT-DP.zip path/to/file.json | python3 -m json.tool
```

### Logs: Your Window Into the Server

```bash
# View the last 20 log messages
docker logs --tail 20 minecraft-cobbleverse

# Follow logs in real time (Ctrl+C to exit)
docker logs -f minecraft-cobbleverse

# Combine both: last 20 + follow in real time
docker logs --tail 20 -f minecraft-cobbleverse
```

### Basic Docker Compose Commands

```bash
# Start the server (in background)
docker compose up -d

# Stop the server
docker compose down

# Check container status
docker ps

# Restart the server
docker compose restart

# Check resource usage
docker stats minecraft-cobbleverse
```

## Problems We Had and How We Solved Them

### Corrupted JSONs

One day the server stopped booting with a `JsonSyntaxException` in Cobblemon files. Some temporary JSON files had become corrupted. I found the broken files by reading the stack trace in the logs and deleted them. The server regenerates them on startup.

**Lesson**: the `config/` folder is not the same as the temporary files in the `data/` root. Config files can be edited; temporary ones can be deleted without worry.

### RAM: Finding the Balance

At first I gave the server too much RAM and the host didn't have enough memory left to work. The OOM Killer took the process down.

**Solution**: adjust `MEMORY` (Java RAM) and `mem_limit` (the Docker limit), always leaving something for the OS. If you have 8GB in total, don't give 8GB to the server. Give it 5 or 6GB and leave the rest for Linux, Docker and Java's overhead.

### Crash Loops from Incompatible Mods

Sometimes the server got stuck in a crash loop after adding a new mod. When that happens, read the crash report: it tells you which mod is causing trouble.

```bash
# Check recent logs to find the error
docker logs --tail 100 minecraft-cobbleverse | grep -i "error\|caused by\|crash"
```

### Linux Permissions on Docker Volumes

The classic one: Docker creates files as an internal user, and then you can't touch them from outside. Or the other way around, you restore a backup with `sudo` and Docker can't read anything.

**Solution**: check that the files in `./data` belong to your user:

```bash
sudo chown -R $USER:$USER ./data
```

The `itzg/minecraft-server` image is smart and fixes permissions on startup, but if you restore backups by hand, keep this in mind.

## Alternatives If You Don't Have Hardware

If you don't have an old PC handy, there are free options too:

- **Oracle Cloud Free Tier**: gives you ARM instances (Ampere) with up to 24GB of RAM and 4 CPUs for free permanently. More than enough for a Minecraft server.
- **Minecraft hosting services**: Aternos (free but limited) or paid servers like Apex Hosting.

Doing it yourself has an advantage: you learn Linux, Docker, networking and system administration for real.

## Conclusion

Setting up a modded Minecraft server on an old PC with Docker isn't rocket science, but it has its pitfalls. What I take away:

1. Docker isolates and simplifies. Spin up, tear down, make backups, everything is cleaner.
2. Optimize RAM: ZRAM, Aikar flags and sensible memory limits.
3. Performance mods really help: Lithium, FerriteCore, ModernFix, Krypton.
4. You can manage everything from the terminal. No graphical interface needed for anything.
5. You don't need super hardware. With an old PC and the right tweaks you get a stable server for a small group.

And the best part is what you learn along the way: Linux, Docker, networking and system administration. Stuff that's useful for much more than Minecraft.

---

*If you have any questions or want to share your experience setting up servers, reach out on [LinkedIn](https://linkedin.com/in/raul-casado) or [GitHub](https://github.com/RaulCasado).*
