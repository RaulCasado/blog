---
title: 'How I turned my Kobo into a client for my self-hosted library'
description: 'What began as removing recommendations from the home screen became two reading paths: KEPUB in Nickel for books and CBZ over OPDS in KOReader for manga and comics. Backups, commands, decisions and real verification.'
pubDate: '2026-09-13'
heroImage: '../../../assets/blog/kobo-library-cover.jpg'
heroImageAlt: 'An e-ink reader displaying a black-and-white comic page'
tags: ['linux', 'devops']
lang: 'en'
featured: false
---

## It started with two cards I did not want to see

Okay, my Kobo worked fine. It synced books from my server, opened them quickly and the battery lasted what you'd expect from an e-ink reader. The problem was much less dramatic and a bit embarrassing to admit: every time I went back to Home, it showed me shop recommendations, Kobo Plus and related books I had never asked for.

It also had two tabs I never used, Notebooks and Discover. All I wanted was a clean screen, a shortcut to my library and a comfortable way to read manga and comics without filling the device. Not much to ask, right?

The list of options grew while I talked to Copilot. NickelMenu, KOReader, reading profiles, orientation, EPUB, KEPUB, CBR, CBZ, OPDS and KoboPatch. At some point I stopped fixing two annoying cards and started designing how I wanted the Kobo to fit into my home server. These things happen.

One condition was non-negotiable: **every change had to be reversible**. I did not want to replace the original reader, lose the sync that already worked or apply a binary patch blindly because some website recognised the model.

Well, that's how it ended up: two readers on the same device. Nickel, Kobo's original software, still handles novels and non-fiction. KOReader takes care of fixed-layout image content. And the server is still the only library.

## The conversation was a lead, not proof

Copilot gave me a useful first pass. It identified the device as a Kobo Libra Colour N428 running firmware `4.45.23792`, made the initial backups, installed a custom sleep image and adjusted the night reading settings. I went with STIX Two Text, size 29 and frontlight 15. It also explained the broad differences between NickelMenu, KOReader and KoboPatch.

But my doubts were the valuable part of that conversation. Installation was the least of it. What worried me was breaking server sync, losing the official store, filling 32 GB with comics and having to maintain a modified firmware every time Kobo shipped an update.

I exported the whole chat to Markdown and that file became the spec for the job. Before touching the device again, I checked every important claim against the actual state of the Kobo, the server configuration and the official projects.

And it was worth it. An assistant can suggest a sensible combination of tools and still get a version, a path or the scope of an experimental option wrong. "This is reversible" doesn't mean much without a tested backup and a concrete way back.

These were the sources that survived the review:

