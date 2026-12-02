+++
title = "prosumer"
description = "A lightweight, self-hosted RSS reader in a single container that has become my daily driver for news, videos and talks."
weight = 50

[extra]
status = "in progress"
role = "Solo"
tools = ["Go", "HTMX", "SQLite", "Docker"]
tags = ["tools", "web", "databases"]
# The repository isn't public, so a link would 404 for visitors. Add one once it's public:
# links = [{ label = "Source on Codeberg", url = "https://codeberg.org/fio/prosumer" }]
+++

## The problem
I want to read and watch content without interruptions and without algorithmic feeds. I don't want to visit a dozen
platforms to stay up to date, and I don't want to fall for feeds whose job is to waste my time. I want my reading
progress in **one place**.

I'd used RSS readers before, including Thunderbird and Tiny Tiny RSS, but each had pain points that would have taken more
than a few pull requests to fix. So I built my own: a lightweight, extensible reader that runs as **one container with
an integrated database**.

## Constraints
- Self-hosted on my home server, so it has to stay small and easy to run.
- One container with no separate database server, which meant SQLite.
- It has to stay fast with a large backlog: my feed currently holds about **100,000 items**.

## What I did

### A deliberately small stack
prosumer is written in Go. The frontend is server-rendered with Go's standard `html/template` and uses HTMX for partial page updates, so there is
no JavaScript build step and no SPA framework. For the database I use [modernc.org/sqlite](https://pkg.go.dev/modernc.org/sqlite),
a pure-Go port of SQLite. It removes the need for cgo and C libraries, so the binary builds and cross-compiles easily
and the container stays small. I kept other dependencies to a minimum for the same reason.

### Data layout for 100k items
The hardest part wasn't fetching feeds. It was **structuring and persisting the data** so the app feels snappy in
every situation. That meant:
- designing the schema around the access patterns the UI actually uses
- adding indices in exactly the places those queries need them, and not everywhere
- learning which queries SQLite handles quickly and which ones it doesn't

<!-- TODO (fio): add a concrete query example: what was slow, why, and which index or schema change fixed it -->

## Result
prosumer runs on my home server and delivers my news, videos and GDC talks every day. It has replaced the other readers
and become my daily driver for media.

## What I learned
A lot about SQLite: how it stores data on disk, how indices work, and which access patterns are fast and which are slow.
At 100k items, data layout matters far more than application code.
