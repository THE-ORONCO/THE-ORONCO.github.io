+++
title = "WPF Snake"
description = "Snake in C#/WPF: fitting a real-time game loop into MVVM data binding. Full marks for a university programming course."
date = 2025-06-02
weight = 60

[extra]
status = "finished"
role = "Solo"
tools = ["C#", "WPF", ".NET"]
tags = ["software-architecture", "games"]
links = [{ label = "Source on GitHub", url = "https://github.com/THE-ORONCO/WPF-Snake" }]
+++

## The problem
The assignment for the GPM1 programming lecture at HNU (2025) was to build a game in WPF, with MVVM strongly encouraged.
WPF is made for forms and business apps, not games. The real challenge was **fitting a real-time game loop into WPF**
and setting up data binding so the screen always shows the actual game state while staying responsive to input.

## What I did

### The model is the game
The `PlayField` model *is* the game state, including the timer that advances it. The ViewModel only connects that state
to the View and passes user input into the simulation. The View renders and nothing else.

- State changes flow Model → ViewModel → View purely through `INotifyPropertyChanged`. The View never mutates state.
- Input uses WPF Commands: four movement commands bound to WASD and the arrow keys, plus a start command (button or <kbd>Space</kbd>).

I considered decoupling the simulation from time and driving each update through the ViewModel. For a game this small
that only adds wiring. It pays off when the game is complex enough to need tests for correctness.

![Class diagram](https://raw.githubusercontent.com/THE-ORONCO/WPF-Snake/HEAD/ClassDiagram.png)

## Result
A clean, fully working Snake that received **full marks** for both the code and the project.

## In hindsight
- **I'd pull time out of the model.** A model that is stepped explicitly instead of ticking on its own timer is
  deterministic and easy to unit-test.
- **I wouldn't pick WPF for a game again.** It's a painful platform for anything real-time.

## What I learned
Representing the game as pure data, with a presentation layer bound on top, is valuable for structure and testing.
While implementing, I could focus purely on the mechanics. Wiring it all together is real work (and WPF made most of
that work painful), but in larger projects the same separation would let artists work on the presentation
independently of the simulation.