- [NickelMenu](https://pgaskin.net/NickelMenu/), which adds actions and menus without directly patching system files.
- [NickelHome](https://github.com/nicoverbruggen/NickelHome), which hides selected widgets on the Home screen.
- [KOReader](https://github.com/koreader/koreader), which publishes a Kobo package and documents installation on these devices.
- [Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated), which already handled my library, ingestion and Kobo Sync.

KoboPatch stayed out of the first phase. I couldn't find a patch set that declared exact support for that firmware. A web tool can recognise your reader and still have no patches ready for its binaries. I preferred to build it from parts I could remove one by one.

## A backup does not count until it is verified

Linux sees the Kobo as a FAT volume. Copying it with `rsync` was the easy part. What I wanted to know was whether the copy matched the device and whether its database would open.

The equivalent procedure, with generic paths, was:

```bash
rsync -a --info=progress2 '<KOBO_MOUNT>/' '<BACKUP_DIR>/'

find '<BACKUP_DIR>' -type f -print0 \
  | sort -z \
  | xargs -0 sha256sum > '<BACKUP_MANIFEST>'

sha256sum --check '<BACKUP_MANIFEST>'
sqlite3 '<BACKUP_DIR>/.kobo/KoboReader.sqlite' 'PRAGMA quick_check;'
```

The new backup had 270 files and took up about 138 MB. Every SHA-256 matched and SQLite returned `ok`.

One detail is easy to miss. Opening a SQLite database can leave temporary `-wal` and `-shm` files behind. They weren't in the source, so I waited until I had closed the connection and removed them from the copy. The inventory went back to the same 270 files.

It sounds obsessive, and it kind of is, but all of this matters the day you need to restore. A directory called `backup` doesn't prove its files are complete. A verified manifest and a `quick_check` give you a much better starting point.

## Three tools with three separate jobs

The whole thing stopped looking like a "Kobo mod" once I separated the responsibilities.

**NickelMenu** is the launcher. It adds entries to the original menu: open the web library, toggle Wi-Fi, rotate the screen, sleep, reboot, go to My Books or launch KOReader. It doesn't replace Nickel and it doesn't convert formats.

**NickelHome** changes the Home layout. Its job is to hide the promotional cards that NickelMenu does not control.

**KOReader** is another reader. I open it for manga, comics or PDF and close it when I want to go back to Kobo. It has an OPDS browser, cropping, zoom and folder profiles.

The bottom bar ended up like this:

```text
Home · Books · Activity · Utilities
```

Inside Utilities I left shortcuts to the server library, KOReader, books, collections, statistics, Wi-Fi, orientation, sleep and reboot. Two more actions bring back the cards and the tabs without uninstalling anything.

The relevant part of the NickelHome config is small:

```text
nhm_enabled:1
hide_home_row1col2_enabled:1
hide_home_row2col2_enabled:1
hide_home_row3_enabled:1
```

Those positions depend on the interface version, so I didn't copy them and forget about it. I rebooted, reconnected the Kobo and read the NickelHome log. The mod confirmed it had loaded on `4.45.23792` and hidden the three expected areas. Then I looked at the screen with the device in my hand.

## Preparing the package before preparing for trouble

I downloaded specific versions and kept the source files next to a manifest:

- NickelMenu 0.6.0.
- NickelHome 0.6.
- KOReader 2026.07.1.

The Kobo build of KOReader 2026.07.1 is in the [official releases](https://github.com/koreader/koreader/releases/tag/v2026.07.1). The [Kobo installation guide](https://github.com/koreader/koreader/wiki/Installation-on-Kobo-devices) also warns that Nickel may try to index hidden directories from firmware 4.17 onwards.

To avoid that I added this to the `[FeatureSettings]` section of the Kobo config:

```ini
ExcludeSyncFolders=(\.(?!kobo|adobe).+|([^.][^/]*/)+\..+)
```

NickelMenu and NickelHome each came with a `KoboRoot.tgz`. I inspected both, merged their contents and built one update package. KOReader went into `.adds/koreader`. There was no KoboPatch binary inside.

Deployment used the reader's normal update mechanism:

```bash
cp '<MERGED_KOBOROOT>' '<KOBO_MOUNT>/.kobo/KoboRoot.tgz'
rsync -a '<PAYLOAD>/.adds/' '<KOBO_MOUNT>/.adds/'
sync
udisksctl unmount -b '<KOBO_DEVICE>'
udisksctl power-off -b '<KOBO_DEVICE>'
```

When I reconnected it, `KoboRoot.tgz` was gone. That was expected: the updater had eaten it. I counted the KOReader files, checked the configs and read the NickelHome log. I didn't relax until I saw that log. Only then did I call the installation done.

## EPUB, KEPUB, CBR and CBZ without the alphabet soup

This part confused me more than the installation, partly because the names look like the same family and they are not.

An **EPUB** contains reflowable text. If I increase the font size, the paragraphs reflow. It is the normal file I download and upload to the server.

A **KEPUB** is still that book, prepared for Kobo's engine. It works better with chapters, statistics, time remaining and other reader features. CWA keeps the EPUB and generates a KEPUB copy. Kobo Sync offers that copy to the native reader.

A **CBR** is usually a RAR full of images. A **CBZ** is usually a ZIP full of images. Each image is a page. Changing the font size makes no sense because the lettering is part of the drawing.

And **CWA** is not a format. It stands for Calibre-Web-Automated, the service running on the server.

My normal flow stayed intact:

```text
Windows -> portable storage -> laptop -> CWA receives EPUB
                                         -> keeps EPUB
                                         -> creates KEPUB
                                         -> Kobo Sync
                                         -> Nickel
```

For manga and comics I added another one:

```text
RAR or CBR -> validate -> CBZ -> CWA -> OPDS -> KOReader
```

I didn't convert manga to KEPUB. CBZ keeps the pages, is easy to inspect and lets KOReader crop and adjust the reading direction.

## The CBR files that were not CBR files

The first real test arrived as two RAR files. One had a comic collection and the other had three manga volumes. Between them they held 124 inner files.

`7z` could read almost everything, but it complained about an unsupported method in 17 items of the big archive. Instead of installing another decompressor system-wide for a one-off job, I unpacked an `unrar` package inside the workspace and ran its binary from there.

First I tested the outer archives without extracting them:

```bash
'<LOCAL_UNRAR>' t '<COLLECTION_ARCHIVE>.rar'
'<LOCAL_UNRAR>' t '<MANGA_ARCHIVE>.rar'
```

Both passed. Then I validated every inner file and the funny bit showed up: 95 were real RAR files, but 29 were ZIP files with a `.cbr` extension. Renaming extensions blindly would have left a collection that looked tidy in the file manager and lied about its contents.

The file signature decided which extractor to use. I also removed an advertising `.url` shortcut that came inside the package. The original RARs stayed untouched.

I wrote a script to normalise every book. It did this:

1. Detect RAR or ZIP from the contents.
2. Extract images only.
3. Apply natural page sorting.
4. Open every image with Pillow to verify it.
5. Rename pages to `0001.jpg`, `0002.jpg` and so on.
6. Create a CBZ using `ZIP_STORED`.
7. Add `ComicInfo.xml` with series, number, author, publisher, language and reading direction.

I used `ZIP_STORED` because JPEG and PNG are already compressed. Compressing them again inside the ZIP saves little and costs time. I did not resize or re-encode the images either. I wanted to keep the material I received and leave any visual adjustment to the reader, where it belongs.

The result was 124 CBZ files, 4,618 pages and about 3 GB. There were 4,568 JPEG files, 50 PNG files and 196 landscape pages. Those last ones matter because they include double-page spreads.

I looked at samples from both series, generated a SHA-256 manifest and checked all 124 files before sending them to the server.

## CWA needed one new rule, not another server

The library already ran on CWA, so setting up Kavita or another service just for comics would have duplicated accounts, backups and maintenance. CWA already supports CBZ and CBR. The problem was its automatic conversion, which had EPUB as the target.

Before changing it I made consistent backups of `cwa.db`, `app.db` and `metadata.db` with SQLite's backup API. Copying a `.db` while another process is writing can leave an inconsistent picture; `Connection.backup()` avoids that risk.

The only preference I changed was the list of formats that should not be converted:

```text
auto_convert = 1
auto_convert_target_format = epub
auto_convert_ignored_formats = cbz,cbr
```

Normal books still come in as EPUB and generate KEPUB. Comics come in as CBZ or CBR.

I uploaded everything to a staging directory first. The transfer and verification pattern was:

```bash
rsync -a --info=progress2 '<READY_DIR>/' '<SERVER>:<STAGING_DIR>/'
scp '<SHA256_MANIFEST>' '<SERVER>:<STAGING_DIR>/SHA256SUMS'
ssh '<SERVER>' "cd '<STAGING_DIR>' && sha256sum --check SHA256SUMS"
```

The server confirmed 124 files and 3 GB. Even so, I did not send them all to ingestion. I copied one comic and one manga volume, watched the logs and queried `metadata.db`. CWA wrote that the format was excluded from conversion and added both as `CBZ`.

Only then did the other 122 go in. During the process I counted two things every 15 seconds: CBZ rows inside Calibre and pending files in the ingest folder. The counter ended at `CBZ=124` and `PENDING=0`, with the container healthy.

## The metadata proved why the pilot mattered

The content went in fine, but CWA didn't understand `ComicInfo.xml` the way I expected. The first comic showed up with an unknown author and the first manga volume took "Volume 01" as if it were the author. Funny until you have to fix it.

I made another copy of `metadata.db` and wrote a script with two modes. With no arguments it only built the plan and required 124 unique matches. With `--apply` it called `calibredb set_metadata` for every book.

I did not write into Calibre's relationship tables by hand. I used its official interface:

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

Calibre ended up with 121 books in the comic series and 3 in the manga series. The `Comics` and `Manga` tags work as virtual folders in CWA and OPDS. On disk, Calibre still organises by author and title, which is its normal model.

## Verifying the wrapper was not enough

CWA rewrote the ZIPs when it applied its services and metadata, so the SHA-256 of each complete CBZ changed. A different hash could be a legitimate `ComicInfo.xml` change or a broken page.

I opened all 124 CBZ files on the server, ran the ZIP CRC test and calculated the SHA-256 of every image inside. Then I compared each page with its normalised source.

```text
ARCHIVES_OK=124
PAGES_IDENTICAL=4618
QUICK_CHECK=ok
```

All 4,618 pages were identical byte for byte. The ZIP wrapper and the metadata had changed, not the images.

I took a final snapshot of the three databases and ran `PRAGMA quick_check` again. CWA was still healthy.

## Two profiles and an OPDS catalogue

I copied only two pilot files to the Kobo, one manga volume and one comic. Together they took up about 170 MB. Copying all 3 GB over USB made no sense after building an on-demand flow.

KOReader got two automatic profiles:

| Setting | Comics | Manga |
| --- | --- | --- |
| Direction | Left to right | Right to left |
| Reflow | Off | Off |
| Crop | Automatic | Automatic |
| Fit | Full content | Full content |
| View | One page | One page |
| Footer | Hidden | Hidden |

The profiles plugin applies a configuration when a document path contains a given string. Books under `/Comics/` get the first profile and books under `/Manga/` get the second.

I didn't add automatic rotation for double-page spreads. There were 196 landscape images, but a rule that rotates every wide page can get a spread right and get in the way of a cover or an unusual composition. I left an orientation shortcut so I can decide while reading.

The CWA OPDS catalogue was preloaded in KOReader without a password. You enter the password on the device the first time. The download dialog lets you pick the local folder and download a CBZ.

"On demand" needs one clarification here: I download the complete volume I select. Pages are not streamed one at a time and the whole collection does not come down either. For me, that middle ground is the right one.

## The warning I did not fix because it did not need fixing

During ingestion, CWA tried to store checksums for KOReader progress sync and logged `no such table: book_format_checksums`.

KOReader progress sync between devices was disabled. CWA's code creates that table when you enable the feature, but the ingest processor tried to calculate the checksum anyway. It didn't affect the archive, OPDS, Kobo Sync or the import.

I could have created the table by hand to quiet the log. That would have been a bad fix: it would add a schema that the application expects to manage when the feature is enabled. I documented the warning and left it alone. If I ever need progress sync between two KOReader installations, I will enable it in CWA and let it run its migration.

## Where the setup ended up

The Kobo is still a Kobo. Novels show up in the native library, use KEPUB and keep the integration I always had. Home no longer looks like a shop window. The Utilities tab gathers what used to be spread across menus.

When I want manga, I open KOReader. I pick a volume from OPDS, save it under `/Manga/` and the profile flips the reading direction. For a Western comic I use `/Comics/` and page progression goes back to left to right.

There is a complete copy of the device, three restore points for the server databases, the original packages, the hashes, the staging data and the normalisation scripts. The original RARs are untouched.

Installing three tools was the flashy part. What really helped was giving each one a limited job and checking every boundary: firmware, archive, database, network and device. If an update breaks NickelHome, I can remove it without losing KOReader. If KOReader stops interesting me, Nickel and Kobo Sync are still there. If CWA misreads another package, the pilot will show it before a hundred files go in.

To me, reversible means every failure has a known way out, even if I can't prevent something from failing.

*Cover image adapted from a [CC0 photograph by freestocks.org](https://commons.wikimedia.org/wiki/File:Reading_on_an_e-book_reader_(Unsplash).jpg).*
