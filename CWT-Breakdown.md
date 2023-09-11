![Custom Wars](https://i.imgur.com/dfAqrqs.png)

# Custom Wars Tactics Breakdown

## What is the point of this?

Okay, so let's first talk about the purpose of this document. There is so much information about Custom Wars Tactics, but it is a lot harder to find it all in one place. So, instead of having people have to search far and wide to find this data, this document will attempt to accumulate it all in one spot. If it can't fit on here, then we will put links to guide you where this information can be found.

## What is Custom Wars Tactics?

Custom Wars Tactics has two parts, the engine and the community.

The Custom Wars Tactics engine is an attempt to blend the gameplay styles of Advance Wars 2: Black Hole Rising, Advance Wars 3: Dual Strike, and Advance Wars 4: Days of Ruin / Dark Conflict. The goal of this engine is to be as customizable as possible, but the focus of the engine is to be able to customize maps, terrain, properties, units, commanding officers, and game rules. The technologies that we are using for the main game engine is both JavaScript for the online version, and Java for the downloadable version. The plan is to have artificial intelligence (AI) and simple online lobbies.

The Custom Wars Tactics leadership team and community consists of members that are focused on evolving the Advance Wars gameplay, as well as preserving as much of the Advance Wars history as possible. We strive for inclusivity wherever possible, as the more knowledge we have the better we'll be as a learning unit. This project is a spiritual successor to the original Custom Wars, so we hope to achieve what they did and hopefully more in the future. 

# Game Rules

## Introduction

This game is striving to be a mix between Advance Wars 2: Black Hole Rising, Advance Wars 3: Dual Strike, and Advance Wars 4: Days of Ruin / Dark Conflict. However, we can't take everything from everywhere, so this is going to be a breakdown on what the core engine is taking from each of the game types. We did write up one of these before, but as new ideas come in, we do not truly update them in the sheets. I hope to not turn this one into the same thing, but an attempt was made if it does :P. There are also going to be some custom elements in this sheet, which we will label as Custom Wars Tactics. We strive to stay as close to the base games as we possibly can, but you can judge for yourself how good of a job we did.

## Units

### Damage Formula

The damage formula of Custom Wars Tactics is a 50/50 blend of both the Advance Wars 2 and Advance Wars 4 damage formula

| Stars | AW2 | AW4 | CWT |
| :---: | :---: | :---: | :---: |
| 0* | 55% | 55% | 55% |
| 1* | 49% | 50% | 49% |
| 2* | 44% | 45% | 44% |
| 3* | 38% | 42% | 39% |
| 4* | 33% | 39% | 35% |
| 5* | 27% | 36% | 31% |
| 6* | 22% | 34% | 27% |
| 7* | 16% | 32% | 23% |
| 8* | 11% | 30% | 19% |
| 9* | 5% | 28% | 16% |
| 10* | 0% | 27% | 13% |



# Miscellaneous Information 

## Damage Conversion #2

This was made to convert AWDoR defense values into the literal damage percentages for AW2. It is my quick reference for handling how many stars certain defensive values is in AWDoR. For instance, AWDoR Commander Waylon has 410 defense, so that would translate to about 7.5* (100 atk / 175 def) when converting to Advance Wars 2. This chart helps with those types of conversions.

| Stars | AW2 | AWDoR | CWT |
| :---: | :---: | :---: | :---: |
| 0* | 55% | 100/100 (0*) | 55% |
| 1* | 49% | 100/111 (1*) | 49% |
| 2* | 44% | 100/125 (2*) | 44% |
| 3* | 38% | 100/142 (4*) | 39% |
| 4* | 33% | 100/166 (6*) | 35% |
| 4.5* | 30% | 100/181 (8*) | 33% |
| 5* | 27% | 100/200 (10*) | 31% |
| 6* | 22% | 100/250 (15*) | 27% |
| 7* | 16% | 100/333 (23*) | 23% |
| 7.5* | 13% | 100/400 (30*) | 21% |
| 8* | 11% | 100/500 (40*) | 19% |
| 9* | 5% | 100/1000 (90*) | 16% |
| 9.9* | 1% | 100/2000 (190*) | 14% |
| 10* | 0% | 100/10000 (990*) | 13% |



Design Document Information

Hello CWT Team,

Welcome to where the entire game will be fleshed out, and the main place where ideas will be sorted out and realized for Custom Wars Tactics. I am JakeSamiRulz, and this documents sole focus is to outline exactly which mechanics are being considered for inclusion into this game, and why these inclusions were done.

I want this to be an iterative process, the goal is to slowly chip away at any bad ideas within the document until we get a solid game for Custom Wars Tactics that takes elements for the previous Advance Wars Games and pushes it into one unit. The main sources of inspiration for CWT Main is Advance Wars 2 and Advance Wars Days of Ruin. 

Without further delay, I’ll be laying out all design elements into chapters for organization purposes. When completed, I will probably create a table of contents for quick browsing of the material until we can get a final draft completed of the data. This document will cover the first initial drafts of what the game play of Custom Wars Tactics will consist of.

# 0.1 Game philosophy

Before going to in-depth, I want you to know my yardstick for improving Advance Wars. Every game has problems, but I feel the closest game comparator to Advance Wars is Chess. This brings in some pretty distinct philosophies when improving the game from a multiplayer setting.

Players must have access to all available units in the game from the start
Any game abilities can not affect what units are available
The map must be constant, and items within it must have clear distinction

In short, when making any choice regarding this game, I ask myself if such a concept would work for chess before proceeding to implement it. Chess gives us toys with a simple moveset, but the amount of complexity comes with how those toys interact. That essence is a major part of what I feel is the ‘core of Advance Wars’, and each decision made I try not to detract too much with what made Advance Wars the game we know and love today.

# 0.2 Rules of Engagement

This document was a long time coming and was created to outline the direction of Custom Wars Tactics. To keep things concise, the plan is to make a game that will encompass the universes of Advance Wars 2, Advance Wars DS and Advance Wars Days or Ruin. Our goal is to expand and streamlining the experience without over-complicating the game

* 0.2a - This game will not attempt to compromise the ability to create Advance Wars 2, Advance Wars Dual Strike, or Advance Wars Days of Ruin within the engine

We will try to encompass all the Advance Wars games and their mechanics under the engine roof to the best of our ability. Even if this game idea doesn’t hold up, we can always fall back to the base games and build up from there.

* 0.2b - This engine will attempt to host custom elements

Our engine will be built from parts used to create custom elements in the game. With enough time and interest, people can build their own custom elements in the game. The process of creation is not guaranteed to have a user interface, but it’ll most likely need a text editor for simple changes, and some scripting knowledge in JavaScript for bigger changes.

* 0.2c - This engine will try to cover as many architectures as possible

We will try and build as close to the metal in JavaScript to cover as many architectures as possible. In short, we’ll have an interface that works for the following:

Windows PC
Linux PC
Macintosh PC
Android Phones and Tablets
Apple Phones and Tablets

* 0.2d - This engine will try to tackle Versus/Multiplayer first, and build on single player experiences second

This is more of order of operations, but the game base we are working on has to be as smooth and functional as possible before moving on to anything bigger. The game has to work well, and all core features (basic game play, unit functionality, graphics, menus) should be in before moving on to any bigger features (campaigns, in-game lobbies, war rooms, etc).

# 1.0 Unit List

The core of the game lies in the units, and it is a primary focus of Custom Wars Tactics. Of the units, there are ones that I’d like to refer to as Core units, which reduces the list to a main roster of units that’ll be always available in the game. The job of the core units is to represent the Advance Wars games of AW2, AWDS, and AWDoR, while giving each unit a distinct role in the game. Underlined units are the ones that are representative of their class in AW.

* Infantry - Cheap, quick, low damaging, captures buildings
* Mech - Heavier, slow but consistent, moderate damage, capture buildings
* Bike - Quick, low damage, capture buildings
* Recon - Quick, good in Fog Of War, spot, uniquely can fire and use assist, early harassment
* Flame Tank (Flare) - Quick, aids in Fog Of War, anti-terrain defense, mid-game harassment, flamethrower unit
* Anti-Air - Excellent against air and infantry, slightly weak against vehicles and other tanks
* Tank - Well balanced ground offensive and defensive option, great vs vehicles and inf
* Medium Tank - Stronger than tank with a little less movement
* Heavy Tank - Stronger that Md. tank with the least movement
* NeoTank - Stronger than Heavy tank with a little more movement
* Artillery - Indirect unit with tiny range, cheap ground attacker
* Anti-tank - Indirect unit with tiny range, strong contender vs Tanks and copters
* Rockets - Indirect unit with moderate range, strong contender vs Naval
* Missiles - Indirect unit with moderate range, strong contender vs Stealth
* Piperunner - Indirect unit only capable of running on pipes, can fire on all unit types
* APC (Rig) - Made for repairing units, ferrying soldiers, and building temporary facilities
* Interceptor (Fighter) - Direct unit based on air to air combat, king of the skies?
* Bomber - Direct unit based on air to ground combat
* Stealth - Air unit that can hide and fire on all unit types
* Duster (Lt. Fighter) - Direct air unit based on ground and air harassment
* Striker (Seaplane) - Direct air unit made for heavy harassment
* Black Bomb (Nuke) - An exploding missile that weakens (but doesn’t kill) units in range
* Battle Copter - Air unit for harassing ground units, strength comparable to Tank
* Transport Copter - An air unit made for ferrying soldiers
* Battleship - AWDS driven, boasts largest indirect range with great damage
* Destroyer - AWDoR Battleship with a disadvantage against ships, move and fire
* Carrier - AWDS Carrier able to produce, launch, and load air units, indirect anti-air
* Submarine - Capable of diving, menace to landers, battleships, and destroyers
* Cruiser - Direct unit menace to air units and submarines
* Lander - Ferries Land units
* Black Boat - Builds buildings, heals and repairs units for little HP
* Gun Boat - One shot weapon, ferries foot soldiers

_1.0a - Unit Attributes_

Attributes for a unit is the little icons that show up for a unit, split into ailments and static

Hit Points - How much Hit Points a unit has, can be healed by property, unit, or CO Power. CO Powers, terrain abilities, or units can also lower HP directly.
Movement - How much a unit is allowed to move in a map, replenishes daily
Movement Type - Affects how a unit is hindered by terrain
Fuel/Rations (Foot Soldiers) - A unit has a limited amount and it’s depleted by either movement, daily rations, or weather. Running out means death for air and sea, and land units will not be able to move. Replenished by supplying on a property or using an APC. As an ailment, it shows when you have 33% or less fuel.
Ammo - A unit cannot fire primary weapons without ammo. Is depleted when an enemy fires or counterattacks. Can be replenished by properties or an APC. As an ailment, it shows when you have 33% or less ammo.
Materials (optional) - Used for limiting the amount of an item you can build from a unit, like temporary airports and temporary seaports.
Disabled (ailment) - Shown when your unit is forced to use the Wait command at the start of a turn.
Load - How many units are currently garrisoned within this unit
Rank - The amount of rank your unit has amassed, either by kills or usage of CO powers in the game. Ranks currently are I (+5 atk/+5 def), II (+10 atk/+10 def), Veteran (+20 atk/+20 def) and Ace (+20 atk/+20 def) [x2 CO Zone Range]
CO Unit - Shows when your unit is a commanding officer unit, which has the added bonus of emitting a Commanding Officer Zone which boosts stats for unit further.

_**1.0b - Unit Movement Types**_

Infantry - Movement type of foot soldiers, able to traverse all terrain but sea but has difficulty passing rough terrain.
Mech - Movement type of foot soldiers, able to traverse all terrain but sea equally
Tires (Tire A) - Movement of  most Vehicles, decent movement on all terrain except water and mountain tiles. Exceedingly slow movement on forest tiles.
Bike (Tire B) - Movement of Bike and Anti-Tank Vehicles, decent movement on all terrain but water and mountain tiles
Tread - Movement of tanks, decent movement on all terrain except water and mountain tiles
Oozium - Movement of Oozium, able to traverse all terrain but sea
Pipeline - Movement of Piperunners - Perfect movement on Pipes and Factories only
Transport (Lander) - Movement of landing units allowing traversal of sea and shoals
Sea - Movement of Ships allowing traversal of sea and sea bridges
H.Air - Movement of jets - Unhindered movement over all terrain
M.Air - Movement of bi-planes - Unhindered movement over all terrain
L.Air - Movement of helicopters - Unhindered movement over all terrain

# 1.1 Unit Abilities

This is a small look into abilities that exist for units both passive and impassive

1.1a - [Assist](https://cwtactics.blogspot.com/2018/08/off-grid-assistance-required.html) 

This ability enables an allied direct unit to call aid from allied indirect units able to fire upon the unit being targeted, given the direct unit wasn’t able to fire upon this unit themselves. Doing so will cause the direct unit to wait and the indirect unit to use an ammo.

Black Bomb - Can’t use assist
Recon - Can use assist/fire at the same time
Hide/Dive - Assist cannot be used on hidden units, even if an enemy is next to them

1.1b - Siege

This ability enables units to have a passive ability in battle. Created as a way to make sea units have a better price justification for their abilities. These abilities are automatic at the start of each turn. Below will have a list of Siege Abilities the units have. 

The Siege range is: [1~<The maximum firing range of the unit + 1>] (Deprecated)
Siege Command - One shot ability that can be targeted anywhere on the map 

Resupply [R] (APC Rig) - Resupplies allied units
Barrage [R] (Battleship) - Prevents enemy capture
Ballistic [S] (Destroyer) - Able to Move and Fire indirectly
Air Support [S] (Carrier) - Able to build air units
Espionage [R] (Submarine) - Able to stop enemy passive abilities
Scramble [R] (Cruiser) - Able to stop Property production 
Buyback [S] (Lander) - ½ funds returned from sunk loaded units
Restore [R] (Black Boat) - Repair heals and supplies allied units in 2x2 range
Raid [S] (Gun Boat) - Can capture temp properties
Old Ability [R] - [Stops loading and joining, ½ enemy funds and repairs]

1.1c - Leader Unit (Upgrade)

A Leader Unit is a unique unit that is only available to a single Commanding Officer. These units are made to help balance a Commanding Officer, but also to add something unique to the battlefield that only that commander can give. These units are made to be strong, and many of them can change the game. 

Megatank - Honorary Leader Unit given to all players available for an expensive price

A unit is allowed to upgrade to a Commanding Officer Leader Unit if it meets the following requirements.

You have ½ the funds of the unit required to upgrade
The unit you are trying to upgrade is within the Commanding Officer Zone
Costs one rank to build the unit or upgrade a basic unit to a leader unit

Leader Units can also be produced from a corresponding base, airport, or seaport for the full price of the unit without being in the commanding officer zone. Losing the commanding officer does not mean losing the leader unit.

Placing a CO within a leader unit will unlock the Ace Rank, which doubles the CO Zone


1.1d - [Mid-Air](https://cwtactics.blogspot.com/2018/08/off-grid-mid-air-materials.html)

A semi-controversial mechanic which allows high air units (like the duster and striker) to maintain enough height to not get shot by machine guns, but low enough to not be able to fire upon interceptors, bombers, and stealths in an attempt to make higher tier units more worth their price. Made to work with the assist mechanic

1.1e - Mortar ‘Lob’ (Tile Ability)

A unit ability that explodes and creates fire within a tile. Fire causes tiles in a 2x2 radius around affected tile to be visible in Fog of War to all sides and also reduces the terrain stars on that tile to zero. Fire has piercing vision the tile it’s on, does not block unit traversal, nor does it hurt units within it. Lava tiles will create a fire effect indefinitely, and movement will act like plains. Oil rigs explode like a silo when ignited by one of these mortars, causing 3 hp damage in a 2x2 range area.

1.1f - Piercing Vision

A unit ability that allows units to see through Fog of War as though it is clear as day within their vision range. In CWT, It also has the added bonus of letting hidden and dived units be visible.

1.1g - Mercenary

A mercenary unit is a unit with a special symbol. This unit cannot use the ‘Wait’ or ‘Join’ command, and can’t participate in unit ‘joins’. If the mercenary unit is still active when the day ends, the unit will leave the battlefield permanently. Mercenary units that have used an action become yours.

This is to create temporary units that die at end of day. Made to help handle overpowered commanding officer powers (like Hachi and Sensei) that create many units on the screen.

1.1h - Entrench X* (Pending Review)

Initially designed for Mech Units but can be generalized for all units, If a unit doesn’t move, they will receive an option to Entrench, which grants the unit +X terrain stars until they move again (where X is the amount of terrain stars added) Entrench happens after CO and other bonuses are applied. Once activated, it doesn’t become available again until the unit moves.

1.1i - Mines (Pending Review)

Initially designed for Leader Units or the transport Copter, It deploys a 3HP non-lethal damage mine that damages land or sea units that run over it. This does not TRAP! or stop action when the mine is ran over by enemy units. Allied units running over their own mines are unaffected. These are detectable and can be disabled by recons or gunboats if they sit on top of them.

1.1j - Recruit

This ability is tied to mercenary units (and possibly neutral units). You can Recruit mercenary Units by sitting them on an allied property, and selecting recruit. Recruiting costs the full price of the unit, causes it to wait, and removes the mercenary status of the unit.

# 1.2 Classic Unit Abilities

This is a look into the classic abilities porting over from the original Advance Wars

1.2a - Wait

This causes a unit to wait, effectively skipping its turn.

1.2b - Move

This causes a unit to traverse the map, largely affected by the movement modifier and also the terrain cost for units. At the end of a movement, the unit is forced to perform another action or wait.

1.2c - Trap

If a unit movement path crosses a unit that is hidden (via Fog of War or ability), then the unit is forced to wait on the space before the collision.

1.2d - Fire (Attack)

This causes a unit to fire upon another opposing unit within its firing range. The opposing unit must be a legal target. Direct enemy units will counterattack if they are able and adjacent to enemy unit.

1.2e - Capture

This causes a unit to attempt to gain control of an enemy or neutral property or facility. Usually reduces the capture points according to the remaining HP of a unit, but can be altered by Commanding Officer effects

1.2f - Supply

This causes a unit to top off the fuel and refill the ammo of all units surrounding it. Units are not allowed to resupply themselves.

1.2g - Build (Property)

Similar to capture, this allows a unit to build a temporary property using its remaining HP to determine how quickly the item builds.

This functionality is extended in Custom Wars Tactics, where instead of material cost each temp building has an HP cost, which is the minimum remaining HP the unit can be before building the structure. 

After the structure is built, the unit will take (X) HP lethal damage where (X) is the HP cost of the temporary building. Units destroyed in this way will drop the loaded unit on the tile they are on (or be forced to use unload if there are multiple loaded units) after successfully building the structure.

1.2h - Load

This will allow an allied unit to occupy the same space as another unit, given that unit has load slots available for holding that unit within. Losing the unit carrying another unit will cause all units to be lost.

1.2i - Unload

If a unit is carrying another unit, the unload command will become available. This will drop the carried unit onto an adjacent valid space and cause both the unit carrier and the unloaded unit to wait.

1.2j - Launch (Unit)

If a unit is carrying another unit, the launch command will become available. This will drop the carried unit onto an adjacent valid space and that unit will be able to perform movement and another action as normal. This causes the unit carrier to wait.

1.2k - Join

If a unit is trying to combine with the same unit, and the unit in that spot is less than full HP. The units can combine together to form one unit with the combined HP of both units. Any excess HP is converted into funds.

1.2l - Hide/ Dive

A unit can choose this command to hide. Hidden units can only be seen by units adjacent to them (or detected), and can only be shot by units that are within their height or depth tier. Using this will cause your unit to wait. Also is known to cost more fuel.

1.2m - Unhide/ Surface

A unit can choose this command to become visible. Visible units usually absorb less fuel, but using this command does cause a unit to wait.

1.2n - Build (Unit)

This allows a unit to build units like properties do. This can be for either air, sea, or land. Units built this way are placed within a unit loading slots.

1.2o - Launch (Silo)

This allows a unit to launch a missile from a Missile Silo, which has various effects depending on where it was launched.

1.2p - Load CO

This allows a unit to load a commanding officer unit, which has the added bonus of emitting a Commanding Officer Zone which boosts stats for unit further.

1.2q - Explode

This allows a unit to destroy itself, causing HP damage over a wide tile area that doesn’t kill

1.2r - Destroy

This allows a unit to destroy itself, but the unit cannot be waiting for this to occur

1.2s - Repair

This allows a unit to heal a unit by a certain amount of HP, usually targeted but can also be in a radius around a unit.

# 1.3 Damage Formulas

This section is for explaining the damage formulas within Custom Wars Tactics. CWT uses a combined damage formula capable of performing both games damage calculations.

1.3a - Key

A key of terms for describing damage formulas

* DMG% - Total Damage (expressed as a percentage)
* B - Base Damage (in damage chart) [Default: 55%]
* ATK% - Attacking CO attack value (130 for Kanbei) [Default: 100%]
* R - Random percentage (0% - 9%) [Default: 0%]
* ATKHP - HP of attacker - [Default: 10HP]
* AW2DEF% - AW2 Defending CO Defense Value (80 for Grimm) - [Default: 100%]
* AW2DTS - AW2 Defending Terrain Stars (plain = 1, wood = 2) - [Default: 0TS]
* AW4DEF% - AWDoR Defending CO Defense Value (80 for Grimm) - [Default: 100%]
* AW4DTS - AWDoR Defending Terrain Stars (plain = 1, wood = 2) - [Default: 0TS]
* DEFHP - HP of defender - [Default: 10HP]

1.3b - AW2 (Advance Wars - Black Hole Rising) Damage Formula

DMG% = {[B * ATK% / 100] + R%} * (ATKHP / 10) * {[200 - (DEF% + DTS * DEFHP) / 10] / 100}

1.3c - AW4 (Advance Wars Days of Ruin) Damage Formula

DMG% = [B * (ATKHP / 10) * ATK%] / (DEF% + DTS * DEFHP / 10)

1.3d - CWT (Custom Wars Tactics) Combined Damage Formula

DMG% = [(B * ATK% + R%) * ATKHP] * [200 - (AW2DEF% + AW2DTS * DEFHP)] / [1000 * (AW4DEF% + AW4DTS * DEFHP)]

# 2.0 Terrain

Terrain is the traversable land mass in Advance Wars. Terrain can either be traversable, destructible, or impassable. Determining which terrain affects which unit is done by the terrain cost mechanic, which tells you how much movement points is needed for a unit to cross a particular terrain. The other element of terrain is terrain stars, which tells you how much defense a unit will get on a particular traversable tile. Destructible terrain is always impassable until it is destroyed, in which it’ll turn into a passable tile. The two major factors which affect a terrain cost and terrain stars are CO abilities, weather, and in CWT, anything that casts fire on a tile.

In Fog of War (FOW), terrain tiles are only visible if within a units vision range. Certain tiles require units to be adjacent to them in order to view those tiles. Piercing vision allows units not to have to be adjacent to a tile in order to see into it.

Plain (PLIN) - A grass or desert tile that allows little hindered traversal for land units
Forest (FRST) - A difficult land traversal tile great for hiding land units in FOW
Mountain (MNTN) - A foot soldier traversal tile with really high defense
River (RIVR) - A foot soldier traversal tile with really low defense
Road (ROAD) - A easy land traversal imperative for moving all land units quickly
Bridge (BRDG) - Allows traversal of land units over seas and rivers
Reef (REEF) - A sea tile that gives little defense for sea units
Wasteland (WTLD) - A destroyed piece of land, minimal defensive properties
Ruins (RUIN) - A destroyed building, provides a bit of defense
Shoals/ Beaches (SHOA) - A tile that allows landers to drop off and pick up land units.
Marsh (MRSH) - Shallow seas which allows lander or (all naval but sub[possibly]), hover, tread, and foot soldier movement
Seas (SEAS) - A deep sea tile for traversal of sea and undersea units
Meteor (METR) - Destructible terrain that conducts plasma pathways
Plasma (PLZM) - Indestructible terrain that blocks unit movement
Plasma Pipe (PLZP) - Indestructible tile that conducts plasma and blocks movement
Plasma Pipeseam (PZPS) - Destructible tile that conducts plasma & blocks movement
Pipe (PIPE) - Indestructible tile that blocks movement
Piperail (PIPR) - Traversable terrain that allows all land units to cross it
Swamp (SWMP) - Forest terrain located within a marsh/ river tile for foot soldiers
Mist (MIST) - Forest like terrain found in seas that allow sea units to hide
Rough Sea (RSEA) - A sea with a little bit of a higher movement cost
Fire/Lava (FIRE) - A cracked tile revealing lava which causes a permanent fire effect
Wall (WALL) - A structure that blocks movement for all ground-units expect foot soldiers.
Null/Void (NULL) - A tile that has 0 movement cost and is all black [created in AWBW]

# 2.1 Terrain Abilities

These are abilities of the terrain that specifically affect the tile itself and the operation of that tile

2.1a - Terrain Stars

This is a count of how much defense a particular tile will give a unit sitting on it. The more stars on a terrain, the higher the defense. This bonus usually only affects ground and sea type units by default.

2.1b - Terrain Cost

This number counts exactly how much movement points it costs to traverse a particular tile. It is separated per unit. Some tiles can’t be crossed by any unit, and those are denoted by an X in the cost (or -1 in the sheets)

2.1c - Fog of War

Fog of War causes units to be invisible outside the vision range of allied units, unit abilities, buildings, terrain effects such as fire, and commanding officer effects. Units can change tiles of fog of war to visible by driving over them. They reset to normal each day.

2.1d - Mist of War

Mist of War is a weaker Fog of War that allows players to see into the tiles where units are, but doesn’t allow them to shoot into the tile until the units are within the vision range of the tile. It follows all the same rules as fog of war.

2.1e - Fire

A tile set on fire has the following attributes:

Defense stars on the tile will be set to 0
Piercing vision is on the tile
Tiles within 2x2 range has vision for all players
Tile is traversable, and units sitting on the tile can’t be hurt by the tile
A tile set on fire lasts for one full day, until start of next turn of player who started it

Weather affects fire

Snow - Fire negates snow bonuses when sitting on the tile
Rain - Rain prevents fire from settling on the tiles, negating all passive fire effects
Heatwave - Fire remains on board until heatwave ends
Wind - Creates a spreading effect that will have fire spread to adjacent tiles

# 3.0 Properties

Properties are an extension of terrain, and therefore share a lot of qualities with terrain and terrain type. One of the biggest defining features of properties is that they are the way the player interacts with the map. Properties can allow the player to retrieve funds, heal units, damage units, or build new units into the map. Some properties are destructible and have an Hit Point Value and a place on the damage table list. Below is a list of properties in the various games, and their function.

A ‘Player Funding Property’ will give a player funds each and every turn. It’ll also repairs and resupplies units of a particular type, depending on the building it is.

Headquarters (HQTR) - Player funding property where capture leads to defeat
City (CITY) - Most common player funding property
Factory (BASE) - Player funding property used to build land units
Airport (APRT) - Player funding property used to build air units
Seaport (PORT) - Player funding property used to build sea units
Communication Tower (CMTR) - Property used to increase unit combat capabilities
Missile Silo (SILO) - Neutral property used for firing a non-lethal damaging missile
Missile Silo Platform (PLTF) - Neutral property after firing a Silo missile
Radar (RADR) - Neutral property for improving Line of Sight in a map
Temporary Airport (TAPT) - Property for repairing and resupplying air units
Temporary Seaport (TSPT) - Property for repairing and resupplying sea units
Rubble (RUBL) - Neutral property representing a burned out building
Pipeseam (PIPS) - Destructible Property representing points of weak pipe
Fort or Stronghold (FORT) - Property for heavily defending land units
Research Lab (LABS) - Player funding factory for unit research, defeat if all captured
Oil Rig (ORIG) - Player property for improving funds of properties, resupplies sea units
Gate (GATE) - A capture property that allows movement for all players when neutral but when controlled by a side only that side can move threw it.
Capture Point (CPNT) - A place that hold strategic value in the area of the map or control of structures in an area.
Flag (FLAG) -  Capture of this leads to defeat acts as HQ.
Sea Fort (SEAF) - Property for defending sea units and repairing sea and copters

3.0a - Property Attributes

Attributes for player properties and destructible properties

Hit Points - How much Hit Points a property has, usually can’t be repaired once damaged
Capture Points - How much time a building takes in order to be captured and/or built. Most buildings have 20 Capture Points, which means they have 2 days to get captured by a full health unit. Units with less HP take longer to capture, as capture speed is determined by remaining HP
Terrain Stars - Borrowed from terrain, it is the amount of defense a building gives a unit
Funds - Certain properties give funds to a player each turn, which can be used to build, upgrade, and repair units.

# 3.1 Inventions

Inventions are special properties that allow special function on a turn by turn basis. They are mostly used for campaign in order to give an extra varied challenge and majority of invention take up more than 1x1 tiles of space on the board. Whether it be a natural barrier, or a cannon bent on destruction, inventions help make campaigns memorable.

They aren’t important currently, but they will be later and will be listed at that point.

# 3.2 Property Abilities

This is the abilities that properties have within the game

3.1a - Build

This ability allows properties to build units of a certain type or group of types depending on the building. The building will place the unit in wait on top of the property when built, and units can’t be built if there is another unit sitting on top of the property. Units usually cost funds from the players player pool of Gold.

3.2a - Fire

Firing allows an invention to fire a non-lethal danaging shot on an unsuspecting enemy unit. Firing can also be automatic, and will occur at the start of a turn.

# 4.0 Commanding Officers

This sheet will go over the abilities and attributes associated with Commanding Officers, rather than talking about the commanding officers themselves. That topic is so broad, it’ll probably warrant its own sheet.

Each Commanding Officer has a Morale Bar, which is the amount of damage output is taken by a Commanding Officer before they are allowed to use a super powered turn. The amount of charge varies depending on the Commanding Officer.

AW2

Each star is 9000G, and increased by 20% for each use. After 10 uses, each star is then reduced to 18000G (200%) permanently.

AWDS

Same as AW2, except the value is determined by star values, which vary depending on the type of unit

Light Units = 0.4
Medium Units = 0.6
Heavy Units = 0.8
Armored Units = 1.0
Heavy Armored Units = 1.2

AWDoR

Destroyed units gained experience, which ranked up units and also allowed them to fill up the Commanding Officer bar. Kills from a CO Unit netted double the amount than kills from units within the zone. 10 kills gave a free power (or 5 if using just a CO Unit)

CWT

This game will use a hybrid of the AW2 and AWDS systems for charging. AW2 outside the CO Zone, and AWDS within the CO Zone. Unit Ranking is the only thing determined by kills, and units can’t rank above the CO Unit Rank

4.0a - Daily Abilities (D2D)

These abilities occur daily, and is usually a list of abilities that a Commander has that slightly differentiates them from their counterparts

4.0b - Commanding Officer Zone (COZ)

These abilities also occur daily, but only within the Commanding Officer Zone. Any ability listed in this slot will stack with the daily ability. Commanding Officer Zones are only available when loading in a Commanding Officer Unit.

Commanding Officer Zone in CWT has a default range of 2x2 diamond tiles. The zone can be grown by charging the Commanding Officer Power (COP) and Commanding Officer Super Power (SCOP) Morale bar to full without using the power. A unit gets +1 zone when passing the COP mark and +2 zone for filling up the bar to maximum.

4.0c - Commanding Officer Power (COP)

This ability is triggered by the player, and gives a powered up turn of stats that stacks onto the Daily Ability and Commanding Officer Zone.

4.0d - Super Commanding Officer Power (SCOP)

This ability is triggered by the player, and gives a powered up turn of stats that stacks onto the Daily Ability and Commanding Officer Zone. This power is usually stronger than the Commanding Officer Power

4.0e - Commanding Officer Flash Power (COFP)

This ability is triggered by the player. Extends the CO Zone to cover the entire map for 1 day. This actually occurs when your CO is loaded into a Leader Unit. (Previous cost: one rank to perform)

4.0f - Commanding Officer Merge Power (COMP)

By filling up both Commanding Officers Morale Bars to each have their Power, the user can perform a Commanding Officer Merge power, which combines the Commanding Officer Stats of both Commanders D2D and Powers for one turn, and forces a commander switch at the end of turn.

4.0g - Commanding Officer Tag Power (COTP)

By filling up both Commanding Officers Morale Bars to full, the user can perform a Commanding Officer Tag power. This creates one turn using the first Commanders super, followed by a switch to another immediate turn using the other players power.

4.0h - Commanding Officer Switch (COS)

When playing with multiple Commanders in a team, this command allows you to switch to the other commander at the end of the turn

4.0i - Send Transfer

When commanders are playing on double front maps, they are allowed to send units from the secondary battlefield to the primary battlefield. If implemented, CWT should allow this to happen both ways.

4.0j - Delete

Units that are no longer of any use can be removed using the ‘delete’ command. This action can not be used on units that have used up their action, unless overridden by a Commanding Officer ability.

4.0k - Affinity

In AWDS, affinity boosted day-to-day luck for tag COs. In CWT, affinity will control how fast a CO bar charges in general if both of those members are in the same team.

4.0l - Yield

This forces a player to lose the match completely, triggering the loss

4.0m - End Turn

This ends the turn for the player, giving the opponent a chance to counterattack and resetting all the wait commands.

4.0n - Quit Game

Unlike yield, this lets the player quit without seeing any defeat quotes and sends them to the main menu

4.0o - Anomaly Power (AP) [Pending Review - Needs Rework]

This is a CO ability created to allow boss CO’s to be able to use a final form when in a normal game mode. The anomaly is a powered up version of a super power, but relegated only for boss CO’s to retain their true power. It is triggered when using the CO Super when your CO unit is out and either of these conditions are met:

When an enemy unit is capturing your HQ (Panic Button)

The anomaly power will then be an option which will permanently give you these effects:

Your Commanding Officer Zone permanently covers the entire map
Your Super Power will always be the Anomaly version
Losing your CO Unit for any reason will end the game in Defeat

Anomaly Power can be described as being drawn from dimensional energy, and could be based on either an element or emotion.

# 5.0 Menu

These go over the menu options for each screen

5.0a - Title Screen

The title screen just displays the title of the game, with a press start icon for testing.

Enter - Sends you to Main Menu

5.0b - Main Menu

The Main Menu will have items specific for the main game. This list will expand as need for more menu items becomes necessary

Versus - Starts a typical versus map (currently for 2 players and no AI)
Back - Sends a user back to the title screen

5.0c - Versus Menu

This is the place where the game happens, and where we will test out the various abilities of the game itself. For brevity, there will be nothing listed in this section, as it is pretty much covered by all the other sections and below.

To be expanded as more abilities and rules become available. Still have to list:

Map changes, if any
Hello CWT Team,

Welcome to where the entire game will be fleshed out, and the main place where ideas will be sorted out and realized for Custom Wars Tactics. I am JakeSamiRulz, and this documents sole focus is to outline exactly which mechanics are being considered for inclusion into this game, and why these inclusions were done.

I want this to be an iterative process, the goal is to slowly chip away at any bad ideas within the document until we get a solid game for Custom Wars Tactics that takes elements for the previous Advance Wars Games and pushes it into one unit. The main sources of inspiration for CWT Main is Advance Wars 2 and Advance Wars Days of Ruin. 

Without further delay, I’ll be laying out all design elements into chapters for organization purposes. When completed, I will probably create a table of contents for quick browsing of the material until we can get a final draft completed of the data. This document will cover the first initial drafts of what the game play of Custom Wars Tactics will consist of.

0.1 Game philosophy

Before going to in-depth, I want you to know my yardstick for improving Advance Wars. Every game has problems, but I feel the closest game comparator to Advance Wars is Chess. This brings in some pretty distinct philosophies when improving the game from a multiplayer setting.

Players must have access to all available units in the game from the start
Any game abilities can not affect what units are available
The map must be constant, and items within it must have clear distinction

In short, when making any choice regarding this game, I ask myself if such a concept would work for chess before proceeding to implement it. Chess gives us toys with a simple moveset, but the amount of complexity comes with how those toys interact. That essence is a major part of what I feel is the ‘core of Advance Wars’, and each decision made I try not to detract too much with what made Advance Wars the game we know and love today.

0.2 Rules of Engagement

This document was a long time coming and was created to outline the direction of Custom Wars Tactics. To keep things concise, the plan is to make a game that will encompass the universes of Advance Wars 2, Advance Wars DS and Advance Wars Days or Ruin. Our goal is to expand and streamlining the experience without over-complicating the game

0.2a - This game will not attempt to compromise the ability to create Advance Wars 2, Advance Wars Dual Strike, or Advance Wars Days of Ruin within the engine

We will try to encompass all the Advance Wars games and their mechanics under the engine roof to the best of our ability. Even if this game idea doesn’t hold up, we can always fall back to the base games and build up from there.

0.2b - This engine will attempt to host custom elements

Our engine will be built from parts used to create custom elements in the game. With enough time and interest, people can build their own custom elements in the game. The process of creation is not guaranteed to have a user interface, but it’ll most likely need a text editor for simple changes, and some scripting knowledge in JavaScript for bigger changes.

0.2c - This engine will try to cover as many architectures as possible

We will try and build as close to the metal in JavaScript to cover as many architectures as possible. In short, we’ll have an interface that works for the following:

Windows PC
Linux PC
Macintosh PC
Android Phones and Tablets
Apple Phones and Tablets

0.2d - This engine will try to tackle Versus/Multiplayer first, and build on single player experiences second

This is more of order of operations, but the game base we are working on has to be as smooth and functional as possible before moving on to anything bigger. The game has to work well, and all core features (basic game play, unit functionality, graphics, menus) should be in before moving on to any bigger features (campaigns, in-game lobbies, war rooms, etc).

1.0 Unit List

The core of the game lies in the units, and it is a primary focus of Custom Wars Tactics. Of the units, there are ones that I’d like to refer to as Core units, which reduces the list to a main roster of units that’ll be always available in the game. The job of the core units is to represent the Advance Wars games of AW2, AWDS, and AWDoR, while giving each unit a distinct role in the game. Underlined units are the ones that are representative of their class in AW.

Infantry - Cheap, quick, low damaging, captures buildings
Mech - Heavier, slow but consistent, moderate damage, capture buildings
Bike - Quick, low damage, capture buildings
Recon - Quick, good in Fog Of War, spot, uniquely can fire and use assist, early harassment
Flame Tank (Flare) - Quick, aids in Fog Of War, anti-terrain defense, mid-game harassment, flamethrower unit
Anti-Air - Excellent against air and infantry, slightly weak against vehicles and other tanks
Tank - Well balanced ground offensive and defensive option, great vs vehicles and inf
Medium Tank - Stronger than tank with a little less movement
Heavy Tank - Stronger that Md. tank with the least movement
NeoTank - Stronger than Heavy tank with a little more movement
Artillery - Indirect unit with tiny range, cheap ground attacker
Anti-tank - Indirect unit with tiny range, strong contender vs Tanks and copters
Rockets - Indirect unit with moderate range, strong contender vs Naval
Missiles - Indirect unit with moderate range, strong contender vs Stealth
Piperunner - Indirect unit only capable of running on pipes, can fire on all unit types
APC (Rig) - Made for repairing units, ferrying soldiers, and building temporary facilities
Interceptor (Fighter) - Direct unit based on air to air combat, king of the skies?
Bomber - Direct unit based on air to ground combat
Stealth - Air unit that can hide and fire on all unit types
Duster (Lt. Fighter) - Direct air unit based on ground and air harassment
Striker (Seaplane) - Direct air unit made for heavy harassment
Black Bomb (Nuke) - An exploding missile that weakens (but doesn’t kill) units in range
Battle Copter - Air unit for harassing ground units, strength comparable to Tank
Transport Copter - An air unit made for ferrying soldiers
Battleship - AWDS driven, boasts largest indirect range with great damage
Destroyer - AWDoR Battleship with a disadvantage against ships, move and fire
Carrier - AWDS Carrier able to produce, launch, and load air units, indirect anti-air
Submarine - Capable of diving, menace to landers, battleships, and destroyers
Cruiser - Direct unit menace to air units and submarines
Lander - Ferries Land units
Black Boat - Builds buildings, heals and repairs units for little HP
Gun Boat - One shot weapon, ferries foot soldiers

1.0a - Unit Attributes

Attributes for a unit is the little icons that show up for a unit, split into ailments and static

Hit Points - How much Hit Points a unit has, can be healed by property, unit, or CO Power. CO Powers, terrain abilities, or units can also lower HP directly.
Movement - How much a unit is allowed to move in a map, replenishes daily
Movement Type - Affects how a unit is hindered by terrain
Fuel/Rations (Foot Soldiers) - A unit has a limited amount and it’s depleted by either movement, daily rations, or weather. Running out means death for air and sea, and land units will not be able to move. Replenished by supplying on a property or using an APC. As an ailment, it shows when you have 33% or less fuel.
Ammo - A unit cannot fire primary weapons without ammo. Is depleted when an enemy fires or counterattacks. Can be replenished by properties or an APC. As an ailment, it shows when you have 33% or less ammo.
Materials (optional) - Used for limiting the amount of an item you can build from a unit, like temporary airports and temporary seaports.
Disabled (ailment) - Shown when your unit is forced to use the Wait command at the start of a turn.
Load - How many units are currently garrisoned within this unit
Rank - The amount of rank your unit has amassed, either by kills or usage of CO powers in the game. Ranks currently are I (+5 atk/+5 def), II (+10 atk/+10 def), Veteran (+20 atk/+20 def) and Ace (+20 atk/+20 def) [x2 CO Zone Range]
CO Unit - Shows when your unit is a commanding officer unit, which has the added bonus of emitting a Commanding Officer Zone which boosts stats for unit further.

1.0b - Unit Movement Types

Infantry - Movement type of foot soldiers, able to traverse all terrain but sea but has difficulty passing rough terrain.
Mech - Movement type of foot soldiers, able to traverse all terrain but sea equally
Tires (Tire A) - Movement of  most Vehicles, decent movement on all terrain except water and mountain tiles. Exceedingly slow movement on forest tiles.
Bike (Tire B) - Movement of Bike and Anti-Tank Vehicles, decent movement on all terrain but water and mountain tiles
Tread - Movement of tanks, decent movement on all terrain except water and mountain tiles
Oozium - Movement of Oozium, able to traverse all terrain but sea
Pipeline - Movement of Piperunners - Perfect movement on Pipes and Factories only
Transport (Lander) - Movement of landing units allowing traversal of sea and shoals
Sea - Movement of Ships allowing traversal of sea and sea bridges
H.Air - Movement of jets - Unhindered movement over all terrain
M.Air - Movement of bi-planes - Unhindered movement over all terrain
L.Air - Movement of helicopters - Unhindered movement over all terrain

1.1 Unit Abilities

This is a small look into abilities that exist for units both passive and impassive

1.1a - [Assist](https://cwtactics.blogspot.com/2018/08/off-grid-assistance-required.html) 

This ability enables an allied direct unit to call aid from allied indirect units able to fire upon the unit being targeted, given the direct unit wasn’t able to fire upon this unit themselves. Doing so will cause the direct unit to wait and the indirect unit to use an ammo.

Black Bomb - Can’t use assist
Recon - Can use assist/fire at the same time
Hide/Dive - Assist cannot be used on hidden units, even if an enemy is next to them

1.1b - Siege

This ability enables units to have a passive ability in battle. Created as a way to make sea units have a better price justification for their abilities. These abilities are automatic at the start of each turn. Below will have a list of Siege Abilities the units have. 

The Siege range is: [1~<The maximum firing range of the unit + 1>] (Deprecated)
Siege Command - One shot ability that can be targeted anywhere on the map 

Resupply [R] (APC Rig) - Resupplies allied units
Barrage [R] (Battleship) - Prevents enemy capture
Ballistic [S] (Destroyer) - Able to Move and Fire indirectly
Air Support [S] (Carrier) - Able to build air units
Espionage [R] (Submarine) - Able to stop enemy passive abilities
Scramble [R] (Cruiser) - Able to stop Property production 
Buyback [S] (Lander) - ½ funds returned from sunk loaded units
Restore [R] (Black Boat) - Repair heals and supplies allied units in 2x2 range
Raid [S] (Gun Boat) - Can capture temp properties
Old Ability [R] - [Stops loading and joining, ½ enemy funds and repairs]

1.1c - Leader Unit (Upgrade)

A Leader Unit is a unique unit that is only available to a single Commanding Officer. These units are made to help balance a Commanding Officer, but also to add something unique to the battlefield that only that commander can give. These units are made to be strong, and many of them can change the game. 

Megatank - Honorary Leader Unit given to all players available for an expensive price

A unit is allowed to upgrade to a Commanding Officer Leader Unit if it meets the following requirements.

You have ½ the funds of the unit required to upgrade
The unit you are trying to upgrade is within the Commanding Officer Zone
Costs one rank to build the unit or upgrade a basic unit to a leader unit

Leader Units can also be produced from a corresponding base, airport, or seaport for the full price of the unit without being in the commanding officer zone. Losing the commanding officer does not mean losing the leader unit.

Placing a CO within a leader unit will unlock the Ace Rank, which doubles the CO Zone


1.1d - [Mid-Air](https://cwtactics.blogspot.com/2018/08/off-grid-mid-air-materials.html)

A semi-controversial mechanic which allows high air units (like the duster and striker) to maintain enough height to not get shot by machine guns, but low enough to not be able to fire upon interceptors, bombers, and stealths in an attempt to make higher tier units more worth their price. Made to work with the assist mechanic

1.1e - Mortar ‘Lob’ (Tile Ability)

A unit ability that explodes and creates fire within a tile. Fire causes tiles in a 2x2 radius around affected tile to be visible in Fog of War to all sides and also reduces the terrain stars on that tile to zero. Fire has piercing vision the tile it’s on, does not block unit traversal, nor does it hurt units within it. Lava tiles will create a fire effect indefinitely, and movement will act like plains. Oil rigs explode like a silo when ignited by one of these mortars, causing 3 hp damage in a 2x2 range area.

1.1f - Piercing Vision

A unit ability that allows units to see through Fog of War as though it is clear as day within their vision range. In CWT, It also has the added bonus of letting hidden and dived units be visible.

1.1g - Mercenary

A mercenary unit is a unit with a special symbol. This unit cannot use the ‘Wait’ or ‘Join’ command, and can’t participate in unit ‘joins’. If the mercenary unit is still active when the day ends, the unit will leave the battlefield permanently. Mercenary units that have used an action become yours.

This is to create temporary units that die at end of day. Made to help handle overpowered commanding officer powers (like Hachi and Sensei) that create many units on the screen.

1.1h - Entrench X* (Pending Review)

Initially designed for Mech Units but can be generalized for all units, If a unit doesn’t move, they will receive an option to Entrench, which grants the unit +X terrain stars until they move again (where X is the amount of terrain stars added) Entrench happens after CO and other bonuses are applied. Once activated, it doesn’t become available again until the unit moves.

1.1i - Mines (Pending Review)

Initially designed for Leader Units or the transport Copter, It deploys a 3HP non-lethal damage mine that damages land or sea units that run over it. This does not TRAP! or stop action when the mine is ran over by enemy units. Allied units running over their own mines are unaffected. These are detectable and can be disabled by recons or gunboats if they sit on top of them.

1.1j - Recruit

This ability is tied to mercenary units (and possibly neutral units). You can Recruit mercenary Units by sitting them on an allied property, and selecting recruit. Recruiting costs the full price of the unit, causes it to wait, and removes the mercenary status of the unit.

1.2 Classic Unit Abilities

This is a look into the classic abilities porting over from the original Advance Wars

1.2a - Wait

This causes a unit to wait, effectively skipping its turn.

1.2b - Move

This causes a unit to traverse the map, largely affected by the movement modifier and also the terrain cost for units. At the end of a movement, the unit is forced to perform another action or wait.

1.2c - Trap

If a unit movement path crosses a unit that is hidden (via Fog of War or ability), then the unit is forced to wait on the space before the collision.

1.2d - Fire (Attack)

This causes a unit to fire upon another opposing unit within its firing range. The opposing unit must be a legal target. Direct enemy units will counterattack if they are able and adjacent to enemy unit.

1.2e - Capture

This causes a unit to attempt to gain control of an enemy or neutral property or facility. Usually reduces the capture points according to the remaining HP of a unit, but can be altered by Commanding Officer effects

1.2f - Supply

This causes a unit to top off the fuel and refill the ammo of all units surrounding it. Units are not allowed to resupply themselves.

1.2g - Build (Property)

Similar to capture, this allows a unit to build a temporary property using its remaining HP to determine how quickly the item builds.

This functionality is extended in Custom Wars Tactics, where instead of material cost each temp building has an HP cost, which is the minimum remaining HP the unit can be before building the structure. 

After the structure is built, the unit will take (X) HP lethal damage where (X) is the HP cost of the temporary building. Units destroyed in this way will drop the loaded unit on the tile they are on (or be forced to use unload if there are multiple loaded units) after successfully building the structure.

1.2h - Load

This will allow an allied unit to occupy the same space as another unit, given that unit has load slots available for holding that unit within. Losing the unit carrying another unit will cause all units to be lost.

1.2i - Unload

If a unit is carrying another unit, the unload command will become available. This will drop the carried unit onto an adjacent valid space and cause both the unit carrier and the unloaded unit to wait.

1.2j - Launch (Unit)

If a unit is carrying another unit, the launch command will become available. This will drop the carried unit onto an adjacent valid space and that unit will be able to perform movement and another action as normal. This causes the unit carrier to wait.

1.2k - Join

If a unit is trying to combine with the same unit, and the unit in that spot is less than full HP. The units can combine together to form one unit with the combined HP of both units. Any excess HP is converted into funds.

1.2l - Hide/ Dive

A unit can choose this command to hide. Hidden units can only be seen by units adjacent to them (or detected), and can only be shot by units that are within their height or depth tier. Using this will cause your unit to wait. Also is known to cost more fuel.

1.2m - Unhide/ Surface

A unit can choose this command to become visible. Visible units usually absorb less fuel, but using this command does cause a unit to wait.

1.2n - Build (Unit)

This allows a unit to build units like properties do. This can be for either air, sea, or land. Units built this way are placed within a unit loading slots.

1.2o - Launch (Silo)

This allows a unit to launch a missile from a Missile Silo, which has various effects depending on where it was launched.

1.2p - Load CO

This allows a unit to load a commanding officer unit, which has the added bonus of emitting a Commanding Officer Zone which boosts stats for unit further.

1.2q - Explode

This allows a unit to destroy itself, causing HP damage over a wide tile area that doesn’t kill

1.2r - Destroy

This allows a unit to destroy itself, but the unit cannot be waiting for this to occur

1.2s - Repair

This allows a unit to heal a unit by a certain amount of HP, usually targeted but can also be in a radius around a unit.

1.3 Damage Formulas

This section is for explaining the damage formulas within Custom Wars Tactics. CWT uses a combined damage formula capable of performing both games damage calculations.

1.3a - Key

A key of terms for describing damage formulas

DMG% - Total Damage (expressed as a percentage)
B - Base Damage (in damage chart) [Default: 55%]
ATK% - Attacking CO attack value (130 for Kanbei) [Default: 100%]
R - Random percentage (0% - 9%) [Default: 0%]
ATKHP - HP of attacker - [Default: 10HP]
AW2DEF% - AW2 Defending CO Defense Value (80 for Grimm) - [Default: 100%]
AW2DTS - AW2 Defending Terrain Stars (plain = 1, wood = 2) - [Default: 0TS]
AW4DEF% - AWDoR Defending CO Defense Value (80 for Grimm) - [Default: 100%]
AW4DTS - AWDoR Defending Terrain Stars (plain = 1, wood = 2) - [Default: 0TS]
DEFHP - HP of defender - [Default: 10HP]

1.3b - AW2 (Advance Wars - Black Hole Rising) Damage Formula

DMG% = {[B * ATK% / 100] + R%} * (ATKHP / 10) * {[200 - (DEF% + DTS * DEFHP) / 10] / 100}

1.3c - AW4 (Advance Wars Days of Ruin) Damage Formula

DMG% = [B * (ATKHP / 10) * ATK%] / (DEF% + DTS * DEFHP / 10)

1.3d - CWT (Custom Wars Tactics) Combined Damage Formula

DMG% = [(B * ATK% + R%) * ATKHP] * [200 - (AW2DEF% + AW2DTS * DEFHP)] / [1000 * (AW4DEF% + AW4DTS * DEFHP)]

2.0 Terrain

Terrain is the traversable land mass in Advance Wars. Terrain can either be traversable, destructible, or impassable. Determining which terrain affects which unit is done by the terrain cost mechanic, which tells you how much movement points is needed for a unit to cross a particular terrain. The other element of terrain is terrain stars, which tells you how much defense a unit will get on a particular traversable tile. Destructible terrain is always impassable until it is destroyed, in which it’ll turn into a passable tile. The two major factors which affect a terrain cost and terrain stars are CO abilities, weather, and in CWT, anything that casts fire on a tile.

In Fog of War (FOW), terrain tiles are only visible if within a units vision range. Certain tiles require units to be adjacent to them in order to view those tiles. Piercing vision allows units not to have to be adjacent to a tile in order to see into it.

Plain (PLIN) - A grass or desert tile that allows little hindered traversal for land units
Forest (FRST) - A difficult land traversal tile great for hiding land units in FOW
Mountain (MNTN) - A foot soldier traversal tile with really high defense
River (RIVR) - A foot soldier traversal tile with really low defense
Road (ROAD) - A easy land traversal imperative for moving all land units quickly
Bridge (BRDG) - Allows traversal of land units over seas and rivers
Reef (REEF) - A sea tile that gives little defense for sea units
Wasteland (WTLD) - A destroyed piece of land, minimal defensive properties
Ruins (RUIN) - A destroyed building, provides a bit of defense
Shoals/ Beaches (SHOA) - A tile that allows landers to drop off and pick up land units.
Marsh (MRSH) - Shallow seas which allows lander or (all naval but sub[possibly]), hover, tread, and foot soldier movement
Seas (SEAS) - A deep sea tile for traversal of sea and undersea units
Meteor (METR) - Destructible terrain that conducts plasma pathways
Plasma (PLZM) - Indestructible terrain that blocks unit movement
Plasma Pipe (PLZP) - Indestructible tile that conducts plasma and blocks movement
Plasma Pipeseam (PZPS) - Destructible tile that conducts plasma & blocks movement
Pipe (PIPE) - Indestructible tile that blocks movement
Piperail (PIPR) - Traversable terrain that allows all land units to cross it
Swamp (SWMP) - Forest terrain located within a marsh/ river tile for foot soldiers
Mist (MIST) - Forest like terrain found in seas that allow sea units to hide
Rough Sea (RSEA) - A sea with a little bit of a higher movement cost
Fire/Lava (FIRE) - A cracked tile revealing lava which causes a permanent fire effect
Wall (WALL) - A structure that blocks movement for all ground-units expect foot soldiers.
Null/Void (NULL) - A tile that has 0 movement cost and is all black [created in AWBW]

2.1 Terrain Abilities

These are abilities of the terrain that specifically affect the tile itself and the operation of that tile

2.1a - Terrain Stars

This is a count of how much defense a particular tile will give a unit sitting on it. The more stars on a terrain, the higher the defense. This bonus usually only affects ground and sea type units by default.

2.1b - Terrain Cost

This number counts exactly how much movement points it costs to traverse a particular tile. It is separated per unit. Some tiles can’t be crossed by any unit, and those are denoted by an X in the cost (or -1 in the sheets)

2.1c - Fog of War

Fog of War causes units to be invisible outside the vision range of allied units, unit abilities, buildings, terrain effects such as fire, and commanding officer effects. Units can change tiles of fog of war to visible by driving over them. They reset to normal each day.

2.1d - Mist of War

Mist of War is a weaker Fog of War that allows players to see into the tiles where units are, but doesn’t allow them to shoot into the tile until the units are within the vision range of the tile. It follows all the same rules as fog of war.

2.1e - Fire

A tile set on fire has the following attributes:

Defense stars on the tile will be set to 0
Piercing vision is on the tile
Tiles within 2x2 range has vision for all players
Tile is traversable, and units sitting on the tile can’t be hurt by the tile
A tile set on fire lasts for one full day, until start of next turn of player who started it

Weather affects fire

Snow - Fire negates snow bonuses when sitting on the tile
Rain - Rain prevents fire from settling on the tiles, negating all passive fire effects
Heatwave - Fire remains on board until heatwave ends
Wind - Creates a spreading effect that will have fire spread to adjacent tiles

3.0 Properties

Properties are an extension of terrain, and therefore share a lot of qualities with terrain and terrain type. One of the biggest defining features of properties is that they are the way the player interacts with the map. Properties can allow the player to retrieve funds, heal units, damage units, or build new units into the map. Some properties are destructible and have an Hit Point Value and a place on the damage table list. Below is a list of properties in the various games, and their function.

A ‘Player Funding Property’ will give a player funds each and every turn. It’ll also repairs and resupplies units of a particular type, depending on the building it is.

Headquarters (HQTR) - Player funding property where capture leads to defeat
City (CITY) - Most common player funding property
Factory (BASE) - Player funding property used to build land units
Airport (APRT) - Player funding property used to build air units
Seaport (PORT) - Player funding property used to build sea units
Communication Tower (CMTR) - Property used to increase unit combat capabilities
Missile Silo (SILO) - Neutral property used for firing a non-lethal damaging missile
Missile Silo Platform (PLTF) - Neutral property after firing a Silo missile
Radar (RADR) - Neutral property for improving Line of Sight in a map
Temporary Airport (TAPT) - Property for repairing and resupplying air units
Temporary Seaport (TSPT) - Property for repairing and resupplying sea units
Rubble (RUBL) - Neutral property representing a burned out building
Pipeseam (PIPS) - Destructible Property representing points of weak pipe
Fort or Stronghold (FORT) - Property for heavily defending land units
Research Lab (LABS) - Player funding factory for unit research, defeat if all captured
Oil Rig (ORIG) - Player property for improving funds of properties, resupplies sea units
Gate (GATE) - A capture property that allows movement for all players when neutral but when controlled by a side only that side can move threw it.
Capture Point (CPNT) - A place that hold strategic value in the area of the map or control of structures in an area.
Flag (FLAG) -  Capture of this leads to defeat acts as HQ.
Sea Fort (SEAF) - Property for defending sea units and repairing sea and copters

3.0a - Property Attributes

Attributes for player properties and destructible properties

Hit Points - How much Hit Points a property has, usually can’t be repaired once damaged
Capture Points - How much time a building takes in order to be captured and/or built. Most buildings have 20 Capture Points, which means they have 2 days to get captured by a full health unit. Units with less HP take longer to capture, as capture speed is determined by remaining HP
Terrain Stars - Borrowed from terrain, it is the amount of defense a building gives a unit
Funds - Certain properties give funds to a player each turn, which can be used to build, upgrade, and repair units.

3.1 Inventions

Inventions are special properties that allow special function on a turn by turn basis. They are mostly used for campaign in order to give an extra varied challenge and majority of invention take up more than 1x1 tiles of space on the board. Whether it be a natural barrier, or a cannon bent on destruction, inventions help make campaigns memorable.

They aren’t important currently, but they will be later and will be listed at that point.

3.2 Property Abilities

This is the abilities that properties have within the game

3.1a - Build

This ability allows properties to build units of a certain type or group of types depending on the building. The building will place the unit in wait on top of the property when built, and units can’t be built if there is another unit sitting on top of the property. Units usually cost funds from the players player pool of Gold.

3.2a - Fire

Firing allows an invention to fire a non-lethal danaging shot on an unsuspecting enemy unit. Firing can also be automatic, and will occur at the start of a turn.

4.0 Commanding Officers

This sheet will go over the abilities and attributes associated with Commanding Officers, rather than talking about the commanding officers themselves. That topic is so broad, it’ll probably warrant its own sheet.

Each Commanding Officer has a Morale Bar, which is the amount of damage output is taken by a Commanding Officer before they are allowed to use a super powered turn. The amount of charge varies depending on the Commanding Officer.

AW2

Each star is 9000G, and increased by 20% for each use. After 10 uses, each star is then reduced to 18000G (200%) permanently.

AWDS

Same as AW2, except the value is determined by star values, which vary depending on the type of unit

Light Units = 0.4
Medium Units = 0.6
Heavy Units = 0.8
Armored Units = 1.0
Heavy Armored Units = 1.2

AWDoR

Destroyed units gained experience, which ranked up units and also allowed them to fill up the Commanding Officer bar. Kills from a CO Unit netted double the amount than kills from units within the zone. 10 kills gave a free power (or 5 if using just a CO Unit)

CWT

This game will use a hybrid of the AW2 and AWDS systems for charging. AW2 outside the CO Zone, and AWDS within the CO Zone. Unit Ranking is the only thing determined by kills, and units can’t rank above the CO Unit Rank

4.0a - Daily Abilities (D2D)

These abilities occur daily, and is usually a list of abilities that a Commander has that slightly differentiates them from their counterparts

4.0b - Commanding Officer Zone (COZ)

These abilities also occur daily, but only within the Commanding Officer Zone. Any ability listed in this slot will stack with the daily ability. Commanding Officer Zones are only available when loading in a Commanding Officer Unit.

Commanding Officer Zone in CWT has a default range of 2x2 diamond tiles. The zone can be grown by charging the Commanding Officer Power (COP) and Commanding Officer Super Power (SCOP) Morale bar to full without using the power. A unit gets +1 zone when passing the COP mark and +2 zone for filling up the bar to maximum.

4.0c - Commanding Officer Power (COP)

This ability is triggered by the player, and gives a powered up turn of stats that stacks onto the Daily Ability and Commanding Officer Zone.

4.0d - Super Commanding Officer Power (SCOP)

This ability is triggered by the player, and gives a powered up turn of stats that stacks onto the Daily Ability and Commanding Officer Zone. This power is usually stronger than the Commanding Officer Power

4.0e - Commanding Officer Flash Power (COFP)

This ability is triggered by the player. Extends the CO Zone to cover the entire map for 1 day. This actually occurs when your CO is loaded into a Leader Unit. (Previous cost: one rank to perform)

4.0f - Commanding Officer Merge Power (COMP)

By filling up both Commanding Officers Morale Bars to each have their Power, the user can perform a Commanding Officer Merge power, which combines the Commanding Officer Stats of both Commanders D2D and Powers for one turn, and forces a commander switch at the end of turn.

4.0g - Commanding Officer Tag Power (COTP)

By filling up both Commanding Officers Morale Bars to full, the user can perform a Commanding Officer Tag power. This creates one turn using the first Commanders super, followed by a switch to another immediate turn using the other players power.

4.0h - Commanding Officer Switch (COS)

When playing with multiple Commanders in a team, this command allows you to switch to the other commander at the end of the turn

4.0i - Send Transfer

When commanders are playing on double front maps, they are allowed to send units from the secondary battlefield to the primary battlefield. If implemented, CWT should allow this to happen both ways.

4.0j - Delete

Units that are no longer of any use can be removed using the ‘delete’ command. This action can not be used on units that have used up their action, unless overridden by a Commanding Officer ability.

4.0k - Affinity

In AWDS, affinity boosted day-to-day luck for tag COs. In CWT, affinity will control how fast a CO bar charges in general if both of those members are in the same team.

4.0l - Yield

This forces a player to lose the match completely, triggering the loss

4.0m - End Turn

This ends the turn for the player, giving the opponent a chance to counterattack and resetting all the wait commands.

4.0n - Quit Game

Unlike yield, this lets the player quit without seeing any defeat quotes and sends them to the main menu

4.0o - Anomaly Power (AP) [Pending Review - Needs Rework]

This is a CO ability created to allow boss CO’s to be able to use a final form when in a normal game mode. The anomaly is a powered up version of a super power, but relegated only for boss CO’s to retain their true power. It is triggered when using the CO Super when your CO unit is out and either of these conditions are met:

When an enemy unit is capturing your HQ (Panic Button)

The anomaly power will then be an option which will permanently give you these effects:

Your Commanding Officer Zone permanently covers the entire map
Your Super Power will always be the Anomaly version
Losing your CO Unit for any reason will end the game in Defeat

Anomaly Power can be described as being drawn from dimensional energy, and could be based on either an element or emotion.

5.0 Menu

These go over the menu options for each screen

5.0a - Title Screen

The title screen just displays the title of the game, with a press start icon for testing.

Enter - Sends you to Main Menu

5.0b - Main Menu

The Main Menu will have items specific for the main game. This list will expand as need for more menu items becomes necessary

Versus - Starts a typical versus map (currently for 2 players and no AI)
Back - Sends a user back to the title screen

5.0c - Versus Menu

This is the place where the game happens, and where we will test out the various abilities of the game itself. For brevity, there will be nothing listed in this section, as it is pretty much covered by all the other sections and below.

To be expanded as more abilities and rules become available. Still have to list:

Map changes, if any