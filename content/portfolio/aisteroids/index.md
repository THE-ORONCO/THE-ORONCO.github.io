+++
title = "AIsteroids"
description = "An Asteroids-like game where the enemy ships are reinforcement-learning agents trained against the player."
date = 2026-04-15
weight = 30

[extra]
status = "in progress"
role = "TODO"
tools = ["Godot 4.6", "C#", "GDScript", "Python", "Stable Baselines3", "ONNX"]
tags = ["games", "ai", "machine-learning", "tools"]
# thumbnail = "thumb.webp"
# video = { provider = "youtube", id = "VIDEO_ID" }   # e.g. a cut of recordings/ship-1..5.mp4
links = [{ label = "Source on GitHub", url = "https://github.com/THE-ORONCO/AIseroids" }]
+++

## Overview
A small Asteroids-style space shooter whose adversaries aren't scripted: each enemy ship is a policy trained with
reinforcement learning (PPO via Stable Baselines3) directly against the Godot game, then exported to ONNX and run in-engine.

## Training pipeline
- Godot acts as the training environment; a Python training script drives it, in the editor or as headless
  parallel instances for faster training.
- A training-run configurator built into the game's main menu generates the exact training command
  (`Copy CMD to Clipboard`), so experiments are reproducible without memorising CLI flags.
- Checkpointing and resuming let training restart from critical inflection points.
- TensorBoard tracks progress; hyperparameters (learning rate, PPO clip range, rollout size, LR schedule) are exposed for tuning.

## Results
Five agent generations (`ship-1` … `ship-5`) were recorded. Each trained model can be picked and played against directly from the main menu.

TODO: what changed between generations, what you learned, a short clip of the best agent.
