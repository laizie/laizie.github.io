---
layout: page
title: Lazee
caption: iOS strength training tracker, live on the App Store
description: >
  A strength training tracker for lifters who want a fast way to log workouts. You can train
  with friends too.
date: 2025-11-01
image:
  path: /assets/img/projects/lazee-home.png
  alt: Lazee home screen
links:
  - title: App Store
    url: https://apps.apple.com/us/app/lazee/id6772380948
---

{% include project-meta.html id="lazee" %}

<div class="lz-phones">
  <img src="/assets/img/projects/lazee-home.png" alt="Lazee home screen" width="600" height="1298" loading="lazy">
  <img src="/assets/img/projects/lazee-active.png" alt="Lazee active workout" width="600" height="1298" loading="lazy">
  <img src="/assets/img/projects/lazee-progress.png" alt="Lazee progress tracking" width="600" height="1298" loading="lazy">
</div>

This idea came to me while working out, of course. I used to log all my sets and reps in my notes app. Eventually I got tired of deleting and replacing reps and sets, and the dates were all over the place. Worst of all, I only kept my current numbers, so I couldn't look back on my progress. I'd had the idea for a while but didn't really have the time or experience, so I told myself that once I was on summer break from NC State, I'd get to work on it.

I couldn't wait that long. I started the design process while still in school with whatever time I had, which got me a quick first prototype that still looked nice. Eventually it got somewhere I liked. My next goal was publishing it so the people I know could use it too.

Lazee started as a way for me to learn Xcode and Swift and turned into an app I liked enough to publish. I built it on my own and have kept up with updates and App Store review ever since. It has 30+ users now.

## What it does

- **Fast logging:** log weight and reps, pick a rest time from presets, fix a set you already logged, or reopen a workout you finished by accident
- **Freestyle workouts:** start lifting without a plan, then save the session as a workout day afterward
- **Exercise library:** a big built-in library with single-arm variations, plus your own custom exercises
- **Insights:** volume and tonnage over time, plus this week compared to the same point last week
- **Friends:** add friends with an invite link and pick what you share. You can open their workouts and compare lifts side by side
- **Train Together:** live shared workouts for people at the same gym, where everyone sees each other's sets as they happen
- **Apple Watch:** send a workout to the watch, with heart rate zones for cardio
- **Lazee Pro:** accent themes and a shareable progress report

## Tech

- **Swift + SwiftUI:** native iOS, with one set of animations and pressed states shared across the app
- **CloudKit:** sync, plus a public database for friend profiles and shared workouts
- **watchOS:** the companion watch app and a rest timer extension
- **Universal links:** friend invites and shared workouts open straight into the app. If it isn't installed, a [fallback page](https://github.com/laizie/lazeeapp-site) shows instead
- **App Store Connect:** TestFlight betas and App Store releases

## What I learned

Shipping it was a different job from building it. Once real people had their workout history in it, I couldn't break their data. Every update also had to get through App Store review.

The social features were the hardest part so far. A friend's profile has to publish completely or not at all, because half a profile showing up on someone else's phone is worse than no profile and it makes the whole app look broken to them. A Train Together session has to survive somebody's phone locking in the middle of a set. Both took a lot of fixing.

I also went through every screen at the largest accessibility text size. Plenty of them broke.

The code is private since it's a live App Store app.
