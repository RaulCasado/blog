---
title: 'My Father''s Website: From an Idea to a VPS'
description: 'Astro with SSR, SQLite, a custom CMS, Docker and Caddy. The decisions, the problems and what still does not work on my father''s bike routes website.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/ttbike-cover.jpg'
heroImageAlt: 'A bike leaning on a wooden boardwalk by the sea'
tags: ['web_development', 'devops']
lang: 'en'
---

My father has a bike routes website in Málaga. One day he asked me to take it seriously. He did not want a template that would look old in two months, and he did not want to depend on me to change the text of a route. He wanted to show his rides and his photos, and he wanted to publish a new route without calling me on a Sunday afternoon. The site is at [ttbikemalaga.com](https://ttbikemalaga.com). This is what is underneath, what went wrong and what is still not polished.

In 2025 I wrote a guide from [localhost to production](/en/blog/publish-page). That one ended on Netlify. This is the second part: a VPS, a database, a CMS and a form that actually sends email.

## The uncomfortable decision: no WordPress

The obvious choice was WordPress. I thought about it seriously. There is a theme, a gallery plugin, a contact form, and in one afternoon you have something that looks similar.

The problem was not building it. It was maintaining it. WordPress brings a huge ecosystem and a huge surface: plugins that update, themes that break, comments to moderate and an admin panel my father would have to learn. For a site with six routes and a handful of pages, it felt like a ship for a puddle.

So I did what I would probably not recommend to everyone: a custom CMS. Small, with the things he needs and nothing else. The site is Astro in server mode, with a SQLite database and an admin panel. No Postgres, no Redis, no headless CMS that needs three services just to boot. One SQLite file, one container and Caddy in front.

It is a decision with a catch. If the site grows tomorrow, if he wants a shop, bookings or a blog with dozens of authors, the custom CMS will fall short. I accept that. For this case, the content fits in one table and the owner only needs to edit routes, photos and texts. When the problem is small, the small tool wins.

## The stack

- **Astro 7 in server mode**, with the Node adapter. The home page and route pages read from the database on every request, and the admin panel needs a server. This was not a static blog.
- **SQLite** with `better-sqlite3`. The schema is applied when the connection opens, so a new file is ready without manual migrations. For six routes and a few dozen photos, it is more than enough.
- **Sharp** for images. Large photos are uploaded and the site generates WebP and AVIF versions at several widths, with `width`, `height` and `loading="lazy"`.
- **Docker Compose** with two services: the app and Caddy. Caddy terminates HTTPS, compresses and acts as a reverse proxy.
- **A Netcup VPS** with Debian, 4 vCores, 8 GB of RAM and a 160 GB SSD. It is more machine than the site needs, but it is also the place where I wanted to learn how to put this together.
- **Cloudflare as DNS only**, without the proxy. I will explain why later.
- **Zoho Mail** to receive mail for the domain and **Resend** to send the contact form. They are two different pieces and both are needed.
- **restic** for backups and a watchdog that checks the site.

I did not choose all of this on day one. Some pieces arrived after breaking something.

## The CMS: letting my father edit without fear

The panel has routes, pages, a gallery and a guestbook. Each route has a title, slug, province, municipality, type, difficulty, distance, elevation, photos, a map and a text with a subset of Markdown. The editor does not accept free HTML: paragraphs, lists, bold, italics and links with `https://` or internal paths. Everything else is escaped.

Three things look minor and gave me more work than the form itself:

**Slugs.** If my father changes the title of a route, the URL should not break. Old routes are stored in a table and respond with a 301 to the new one. It sounds simple until you realise the slug also changes when the province changes, and two SQLite triggers have to keep the table up to date without creating loops.

**Migrations.** The seed creates the starting routes, but it cannot overwrite what he has already edited. Every migration checks the original value and only acts if it is still intact. If someone changed the text from the panel, it is not touched. That is the difference between updating the site and deleting my father's work.

**Draft state.** A route can be published or in draft. The public site does not see it, the panel does. It sounds obvious, but it is the feature he uses the most. He publishes when he wants, not when I deploy.

When the site had 206 tests, the suite took a while, but it let me sleep. It is now past 250. Not all of them cover the panel, because the VS Code layers and the forms are tested by hand, but the part that saves and reads the Markdown is covered.

## The Sunday LaLiga took the site down

At first I put Cloudflare in front, with the proxy on. It is what everyone does: edge cache, bot protection, free HTTPS. The site worked.

One Sunday afternoon it stopped loading. From home wifi and from mobile data. My first thought was that Movistar was doing something. The VPS responded, the certificate was fine and from the server itself the site returned 200. So it was not the server.

It was LaLiga. During football matches, Spain blocks a lot of Cloudflare IPs by DNS, and since Cloudflare shares IPs across thousands of sites, our site went down with them. It was not a configuration mistake. It was an external decision that hit us sideways.

I fixed it by removing the proxy. The A and AAAA records point directly to the VPS, Cloudflare still manages DNS and Caddy serves the site with its Let's Encrypt certificate. I lost edge caching, Bot Fight Mode and the firewall that only allowed Cloudflare in. I gained a site that works on a Sunday during a match.

It is not the most elegant setup. It is the one that works in Spain. If I ever go back to the proxy, I know the problem can return.

## Email: the VPS cannot send SMTP

The contact form had to send email. It looked easy: a Zoho account, SMTP and done.

The VPS cannot. Netcup blocks outbound ports 25, 465 and 587. I tried Gmail, Zoho and a couple of other services. All blocked. Some providers offer alternative ports, but I did not want to build the site on a strange port that one day stops working.

The solution was to separate receiving from sending. Zoho receives mail for the domain through MX. Resend sends the form through its HTTPS API. The VPS only talks to `api.resend.com:443`, which is open. DNS has an SPF record that combines Zoho and Resend, DKIM for each one and a DMARC record in `p=none` while I watch the reports.

The form has a honeypot, a signed token, a per-IP limit and global caps. It does not store the message or log the IP. If Resend fails, the visitor sees an error and the message does not disappear into an invisible queue. If my father does not reply, it is because he does not want to, not because the email got lost.

The lesson: self-hosting email is a different sport. Receiving is easy. Sending with reputation, SPF, DKIM and DMARC is maintenance I did not want for a six-route site. An email API is the boring piece I prefer.

## The login that worked locally and failed in production

This one kept me busy for an afternoon. Locally, the admin login worked. In production, the POST was rejected with an error that did not say much.

Astro has an origin check (`checkOrigin`) to prevent CSRF. Behind Caddy, the host and protocol were not what Astro expected. The request arrived as `http://` or with an internal host, and Astro treated it as if it came from somewhere else. The fix was to declare the real domain in `allowedDomains`, with `protocol: 'https'`, and make sure Caddy passes the correct host.

The same day the IP problem appeared. With Cloudflare and Caddy in front, the login attempt limit and the guestbook antispam counted the proxy IP, not the visitor's. Caddy has to trust only Cloudflare ranges and pass `CF-Connecting-IP` as `X-Forwarded-For`. Astro reads the first IP from that header. If you trust any proxy, anyone can forge it.

These are things that do not show up on localhost. That is why you should test the login, the form and the attempt limit on the real domain before calling the site finished.

## The performance audit: 29 photos nobody could see

In November I audited the 18 public URLs and the calculator. Three passes per page, mobile and desktop, with Lighthouse and Playwright. The overall result was good: 35 of the 38 Lighthouse cells scored 98 or higher. But there were three holes.

The first was `/rutas/` on mobile: 75, a 7-second LCP and 40 requests. The cause was absurd. Route cards are collapsed, and inside each card there are photos. The browser downloaded them even though they were not visible. That was 29 photos, 1.14 MB, 78.5% of the page weight on desktop. The fix is not to put the `<img>` in the DOM until the card opens, with `<template>` or real lazy loading. It is still pending.

The second was `/eventos/`. The Google Calendar iframe added 21 requests and about 630 KB, 75% of the page weight. On mobile it pushed TBT to 685 ms. The fix is to load it only on click or when the section approaches the viewport. Also pending.

The third was `/el-tiempo/`. If Open-Meteo and AEMET do not respond, the page can take 6 seconds for the first visitor because of two 3-second timeouts. With a warm cache it responds in 4 or 5 ms. The fix is to lower the timeout and show a "no data" state before blocking the page.

I also found that the header was served at 1,000 px on mobile when 750 px was enough: 51.5 KB versus 26.2 KB, right on the LCP element of six URLs. That change is easy and still not done.

The site is not slow overall. It has three specific places where it loses its life. That is the difference between looking at the average score and looking at the pages people actually use.

## Backups and the watchdog

I back up the database and photos regularly with restic and verify the backups with `restic check`. I have restored a copy to a temporary directory and compared the tables and photos. It works.

It works for a small site, but it still falls short of the 3-2-1 rule.

The watchdog checks the site and sends a Telegram alert after several failures in a row. It also raised a false alarm on the day of the LaLiga block, because it checked the site from home through Cloudflare. Now that there is no proxy, that false positive should not repeat. I say "should" because alerts are never as reliable as one thinks.

## What is still not right

- The hidden photos on `/rutas/` and the `/eventos/` iframe are still not optimised.
- The 1,000 px header on mobile is still there.
- The photo block on the home page works, but with a single photo it looks small and stuck to the left.
- The devflow visual reviewer only looks at the first 900 px of the page. It made us think a home page block did not exist when it did. That is a tool problem, not a site problem, but it cost me a while.
- DMARC is still `p=none`. Moving it to `quarantine` is a task for when the reports are clean.
- There is no remote repository for the code. That is the biggest debt in the project.
- I have not reviewed the data processing agreements of Resend, Zoho and Cloudflare with enough calm.

## What I take away

My father's website is not a portfolio. It is a work tool. That difference has changed how I program. When something fails, a demo does not fail: the place where someone checks if there is a ride on Sunday fails.

I learned that a custom CMS can be the right decision when the problem is small and stable, and a trap when the problem grows. I learned that SQLite is enough for many more things than people admit. I learned that Cloudflare is not always the answer, especially if your country blocks its IPs on Sundays. And I learned that the owner of the site is the best QA: if he cannot publish a route without calling me, the CMS has failed, even if the tests are green.

There are still things left. I will write about them here.

## Take a look at the site

You can browse the routes, maps and ride photos at [ttbikemalaga.com](https://ttbikemalaga.com/). If you're on your phone, try finding a route you'd ride. If the map is hard to find or it's unclear what the ride is like, let me know.
