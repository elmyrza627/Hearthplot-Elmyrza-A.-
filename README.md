# Sigma
Sigma
# Hearthplot

## Game concept
**Genre:** 2D Top-Down Survival / Base-Building Game  
The player explores the wilderness, gathers resources, constructs and expands a base, and survives against hostile enemies and changing weather conditions.

## Current progress
- [x] Player movement and controls
- [x] Resource gathering nodes and basic building placement
- [x] Dynamic weather system and procedural audio
- [ ] Enemy spawning and combat AI (enemy nodes exist, full attack logic is unfinished)
- [ ] Save/load system and full main menu

## Prototype screenshots

![Gameplay View 1](screenshots/screen1.png)
*Caption: Overview of the main game world, HUD, and starting area.*

![Gameplay View 2](screenshots/screen2.png)
*Caption: Testing the building system and environmental effects.*

## How one feature works
* **Feature:** Building System
* **File path:** `res://scripts/BuildingSystem.gd`
* **Function:** `_process(delta)` / `_unhandled_input(event)`
* **How it works:** When the player enters build mode, `_process(delta)` updates the preview ghost at the cursor position. When the player clicks on the map inside `_unhandled_input(event)`, the script checks `GameState` to verify the player has enough resources, deducts the cost, and instances a new `Structure` scene at the target position. On screen, the new building appears in the game world.
* **Predicted change:** If I remove the resource cost check before instancing the structure, the player will be able to build unlimited structures for free even with zero resources—and if the cost deduction still runs without the check, resource counts could go negative.

## Where it can be improved
* **Placement validation:** Block placement on top of water, rocks, existing structures, or the player hitbox, and show a clear red/green ghost tint.
* **Grid snapping & refunding:** Add optional grid snapping for cleaner base layouts and a dismantle/refund action so players can fix mistakes.
* **Weather-gameplay connection:** Make dynamic weather affect survival directly (e.g., rain slows campfires or speeds up crop growth; cold storms drain warmth faster away from shelter).
* **Decoupled data:** Move building costs, health, and stats out of scripts into Godot `Resource` files (`.tres`) for easier balancing.
* **Combat feedback:** Add hit flashes, knockback, sound cues, and health bars so night raids stay readable.

## Semester 2 roadmap
| Feature | Description | Priority |
| :--- | :--- | :--- |
| Enemy Combat & Waves | Complete enemy AI pathfinding, attacks, knockback feedback, and night-time raids. | High |
| Building Validation & Upgrades | Add collision/overlap checks, grid snapping, and the ability to upgrade or dismantle structures. | High |
| Crafting & Tools | Allow players to craft better gathering tools and weapons from collected resources. | High |
| Wildlife & Hunting | Expand `WildlifeManager` so animals roam, flee from threats, and drop food. | Medium |
| Save & Load System | Save player inventory, health, weather state, and placed buildings to a file. | Medium |
| Main Menu & Settings | Add a title screen with audio volume sliders, keybind/controls guide, and pause menu. | Low |
