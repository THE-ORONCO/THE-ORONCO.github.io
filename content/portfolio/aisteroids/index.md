+++
title = "AIsteroids"
description = "An Asteroids-like game where the enemy ships are reinforcement-learning agents, and the reward design and tooling it took to make them behave."
date = 2026-04-15
weight = 30

[extra]
status = "in progress"
role = "Team of two: RL tooling & training integration"
tools = ["Godot 4.6", "C#", "GDScript", "Python", "Stable Baselines3", "ONNX"]
tags = ["games", "ai", "machine-learning", "tools"]
# thumbnail = "thumb.webp"
# video = { provider = "youtube", id = "VIDEO_ID" }   # e.g. a cut of recordings/ship-1..5.mp4
links = [{ label = "Source on GitHub", url = "https://github.com/THE-ORONCO/AIseroids" }]
+++

## The problem
Clever enemies in an Asteroids-style game are surprisingly hard to script. The game state is continuous: positions,
velocities and rotations instead of a neat grid. A good decision needs prediction: where the player will be, where the
asteroids are drifting, and whether a shot will actually land. Writing that as a decision tree or state machine quickly gets out of hand.

I wanted to learn the basics of reinforcement learning anyway, and this is exactly the kind of problem RL is good at.
You don't describe *how* to act. You describe what a good outcome looks like and let the agent find the path.
The catch is that this only works if the reward function is right.

## Constraints
- A two-person university project. My teammate built the gameplay mechanics, graphics and UI. I built the tooling
  around RL and integrated training into the game simulation.
- We used PPO via Stable Baselines3, the approach taught in the lecture and the simplest to set up.
- Godot had to act as the training environment, driven by a Python backend.

## What I did

### Shaping the reward from small, separate terms
Agents started reward hacking as soon as a reward was slightly off. Instead of one monolithic reward, I split it into
independent, weighted terms that could be tuned separately:

`health_delta`, `keep_distance`, `self_damage`, `too_fast`, `wave_clear_progress`, `score_delta` and `turn_bias`.

Two failure modes made this split necessary:

- **The pacifist agent.** When `self_damage` or `health_delta` were weighted too high, the agent learned that the
  safest strategy was never to fire. Lowering their weight relative to the other terms brought back aggressive behaviour.
- **The spinning agent.** Without a turn penalty, the agent learned to spin in place constantly instead of flying
  around. A naive penalty on every turn would have made it sluggish, so `turn_bias` keeps a running average of the
  turn direction over the last N ticks and decays it slightly every tick. A sudden sharp turn is fine. Turning in the
  same direction over and over gets punished.

### A training-run configurator instead of hand-written commands
Starting a run meant assembling a long command line for the Python backend. Keeping track of how each agent had been
trained also cost us a lot of time and headaches. I built a configurator into the game's main menu instead. It exposes
the hyperparameters (learning rate, PPO clip range, rollout size, LR schedule) and checkpoint and resume options, then
generates the exact command with **Copy CMD to Clipboard**. Experiments became faster to iterate on and reproducible without touching code.

### Running headless and in parallel
Training can run in the editor for debugging, or as several headless Godot instances in parallel for speed. TensorBoard
tracks progress, and checkpointing lets a run restart from a promising point instead of from scratch.

### ONNX in the engine
Trained policies are exported to ONNX and run inside Godot, so the finished game doesn't need a Python process.

## Result
Five agent generations (`ship-1` … `ship-5`) use the same reward setup and differ only in training time, each trained
longer than the last. Every model can be picked from the main menu and played against directly, so the effect of
more training is visible right in the game.

<!-- TODO (media): the clips already exist (recordings/ship-1..5.mp4). Add a ship-1 vs ship-5 comparison
     here, and fill the `video`/`thumbnail` fields above, as part of the media-adding task. -->

## What I learned
- **The reward is the design.** Every unintended weighting showed up as a degenerate strategy. Small, separately
  weighted reward terms made those problems diagnosable and fixable.
- **Tooling pays off early.** The configurator removed the most tedious and error-prone part of the loop.
- **When RL fits:** it suits agents with many possible actions and combinations, whose outcomes are easy to evaluate
  but whose path to a good decision is hard to compute by hand. Setting up scenarios and training against them is
  easier than designing a huge decision tree. The trade-off is less direct control over specific behaviour, though
  you can still override it for particular gameplay situations.
- I'd like to look beyond PPO in my own time and see how other algorithms handle the same game.
