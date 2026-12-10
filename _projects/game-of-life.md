---
layout: page
title: Conway's Game of Life
caption: Conway's Game of Life in Java, a learning project for Swing GUIs and OOP
description: >
  Conway's Game of Life in Java with a Swing GUI, built to learn Java windows and
  object-oriented design.
date: 2026-01-07
image:
  path: /assets/img/projects/game-of-life.gif
  alt: Conway's Game of Life
links:
  - title: GitHub
    url: https://github.com/laizie/laizie-GameOfLife
---

{% include project-meta.html id="game-of-life" %}

<figure class="lz-figure">
  <img src="/assets/img/projects/game-of-life.gif" alt="Conway's Game of Life running" width="418" height="286" loading="lazy">
</figure>

This was one of my first personal projects. I didn't think it would be too hard, but figured it would still teach me something new in Java. I was wrong about the first part. It felt like I had to learn all of Java Swing just to get started. Eventually I figured it out and made it happen.

It's a Java version of [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life), the classic cellular automaton where simple birth-and-death rules produce surprisingly complex patterns. I built it to get hands-on with Java windows (Swing) and to practice structuring a program with object-oriented design.

## What it does

- Simulates Conway's Game of Life on a grid, evolving the cells generation by generation
- Renders the live grid in a Swing window and steps the simulation on a timer
- Keyboard controls for interacting with the simulation

## Tech

- **Java:** core language
- **Swing / AWT:** a `JFrame` window, with a `Timer` driving each generation and key handling for input
- **OOP:** a `Game` loop on top of a `Grid` model, with input handled in its own `Controller` class

## What I learned

Two things. The first was building a real windowed GUI in Java with Swing, which took most of the time. The second was structure. I didn't want everything crammed into one file, so the grid holds the state and the controller owns the keyboard, which means the rules never have to know where input comes from and adding a new control doesn't touch them at all.
