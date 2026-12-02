+++
title = "Jurassic Fried Chicken"
description = "A bullet-hell boss fight in a kitchen, made in two days as the only programmer on a team of seven."
date = 2026-06-06
weight = 40

[extra]
status = "in progress"
role = "Sole programmer in a team of 7 (6 artists)"
tools = ["Godot 4.6", "GDScript", "GDShader"]
tags = ["games", "shaders", "game-jam"]
# thumbnail = "thumb.webp"
# demo = { type = "iframe", url = "https://www.the-oronco.com/jurrassic-fried-chicken/", aspect = "16/9" }  # once there is a web export
links = [
  { label = "Source on GitHub", url = "https://github.com/THE-ORONCO/jurrassic-fried-chicken" },
  { label = "HXG Jam 2026", url = "https://itch.io/jam/hxg-2026-1" },
]
+++

## The problem
[HXG Jam 2026](https://itch.io/jam/hxg-2026-1), theme *"Born to Die"*, two days. Our team was six artists and one
programmer: me. That meant a lot of art arriving at the same time, and one person turning it into a game.
The game is a bullet-hell jump-and-run dodge fight against a chef armed with a cleaver, a hammer and a pepper mill.

The biggest problem wasn't any single feature. It was **merging everyone's work into one project** while the clock was running.

## Constraints
- Two days, including setup.
- One programmer, so every gameplay feature, integration and bug fix went through me.
- No tools, workflows or file sharing were prepared before the jam.

## What I did

### Cutting down to the core and multiplying it
Two days are only enough for the core loop, so we cut most of the planned attacks and story moments and kept the
basic dodge gameplay. To keep the fight varied anyway, we **split the left and right arm's attacks** so they can be
combined freely. A handful of attacks per arm produces far more combinations than the number of attacks we could ever
have built by hand.

### Outlines in a shader, not in the art
The pepper flakes kept disappearing against parts of the background. Instead of asking the artists to draw outlines
on every sprite, I wrote a `GDShader` that adds the outline dynamically. The flakes stay readable on any background,
and the artists never had to think about it.

### A bullet spawner, and the limits of tools at a jam
I built a reusable bullet-spawner system so attacks could be assembled from components. In the end it wasn't ready
for the artists to use themselves, so I still implemented every attack. It made my own work faster, but it didn't
take work off my plate the way I'd hoped.

### State charts for characters
The chef and the player character run on state charts from the
[Godot State Charts](https://github.com/derkork/godot-statecharts) addon. They make states and transitions explicit
and easy to change under time pressure.

## Result
A playable boss fight with a full game loop (intro, start, win, lose and credits) delivered within the jam.

## What I learned
**Prepare before the jam starts.** Tools, workflows and the file-sharing solution should be ready on day zero.
Setting them up during the jam stressed everyone out, and with six artists and one programmer, integration is the
bottleneck. Tools meant to let artists work independently only help if they're ready *before* the artists need them.
