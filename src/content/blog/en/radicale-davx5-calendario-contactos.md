---
title: 'Radicale and DAVx⁵: the calendar synced, but the reminder never arrived'
description: 'Separating server, sync and calendar app made it possible to find out why an appointment could reach the phone without delivering its reminder. What I tested with Radicale, DAVx⁵ and Fossify.'
pubDate: '2026-10-25'
heroImage: '../../../assets/blog/radicale-agenda-stock.webp'
heroImageAlt: 'Open planner with a monthly calendar and written reminders next to a yellow marker'
tags: ['linux', 'devops']
lang: 'en'
---

The event was on the phone and the reminder was there too. We waited for the scheduled time and the notification didn't show up.

Up to that point I had checked that my server received calendars and contacts, and that DAVx⁵ carried them to Android. I was missing one piece: the calendar app using that data to notify me.

On October 25 I had asked Claude for self-hosted alternatives for calendar, contacts and notes. I was looking for apps I could use from the phone and that would take advantage of the server where I already had my services. I left Nextcloud out of the comparison: photos were in Immich and I preferred to start with something small. Here I'll tell the calendar and contacts deployment, from tests with disposable data to the later Google import.

## Who stores the appointment and who has to remind you

**Radicale** is the server that keeps calendars and address books. Clients talk to it through two protocols: **CalDAV** for calendars and **CardDAV** for contacts. They're agreements about how to query and modify resources.

Events are stored as `.ics` files and contacts as vCards, usually `.vcf`. An appointment can carry a start, an end and a reminder, but getting it to the phone and making the reminder sound needs more pieces.

**DAVx⁵** connects those protocols with Android's data providers, the system stores that apps read from. The app I use to see the month doesn't talk directly to my server: it reads the calendar DAVx⁵ has already synced.

In my setup there were four responsibilities:

1. Radicale keeps the data on the server.
2. DAVx⁵ exchanges it with Android.
3. The calendar and contacts providers keep it on the device.
4. Apps display and edit it; the calendar app also schedules its reminders.

