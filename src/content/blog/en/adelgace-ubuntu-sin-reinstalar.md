---
title: 'How I Slimmed Down My Ubuntu Laptop Without Reinstalling It'
description: 'A boot, telemetry, snap and battery audit on a ThinkBook running Ubuntu: from 27.7s to 22.9s, from 6.6 GB to 5.6 GB of snaps and fewer services. What I measured, what I broke and what I left pending.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/laptop-cover.jpg'
heroImageAlt: 'A laptop with code on the screen on a desk'
tags: ['linux', 'devops']
lang: 'en'
---

My laptop is a Lenovo ThinkBook 16 G7 ARP, with a Ryzen 5 7535HS, 16 GB of RAM and Ubuntu 26.04. One day it took 27.7 seconds to boot and I did not know why. It had three browsers, 19 snaps, services I did not use and a 1.46 GB Firefox snapshot folder. I did not want to reinstall. I wanted to measure.

This is what I found, what I changed and what is still left.

## The diagnosis: 27.7 seconds and 34 services

The first thing was to separate total boot time from userspace boot time. The total was 27.7s. Userspace was 12.45s. That was the first clue: the system took longer to start services than to load the kernel.

The starting numbers:

- 34 system services running.
- 19 snaps installed.
- 35 squashfs mounts.
- 6.6 GB in `/var/lib/snapd`.
- 14,017 MB of visible RAM, not 16 GB, because `kdump` reserved 512 MB.

There was no telemetry sending data. I checked that before touching anything. What there was: dormant components, unused services and the weight of Snap. Just because it is not sending data does not mean it is not taking space.

## What I disabled and why

The long list:

- `apport` and `whoopsie`: crash dumps can contain process memory and `whoopsie` uploads them to Canonical. I disabled and purged them. Side effect: without `apport`, a program that crashes leaves a `core` file in its working directory.
- `motd-news.timer` and `apt_news`: the only periodic requests to Canonical. Gone.
- `ubuntu-report`: sends hardware data when you change versions. Gone.
- `ModemManager`: I have no modem.
- `thermald`: it is for Intel and the CPU is AMD. It makes no sense.
- `cups-browsed`: it only discovers network printers. I do not use one.
- `NetworkManager-wait-online`: it delayed boot by 6.9 seconds. Gone.

I also purged `gnome-weather`, `gnome-characters`, `gnome-font-viewer`, `gnome-logs`, `ubuntu-docs` and `gnome-initial-setup`. I did not touch the accessibility packages (`orca`, `brltty`, `speech-dispatcher`) because I do not know when I will need them and they do not get in the way.

The desktop stayed intact. That was the fear: remove telemetry and end up without GNOME. It did not happen.

## What I changed about packages

VS Code was a *classic* snap. A classic snap isolates nothing, so its layers added nothing; it also ran with `--no-sandbox` and through X11. I moved it to Microsoft's `.deb`. The config lives in `~/.config/Code` and `~/.vscode`, outside the snap, so I lost nothing.

`btop` was installed as a snap and via apt. I kept apt. Papirus was duplicated in snap and apt; I kept apt. Firefox was already fine: Mozilla's `.deb` with a pin that blocks the Ubuntu snap stub.

The cleanup was bigger than the packages:

- A 1.46 GB Firefox snapshot.
- An obsolete `pnpm` cache that blocked the first `snap remove code`.
- The `Code.bak` and `.vscode.bak` backups, 6.3 GB.
- Old snap revisions that were still mounted.

I also moved Docker from the `questing` (25.10, disabled) repository to `resolute`, so I would not be left without security updates. I disabled `containerd` as a permanent service: `docker.service` starts it when needed. `glances` was running as a local 55 MB server and nobody used it; now I launch it by hand.

`lynis` had a daily timer that cost 2 minutes 14 seconds of CPU and 507 MB of RAM. I moved it to weekly and ended up uninstalling it. It was not a service, it was a heavy job that told me nothing I did not already know.

And journald had no limit: it took 1.3 GB with logs from December 2025. I set it to 500 MB and it settled at 496 MB.

## The result

| Measurement | Before | After |
|---|---:|---:|
| Total boot | 27.7s | 22.9s |
| Userspace boot | 12.45s | 8.68s |
| System services | 34 | 29 |
| Snaps | 19 | 16 |
| Squashfs mounts | 35 | 30 |
| `/var/lib/snapd` | 6.6 GB | 5.6 GB |
| journald | 1.3 GB | 496 MB |

It is one measurement before and one after, not a lab. I cannot say boot is always 4.8 seconds faster. I can say the difference was measured that way and that the `NetworkManager-wait-online` change explains a good part of it.

