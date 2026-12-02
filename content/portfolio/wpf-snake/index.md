+++
title = "WPF Snake"
description = "Classic Snake in C#/WPF with a clean MVVM architecture, built for a university programming course."
date = 2025-06-02
weight = 60

[extra]
status = "finished"
role = "Solo"
tools = ["C#", "WPF", ".NET"]
tags = ["software-architecture", "games"]
links = [{ label = "Source on GitHub", url = "https://github.com/THE-ORONCO/WPF-Snake" }]
+++

## Overview
Snake built for the GPM1 programming lecture at HNU (2025). The focus is clean architecture rather than visuals.

## Architecture
- **MVVM**: Models hold the game state and logic, ViewModels expose bindable interfaces, and Views only render.
- State changes propagate Model → ViewModel → View purely through `INotifyPropertyChanged` events; the View never mutates state directly.
- Input uses WPF Commands: four movement commands bound to WASD/arrow keys, plus a start command (button or <kbd>Space</kbd>).

![Class diagram](https://raw.githubusercontent.com/THE-ORONCO/WPF-Snake/HEAD/ClassDiagram.png)
