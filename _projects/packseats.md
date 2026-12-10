---
layout: page
title: PackSeats
caption: Seat-availability watcher + schedule planner for NC State classes, self-hosted and running
description: >
  A personal tool that pings my phone the second a seat opens in a full NC State class, so I
  don't have to refresh the course catalog all week during registration.
date: 2026-07-23
image:
  path: /assets/img/projects/packseats-planner.png
  alt: PackSeats
links:
  - title: GitHub
    url: https://github.com/laizie/packseats
---

{% include project-meta.html id="packseats" %}

<figure class="lz-figure">
  <img src="/assets/img/projects/packseats-planner.png" alt="PackSeats planner: a weekly schedule grid with a conflict-aware course search showing which sections fit, live seat counts, and watched sections" width="600" loading="lazy" style="width:600px">
  <figcaption>The planner: my week on a grid, with a search that shows which sections fit and their live seat counts.</figcaption>
</figure>

The idea came out of pure frustration. As a junior I was stuck trying to get into a 100-level health and fitness class that was completely full, camped on the course catalog hitting refresh and getting nowhere. So I threw together a rough prototype to watch the section for me. Within a couple of hours it caught an open seat. I was in.

That got me curious. Once I started paying attention, I realized just how *often* students drop classes. Seats open up constantly during registration, and you just have to be looking at the exact second one does. Some classes have a waitlist, so you can add yourself and wait your turn. Plenty of others don't, the health and fitness ones included. Those are where this helps, because the only way in is to catch the moment a seat frees up before someone else refreshes into it.

So I built the prototype out into PackSeats. It polls NC State's **public** class search on a polite interval and notices the instant a watched section flips from *full* to *open*. Then it pushes a notification to my phone with a link to go grab the seat. No login and no SSO. Public catalog only. It runs 24/7 on a free always-on VM, so it keeps watching with my laptop closed.

## Features

- **Watcher:** checks each watched section every ~3 minutes (+ jitter) and notifies *only* on the transition from full to open, so a seat that sits open doesn't spam every poll
- **Schedule planner:** a single-page Flask UI that draws my week on a Mon–Fri grid. For any course it shows which sections *fit* and which *conflict* with my existing classes (conflicts are named), each with live seat status
- **Replacing mode:** hunt for a swap for one specific class I want out of
- **Shared bot:** an opt-in, invite-only Telegram bot lets friends manage their own watches with nothing to install. A seat alert goes out to everyone watching that section

## How it works

The big decision was whether the four entry points (CLI, planner, bot, watcher) should each talk to the catalog on their own or share one core. I made them share. They use one fetch/parse core and coordinate only through a lock-guarded JSON file on disk. No database, no server-to-server calls.

- **One fetch/parse core:** the CLI, planner, bot, and watcher all reuse the same seat and meeting-time parsing, reverse-engineered from the catalog's JSON-wrapped HTML response
- **Edge-triggered alerts:** notify on the *transition* into open, not on every poll, by diffing against the last-seen state on disk
- **Polite by design:** conservative interval, random jitter, an identifying User-Agent, and one request per course per pass even when several of its sections are watched
- **Safe concurrent writes:** the UI and the bot both write the same watch list, so every write goes through an atomic temp-file rename guarded by a file lock
- **Passwordless web login:** friends sign in through a short-lived signed link, with no accounts and no passwords. Every route checks who's calling and only shows them their own watches. Revoking someone takes effect on their next request
- **Keeps running:** a failed fetch gets logged and the loop moves on. One bad request never crashes the watcher

## Tech

- **Python 3:** the watcher, planner, bot, and CLI
- **requests + BeautifulSoup:** fetching and parsing the catalog's JSON-wrapped HTML
- **Flask:** the single-page schedule planner
- **JSON files:** all state, from watches to last-seen seat counts. No database
- **systemd + Oracle Cloud Always Free:** 24/7 hosting at $0
- **Caddy:** reverse proxy for automatic HTTPS on the optional friends-facing planner

## Status

Shipped and running. I updated it for Spring 2027 registration, and the watcher has been polling around the clock while both the planner and the shared bot stay in use. It only reads NC State's public catalog and stores no credentials. Unofficial, and not affiliated with the university.
