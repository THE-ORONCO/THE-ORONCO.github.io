+++
title = "ECShmup"
description = "A bullet-hell tech demo built on a hand-written Entity Component System in C++, running natively and in the browser."
weight = 20

[extra]
status = "in progress"
role = "Solo"
tools = ["C++", "SDL3", "Dear ImGui", "WebAssembly"]
tags = ["games", "ecs"]
# The repository isn't public, so a link would 404 for visitors. Add one once it's public:
# links = [{ label = "Source on GitHub", url = "https://github.com/THE-ORONCO/ECShmup" }]
+++

## The problem
A bullet hell has huge numbers of entities that all behave the same way. I wanted an architecture that iterates
over them efficiently and lets me **add new mechanics without touching old code**. I also wanted to understand how an
Entity Component System works internally instead of just using one, and to learn C++ along the way.

So ECShmup isn't a game pitch (yet). It's a technical demo with a custom ECS at its core.

## Constraints
- Learning C++ at the same time as building the engine.
- It had to run natively **and** as a WebAssembly build in the browser.
- Rendering had to stay backend-agnostic.

## What I did

### Writing the ECS myself
I considered plain OOP and straightforward procedural code. ECS fit the problems I knew were coming best:
- **Many identical entities.** Systems iterate over tightly packed component data instead of calling into thousands of objects.
- **Extensibility.** New behaviour is a new component plus a new system, and existing code stays untouched.
- **Testability.** Systems are isolated, so each part of the game can be tested separately.

Building it from scratch instead of using an existing library was deliberate: the point was to learn how it works underneath.

### SDL3 + Dear ImGui
SDL3 handles windowing, input and rendering behind an abstraction that works on both desktop and web. ImGui provides
debug and tooling UI on top.

### Native and WASM from one codebase
I set up the project so the same code builds for desktop and for the browser.

## Result
<!-- TODO (fio): add entity counts, frame times, screenshots and a browser demo once development settles.
     None exist yet, and early numbers would change anyway. -->
Work in progress. Numbers and a playable browser build will follow.

## What I learned
**The C++ build setup was worse than I expected.** Getting builds working for native and WASM took most of the first
two weeks, before any game code existed. The ECS design itself was the fun part. Toolchains are a project of their own,
and next time I'll budget time for them.
<!-- TODO: lessons about ECS internals (storage layout, queries, system ordering) once further along -->
