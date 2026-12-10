---
layout: page
title: Alyce Leonard PMU
caption: Website and custom CMS for a permanent makeup studio
description: >
  A 13-page website I rebuilt from scratch for a permanent makeup studio in Lexington, NC. A
  custom CMS on Cloudflare lets the owner run it herself.
date: 2025-04-01
links:
  - title: Live site
    url: https://alycepmu.com
---

{% include project-meta.html id="alycepmu" %}

From April 2025 to October 2026 I managed the website and ads for Alyce Leonard Permanent Makeup, a studio in Lexington, NC. The old site was painful. So I rebuilt it from the ground up, with one goal that mattered more than the rest: the owner had to be able to post to her blog and update her gallery without calling me every time.

## What I built

- **13 pages from scratch:** services, training, FAQs, aftercare, the gallery, the blog and more, written without a framework and deployed on Cloudflare Pages
- **A custom CMS:** Cloudflare Pages Functions for the API and D1 (SQLite) for posts and gallery items, so a non-technical owner runs her own site. Images go to R2
- **Two checks on every admin request:** the admin area sits behind Cloudflare Access, and the Worker re-verifies the Access JWT anyway. The second check is the one that matters. Access is scoped to a hostname, and the project is also reachable at its `pages.dev` address, which the policy doesn't cover
- **Sanitize on write:** I shipped an allowlist HTML sanitizer before the rich-text editor existed, so stored XSS never reaches the database
- **Search basics:** a generated sitemap and structured data for search engines

## Tech

- **Plain HTML and JavaScript:** the public site, with no framework
- **Cloudflare Pages + Pages Functions (Workers):** hosting and the admin API
- **Cloudflare D1:** SQLite database for posts and gallery items, with versioned migrations
- **Cloudflare Access:** login for the admin area

## What I learned

This was my first job building for someone else. It felt different. She didn't care how any of it worked, only that it worked every time she opened the admin page, so a lot of my time went to the boring side of the project: testing the admin flow and fixing edge cases, like blog posts that 404ed or pages that loaded without their styles, before she could run into them.
