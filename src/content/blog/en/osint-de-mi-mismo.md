---
title: 'I Ran an OSINT Audit on Myself: What I Found and What I Did About It'
description: 'A privacy audit using my own data: 22 repositories, two email addresses, a gaming alias, three breaches and an expired domain. What came up, what I deleted and what cannot be deleted.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/osint-cover.jpg'
heroImageAlt: 'A fingerprint on a computer mouse, a symbol of digital identity'
tags: ['security']
lang: 'en'
---

A few weeks ago I searched for my own name on Google the way a stranger would. Not to see what comes up, but to know what is there. I have GitHub, LinkedIn, a blog, a downloadable CV and a few years of old accounts. I wanted to know if, beyond all that, there was anything I did not control.

This is what I found, what I did and what I learned. I am not going to publish my personal data, because this post is not about it. It is about what anyone can find when they have your email and a free afternoon.

## How I did it without doing anything weird

I did not use anything illegal. Everything was done with my own accounts, public sources and open-source tools. When a site asked for human verification, I did it myself or left it. I did not try to bypass a captcha, I did not access anyone else's data and I did not buy a breach.

The checklist was this:

- Search my full name, my ID number, my two email addresses and my phone number on search engines.
- Check the Spanish official gazette, the company registry and business directories.
- Review my public GitHub, including the commit history of all 22 repositories.
- Check my email addresses on Have I Been Pwned by hand, because the service has a captcha.
- Cross-check the results with the DeHashed exports I already had from an earlier review.
- Run my email addresses through Holehe and my aliases through Maigret.
- Run SpiderFoot against my own website and PhoneInfoga against my own phone number.
- Review Google OAuth grants and the passwords saved in the browser.

The most important part was the last one: reviewing what I had authorised myself and forgotten about.

## What I already knew: my professional footprint

If you search for my professional email, you reach my GitHub, my website, LinkedIn and a PDF CV. GitHub has my name, my city, my education, my employer and my stack. LinkedIn has all of that and a longer history.

This is not a leak. It is personal branding. I did it on purpose because I want people to find me when they are looking for a developer. But it also means that anyone with my email can correlate my full identity in two clicks. There is no anonymity possible, and that is a decision I made without thinking too much when I started.

What did surprise me was finding an old personal domain, one of those free ones for students, still indexed by Google. The domain no longer existed, but the page was still cached with my name and an "about me". It was not new data, but it was an open door for someone to register it and use it to impersonate me. I tried to recover it, could not, and let it go. The content was already public elsewhere and the impact was low. Still, I learned that domains also expire and Google does not forget that quickly.

## What I did not know: the old email

My professional email was clean on Have I Been Pwned. Zero breaches. That was a good moment.

My old gaming email was not. It appeared in three breaches. One was an address list with no password. Another was an old video game forum with name, date of birth and a weak password hash. The third was the one that made me get up from my chair: a credential stuffing list, meaning an email and password combination that had already been used to try to log into other accounts.

It was not a catastrophic breach. There was no ID number, no address, no bank details. But it was a password I had reused somewhere, and that is what turns an old breach into a current problem. I changed it, checked it against Pwned Passwords and made sure it was not used on any other account. I also enabled two-factor authentication wherever it was available.

The lesson is not "change your password". I already knew that. The lesson is that an account you no longer use is still yours, and it is still an entry point.

## The 22 GitHub repositories

This part scared me. I cloned my 22 public repositories, with the full history, and scanned them for AWS keys, tokens, private keys, connection strings and `.env` files.

Result: zero secrets. Zero `.env` files in the entire history. The only finding was a public SSH key in a 42 exercise, which is exactly what it sounds like: a public key, not a private one. It cannot be used to get into anything.

I slept better that night. Not because I am a security genius, but because Git history is a place where people leave things by accident and I had not.

## The phone number: boring, which is what you want

I searched my number in Spanish spam directories. It did not appear in the two accessible ones. The third site blocked automated browsing and I did not try to get around it. It was not indexed by search engines either.

That is boring. In a privacy audit, boring is good.

## The gaming alias: the separation I thought I had

For years I used an alias for games, forums and nerdy stuff. My idea was to keep it separate from my professional identity. I did not fully succeed.

An aggregator such as IDCrawl returned a lot of profiles with my alias. Most were noise, people with similar names or accounts that had nothing to do with me. But Maigret found two profiles with the exact alias, one with a name that identified me. None had catastrophic data, but the separation I thought existed was not that clean.