The [DAVx⁵ introduction](https://www.davx5.com/manual/introduction.html) explains that separation, and it helped me with the diagnosis: if the event was already on Android, it was time to follow its path to the app that had to notify.

After choosing Radicale I still asked whether it was for calendar, for contacts or for both. It was for both. All those names in the comparison hadn't made the architecture clear to me.

## Why I started with Radicale

We looked at Radicale, Baïkal, Davis, Xandikos and EteSync. The initial selection came from the documentation; the service we deployed and measured was Radicale.

It suited me as a small service that stores files and follows the Docker structure of the rest of the server. Its [web interface](https://radicale.org/) is for managing collections, for example creating an address book or a calendar. To look at the month or edit contacts I'd still use clients.

Baïkal was the easiest to place: it comes with web administration and its [installation](https://sabre.io/baikal/install/) uses PHP, a web server and a database, which can be SQLite. If I already had that stack or needed that administration, it would be worth considering. Here I preferred to start with the file service that solved the immediate need.

Davis and Xandikos stayed as researched alternatives, without my own tests with my clients. EteSync raised another decision: end-to-end encryption, so that not even the server could read the content. We never got to test whether it fit.

The option I chose doesn't have that end-to-end encryption. HTTPS protects the transport and the private network limits access, but the data goes through Radicale. If some day I need the server not to know it, I'll have to rethink the architecture.

We didn't measure the consumption of all the alternatives either. What led me to Radicale was the fit; the comparison wasn't a performance race between servers.

## Deployment and first checks

I asked Claude to set it up following the structure of the containers I already had and to check whether the firewall could get in the way.

**Radicale 3.9.0** ended up deployed, with the image built from the project. Data and configuration live in persistent storage, outside the container: if I recreate the program, the calendar should still be there.

Access stayed on the Tailscale private network, a *tailnet* between my devices. Tailscale Serve put the HTTPS entry point and the certificate in front of the local service, and Radicale kept handling its own authentication and permissions. I didn't need to publish the calendar on the internet to use it from the phone.

At rest it used around **30 MiB of RAM**. We checked that without credentials or with a wrong password it returned `401`, and that with valid credentials it returned a `207` when querying resources with `PROPFIND`. In DAV, that request asks for properties and can bring a status per resource.

From the laptop the certificate and private access worked; the direct route we tried from the LAN refused the connection. Those are spot checks: we couldn't read the whole firewall configuration because it asked for a password.

With that I had an accessible server and authentication working. Validating the client and the reminders was still missing.

## Configuring Android means choosing the right account

I installed DAVx⁵, we configured the account and created a calendar and an address book. Then you have to select the collections and enable sync. If the client leaves a collection unchecked, even if it exists on the server, it doesn't get downloaded.

Where I save what I create matters too. A contact I add to a local or Google account doesn't become a DAVx⁵ contact because of that. To test uploads we deliberately chose the destination account.

The phone runs HyperOS, so we reviewed calendar, contacts and notification permissions, and also battery and autostart. I left DAVx⁵ without battery restrictions and checked autostart.

Permissions and background work are different things: being able to read the calendar doesn't mean the system will let sync run on time. During the tests we used "Sync now", which is fine for building the path, but we still had to see it work without touching anything.

## The round-trip and deletion tests

Before importing my data we worked with disposable items:

| Test | Observed result |
| --- | --- |
| Event and contact created on the server | Arrived in the corresponding accounts on the phone |
| Event and contact created in the DAVx⁵ account on the phone | Appeared as `.ics` and `.vcf` in Radicale |
| Time check | The `Europe/Madrid` zone and the times were preserved correctly |
| Deleting test items on the server | Propagated to the phone on sync |

That's **bidirectional sync**: changes travel from either side. An event that was in both places but one hour off would still be wrong, so we checked the time too.

In our test we removed files from the test store. If you repeat the check, use a separate collection and delete only its event or contact from a client. You don't need to touch the internal storage of a real calendar to see whether deletion propagates.

Deletion also showed the limit of sync as a safety net: a mistake travels just as well. A backup has to let you recover an earlier version even if the other devices have already received the change.

## Isolating the reminder failure

The first test with a reminder was with Google Calendar. The event had arrived and the reminder was registered, but the notification didn't go out. The exact cause went undiagnosed.

I decided to try **Fossify Calendar**, installed from F-Droid, a repository of Android apps. We started with an event created on the phone itself, without a server. That took Radicale and DAVx⁵ out of the test: I wanted to know whether that app could notify in that state of the phone.

The local event did notify. What was left was seeing whether Fossify picked up the remote calendar.

At first it only showed its local calendar. Permissions were already there, but **Settings → CalDAV → Sync CalDAV** had to be enabled and the system calendar fed by DAVx⁵ selected.

During the diagnosis I had read that setting as a second direct connection to Radicale. The test corrected me: Fossify was reusing Android's data. There was no need for another sync path; the app only had to read the right account.

We repeated the full path: create an event in Radicale, download it with DAVx⁵, open it in Fossify and see whether it scheduled its reminder. **The notification appeared around 21:59, Madrid time.**

## The later import and the events that seemed to be missing

After that battery we imported a Google export into the Radicale collections. From the phone we checked the address book and recent events.

When comparing calendars, Android showed fewer events than the server. It looked like data loss, but the gap matched **DAVx⁵'s configured history window of 90 days**. The earlier events were still in Radicale; they were simply outside the range the phone had downloaded.

The count only means something if you compare the same set. Before reimporting and creating duplicates, check whether the client is filtering by date or whether files are really missing at the destination.

That import doesn't mean the migration is finished. Here I haven't confirmed leaving Google or that all the complex cases came out right: recurring events, birthdays, groups, photos and auxiliary calendars need their own tests. It doesn't replace the reminder test with the phone untouched either.

## The two waiting times that still matter

In the test that did notify, **we opened Fossify** so it would load the event and schedule the alarm. The configuration we saw had a periodic refresh of two hours.

So there are two steps that can add wait: DAVx⁵ downloads the event and the calendar app processes it to schedule the reminder. The first one working doesn't set how long the second will take.

An appointment for next week gives you room; another one created from the laptop ten minutes earlier could reach the app that has to notify too late. Working when opened by hand doesn't solve that case.

This is the test that's missing, and anyone can adapt it, always on a test calendar:

1. Create an event without personal data from another device, with a defined time and reminder; for example, 30 minutes from now, with a reminder five minutes before.
2. Note the creation time and decide in advance what delay would be acceptable.
3. Leave the phone as you'd normally use it, without opening DAVx⁵ or Fossify or forcing sync.
4. Watch whether the reminder appears and at what time. Then check whether the event reached the Android provider, to tell download from scheduling.
5. Repeat after a reboot and when changing networks.

It's a proposed protocol, not a battery already passed. And one notification doesn't establish a maximum latency: the case I care about is a recent remote event while the phone is doing its own thing.

## What convinces me about the setup and what's still pending

Radicale solved the storage and DAVx⁵ carried contacts and events between the server and Android. The later import added real data, and finding the 90-day limit kept me from confusing a client filter with a loss on the server.

Fossify did deliver one reminder, but I've only tested that path by opening the app. That's why I still can't treat the calendar as a reliable substitute for urgent reminders created from another device.

**The backup is still pending.** The idea is to store data and configuration outside the service disk and test a restore. Until there's a backup you can recover, having several synced devices keeps the same risk of a propagated deletion.

For someone with their own server, Android and a personal calendar, this separation lets you choose server and apps separately and find where the path fails. It also means maintaining permissions, background sync and backups. If you're looking for invitations, an integrated web calendar or reminder guarantees you don't have to test and maintain, what I've tried here falls short.

Before trusting it with those reminders I have two concrete tasks left: repeat the remote test without touching the phone and restore a backup in a separate environment. Those two will decide whether the setup fits my day to day.

*Cover photo: [Estée Janssens on Unsplash](https://unsplash.com/photos/white-planner-with-pen-on-top-mO3s5xdo68Y), under the [Unsplash license](https://unsplash.com/license). Stock photo about calendars and reminders.*
