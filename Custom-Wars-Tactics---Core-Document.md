# The CWT Core Document

## Introduction

Okay, this document was a long time coming. We need an outline of the direction of Custom Wars Tactics, and this document works to facilitate that core direction. To keep things short and concise, the plan now is to make a game that will encompass the universes of Advance Wars 2, Advance Wars DS, and Advance Wars Days of Ruin. Our goal is to expand and streamline the experience without over-complicating the game. There is a few things of note that I want to assure everyone reading this about what this means for the engine itself.

* This direction will attempt not to compromise the ability to create Advance Wars 2, Advance Wars Dual Strike, or Advance Wars Days of Ruin within the engine.

We will try to encompass all the Advance Wars games and their mechanics under the engine roof to the best of our ability. Therefore, even if this game idea doesn't hold up in the end, we can always fall back to the base games and build up from there. Those games will most likely be modifications integrated as part of the engine.

* This engine will still attempt to allow custom elements

Our engine will be built from the parts used to create custom elements in the game. Therefore, allowing those with enough time and interest, to build their own custom elements in the game. The process is not guaranteed to have a user interface, but it'll most likely need a text editor for simple changes, and some scripting knowledge for bigger changes.

* This engine will try to cover as much architectures as possible

The big assurance is that we will brave the challenges of creating an interface that'll work for PC, tablet, and phones. It is also important to us that this game runs in Windows, Mac, and Linux as well

* This engine will first try to tackle multiplayer first, and once working build in single player experiences second

The fact is that we need to make sure the base we are working on is actually as smooth and functional as possible before moving on to anything bigger. In order for that, the game has to work well, and all core features (such as basic game play, unit functionality, graphics, menus, networking) should be in the game before moving on to any bigger features (campaigns, in-game lobbies, war rooms, etc). 

## The Core Plans - Discussing how Advance Wars 5 would look like

These are plans that have been repeated and are pretty significant. So I'm just noting the ones that I've heard repetitively and have actually stuck within my mind as things that sound like really strong ideas for what would probably happen if we were combining the AW2, AWDS, and AWDoR worlds.

## Damage Formulas

### Key

* DMG% - Total Damage (expressed as a percentage)
* B - Base Damage (in damage chart) [Default: 55%]
* ATK% - Attacking CO attack value (130 for Kanbei) [Default: 100%]
* R - Random percentage (0% - 9%) [Default: 0%]
* ATKHP - HP of attacker - [Default: 10HP]
* AW2DEF% - AW2 Defending CO Defense Value (80 for Grimm) - [Default: 100%]
* AW2DTS - AW2 Defending Terrain Stars (plain = 1, wood = 2) - [Default: 0TS]
* AWDRDEF% - AWDoR Defending CO Defense Value (80 for Grimm) - [Default: 100%]
* AWDRDTS - AWDoR Defending Terrain Stars (plain = 1, wood = 2) - [Default: 0TS]
* DEFHP - HP of defender - [Default: 10HP]

### AW2 Damage Formula

DMG% = {[B * ATK% / 100] + R%} * (ATKHP / 10) * {[200 - (DEF% + DTS * DEFHP) / 10] / 100}

### AWDoR Damage Formula

DMG% = [B * (ATKHP / 10) * ATK%] / (DEF% + DTS * DEFHP / 10)

### Custom Wars Tactics - Combined Damage Formula

DMG% = [(B * ATK% + R%) * ATKHP] * [200 - (AW2DEF% + AW2DTS * DEFHP)] / [1000 * (AWDRDEF% + AWDRDTS * DEFHP)]

## Armor System

This engine should have a system that simplifies the damage charts in order to make way for a easier way to integrate new units, terrain, Commanding Officers, and properties into the game without having to write a massive chart.

### Under Massive Construction