I also cannot compare battery consumption before and after, because the workload was different each time. I left that for another day.

## The battery: why I wrote my own meter

I wanted to know which program was eating the battery. Android shows you that; Linux does not make it easy.

I tried what was available:

- `atop` and `sysstat` keep history, but no AMD GPU or battery correlation.
- `powertop` only takes snapshots.
- Mission Center, GNOME Usage, `btop` and `nvtop` only show live state.
- `amdgpu_top` has no history.
- `scaphandre` and RAPL on AMD only estimate package power.
- `netdata` and Prometheus are too much for this.
- `upower` keeps battery percentage and rate, but not processes.

So I wrote `energylog`, a Python script that uses only the standard library, reads `/proc` and `/sys` and does not need root. Every 30 seconds it stores:

- Battery: percentage, instant power, remaining energy and whether it is plugged in.
- System: total CPU, RAM, swap.
- GPU: 3D, compute and video engines, VRAM and GTT.
- Per app: CPU seconds, GPU seconds, video seconds and resident RAM.
- Suspensions: how long and how much battery was lost while asleep.

Processes are grouped by app. All Firefox processes count as `firefox`. Interpreters are named after their script, for example `python3:energylog.py`.

The service cost is ridiculous: about 11 MB of RAM, less than 0.1% CPU at a 30-second interval, and a database of a few MB per day. It deletes anything older than 30 days.

The honest part: Linux cannot measure the watts of each process. `energylog` estimates. It takes the 10th percentile of battery power as the base consumption, splits the excess across apps by CPU, GPU and video, and accumulates the rest in "(rest of processes)". It is useful for comparing apps with each other, not for exact watt-hour figures.

## What came out of the battery data

After a month of samples, the database had 34,174 records, of which 9,467 were on battery. That is 78.9 hours running unplugged, against 205.9 hours plugged in.

The numbers that surprised me most:

- Average power on battery: **4.97 W**.
- Minimum: **1.1 W**.
- Maximum: **39.1 W**.
- Typical afternoon/evening: **3.4 to 3.7 W**.
- Typical working hours: **6 to 13 W**.

With a 42 Wh battery, that means about 12 hours at 3.4 W, about 3 hours at 13 W and less than an hour at 39 W. The 5 W average is not range: it is the mix of an idle laptop and a working laptop.

Battery health was fine too: 40.91 Wh full charge against 45 Wh design, 90.9%, and 103 cycles. It is not a new battery, but it is not ready to be replaced either.

The service also recorded 10 suspensions, 42.2 hours in total. I found nothing strange there, but now I can know how much battery is lost while the laptop sleeps.

The limits of the invention: there is a delay of up to 5 minutes because it writes every 10 samples; the GPU is only attributed to your processes; very short processes are invisible; and `power_now` is an instant reading, not an average. The per-app attribution is an estimate of the excess over base consumption. It is for comparing, not for certifying.

## What I learned

**Boot is not battery.** You can remove 5 seconds of boot time and change nothing about consumption. They are two different problems and deserve two different measurements.

**Snap is not the enemy.** A confined snap makes sense for Telegram. A *classic* VS Code snap isolates nothing and adds layers. The question is not "snap yes or no", it is "what does this format give me in this app".

**Removing telemetry does not break the desktop.** I purged `apport`, `whoopsie` and `ubuntu-report` and GNOME kept working. What can happen is that a crash leaves a `core` file in the current directory. It is a conscious trade.

**Default limits are not limits.** journald could reach 4 GB and was taking 1.3 GB. `kdump` reserved 512 MB. `lynis` used 2 minutes of CPU per day. None of that is visible until you look.

**The shell matters.** In zsh, a script with `PKGS="a b c"; apt ... $PKGS` does not split words like bash. It happened to me. The fix is to use arrays (`PKGS=(a b c)` and `"${PKGS[@]}"`), which works in both.

## What is left

- Old snap revisions are still mounted. Snapd keeps them by default and they reappear with every update.
- `kdump` still reserves 512 MB. It is only needed if you analyse *kernel panics*; it could be removed.
- `/var/crash` keeps three old Chrome and Firefox reports, about 17 MB. No more will be generated.
- Measure cold boot with `hyperfine` and per-app watts with `energylog` at idle and under the same load. That would be an experiment.

I did not reinstall Ubuntu. I did not buy a new laptop. I just looked at what was inside and removed what was not needed. Sometimes that is the whole trick.

*Cover photo: [Dawit on Unsplash](https://unsplash.com/photos/laptop-displaying-code-on-a-desk-dTmj5aXbKp4), under the [Unsplash license](https://unsplash.com/license).*
