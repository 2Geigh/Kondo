# Kondo 🎮

An Nintendo Entertainment System (NES) emulator with AI-assisted TAS generation.

## Motivation

I want to delve deeper into both embedded programming and machine learning. This project is my attempt at combining both.

## Goals

### Phase 1: Emulation

First phase will be to actually emulate NES ROMs and have them playable via the keyboard.

### Phase 2: Speedrunning

Second phase will implement the following features for speedrunning _Super Mario Bros._:
  
  - A global timer that begins when the game starts

  - The ability to automatically restart the run when a user-specified event happens (_e.g.,_ reset upon Mario dying, or upon collecting a power-up).
  
  - Speedrun-specific hotkeys (start timer, reset run, etc.)

### Phase 3: AI

Third phase will implement an embedded AI that can develop a neural network locally to speedrun _Super Mario Bros._ using the features from Phase 2.