I did not delete everything. I reviewed what I still used, what I did not and what was worth keeping. The conclusion is that an alias is not anonymity. It is a label. If you use it for years, it sticks to you.

## LinkedIn: the door that was open

LinkedIn had email and phone discovery enabled. That means anyone with my email or number, even if they got it from a breach, could find my full profile. It was not a LinkedIn bug. It was an option that came enabled and that I had never looked at.

I changed it to "only visible to me" and "nobody", respectively. I also restricted the visibility of the profile email and disabled the option for connections to export it. These are three settings you can change in five minutes and they reduce the surface quite a bit.

There is one thing I decided not to change: the employer on GitHub. It is more detailed on LinkedIn, which is where it really matters for a hiring process. Hiding it only on GitHub would not reduce the real risk, it would only make me feel like I had done something.

## The house counts too

While reviewing my digital identity, I looked at the router. It had two ports forwarded to the home server for services that no longer needed to be exposed. Both had been there longer than I wanted to admit. I closed them and changed the router password.

Three "unknown" devices also showed up on the WiFi. The first reaction is to think someone got in. I identified the MAC addresses: a Tuya plug, the TV and a phone with a random MAC. There was no intruder. There was a modern house with devices that do not identify themselves well. Even so, I learned that privacy does not end with profiles: one open port in the living room is worth more than many old email accounts.

## The permissions I had forgotten

I reviewed my Google OAuth grants. There was an app from an event, a Google I/O counter, with permission to read my account. There was nothing wrong with it, but it was a project by an anonymous developer, hosted on a Firebase domain and unmaintained. I did not need it. I revoked it.

I also looked at the passwords saved in the browser. That is where your digital life shows up: old Microsoft accounts, a student domain, a job portal. Most were legitimate and low risk. The problem is not each one on its own, but the sum. Every old account is one more point of correlation.

## What I asked to be deleted

With the data in hand, I made three GDPR erasure requests:

- To a data broker that had a record of me with my name and company.
- To another one that had a partial name and masked data.
- To a job portal where I had uploaded my CV years ago.

I also reviewed my public CV. It did not have unnecessary sensitive data, so I left it as it was. Not everything is about deleting. Sometimes it is about deciding what is worth keeping.

The old Facebook account is another chapter. I found a profile I no longer used, managed to recover it and requested deletion. Facebook gives you 30 days to cancel the request, so I wrote it down in the calendar and did not log in again. If you log back in during that period, you can cancel the deletion without meaning to. It is an easy trap to fall into.

## What cannot be deleted

There are things that cannot be deleted. Your name in an official gazette if you appear on a list, your public GitHub history, a mention on a former client's website, a photo someone else uploaded. Privacy is not a delete button. It is surface management.

What you can do is reduce what depends on you:

- Use different passwords and a password manager.
- Enable two-factor authentication on email and important accounts.
- Review which accounts are still alive every six or twelve months.
- Check OAuth grants and passwords saved in the browser.
- Keep your professional email separate from your gaming one, but assume the separation is not perfect.
- Do not publish your phone, ID number or address if you do not need to.
- If a website asks for data for a service you are not going to use, do not give it.

And one more thing: do not run OSINT on other people without a legal basis and their consent. I did this on myself. If you do it on someone who has not asked you to, it is not an audit, it is something else.

## What I take away

The most useful conclusion is that the dangerous stuff is almost never spectacular. It was not a hacker in a dark room. It was a reused password, an old email, an expired domain and a LinkedIn option that came enabled by default.

I also learned that the professional footprint is not an accident. I built it. I like being found, but now I know exactly what people see when they search for me. That difference between "I think I know" and "I checked" is the whole audit.

And one thing that almost happened to me: the report itself can leak. I replaced the data with markers in the text, but URLs with the phone number and email addresses slipped into a table. If you publish an audit, check the URLs, headers, file names and screenshots, not just the paragraphs.

If you have never searched for yourself, do it. You do not need to hire anyone. With an afternoon, your own accounts and a bit of patience you learn quite a lot. And if you find something you do not like, there is almost always something you can do, even if it is not deleting everything.

*Cover photo: [Immo Wegmann on Unsplash](https://unsplash.com/photos/white-and-gray-magnifying-glass-raLWowGMCWw), under the [Unsplash license](https://unsplash.com/license).*
