---
layout: page
title: Studeo
caption: Local-first desktop app for college classes, released for Mac and Windows
description: >
  A local-first desktop app for keeping track of college classes, with a full screen Focus Mode
  for when it's time to do the work.
date: 2026-05-01
image:
  path: /assets/img/projects/studeo-study.png
  alt: Studeo Focus Mode
links:
  - title: Download
    url: https://github.com/laizie/Studeo/releases/latest
  - title: GitHub
    url: https://github.com/laizie/Studeo
---

{% include project-meta.html id="studeo" %}

<div class="lz-stack" style="margin-bottom:2rem">
  <figure class="lz-figure lz-figure--bare" style="margin:0">
    <img src="/assets/img/projects/studeo-study.png" alt="Studeo Focus Mode with a timer and music controls" width="600" loading="lazy" style="width:600px">
  </figure>
  <figure class="lz-figure lz-figure--bare" style="margin:0">
    <img src="/assets/img/projects/studeo-dashboard.png" alt="Studeo dashboard" width="600" loading="lazy" style="width:600px">
  </figure>
</div>

The idea came from an assignment tracker I built in Notion. I never had full control over how it was formatted, and adding assignments took forever. So I started this app as a way to learn web apps, since that would let me run it on both Mac and Windows. I use both. It started as just an assignment tracker and grew into a whole "studio" of things that help me in college.

That became Studeo, which covers what college throws at you: assignments, your course schedule, notes, and a cozy place to study when it's finally time to sit down and do the work. I maintain it and plan to keep updating it without adding clutter.

## Features

- **Semester setup in minutes:** a first-run wizard walks through your term and courses. Then paste in your syllabus (text or PDF) and Studeo pulls out the assignments and due dates for you to confirm. Canvas import works too, through an `.ics` feed
- **Quick Add:** hit `⌘N` and type `phys quiz 2 fri`. It becomes a Physics quiz due Friday. `⌘K` jumps anywhere
- **Dashboard and Calendar:** the dashboard answers what's due soon and what to work on right now. A semester timeline shows where the busy weeks pile up
- **Focus Mode:** full screen, with a Pomodoro timer or a clock that counts up. You build a focus list from your real assignments. Ambient sound is synthesized live, so it works offline. A candle burns down while you focus
- **Notes per class:** a block editor with a notebook for each course and version history
- **Grades:** record scores and set your own weights, then ask "what do I need on the final?"
- **Reminders:** class reminders and a daily digest. On macOS it can also mirror assignments into Apple Reminders, so your phone alerts you with the laptop shut
- **Local data:** no account and no server. Everything lives in one SQLite file, backed up automatically every day

## How it's built

- **Electron (Forge + Vite):** the desktop shell. GitHub Actions builds the macOS and Windows installers
- **React 19 + TypeScript (strict):** the UI, styled with Tailwind CSS and shadcn/ui
- **SQLite (`node:sqlite`):** only the main process touches it. Versioned migrations upgrade the database safely with each release
- **Typed IPC:** the renderer is treated as untrusted UI and never touches Node. Every database and OS call goes through a narrow, typed `window.api`
- **TanStack Query + Zustand:** data fetching over IPC and UI state
- **Vitest:** about 400 tests, with 99% coverage on the data and logic code. Deadline math, syllabus parsing, grade math, and study planning all live in a pure TypeScript folder, which is what makes them easy to test

## Status

Released and on v1.6. The latest build is on the [releases page](https://github.com/laizie/Studeo/releases/latest), and the source is [on GitHub](https://github.com/laizie/Studeo).
