![Custom Wars Tactics](https://i.imgur.com/dfAqrqs.png)

# CWT Terrain

## PLIN - Plain
A grass or desert tile that allows little hindered traversal for land units
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 1

## FRST - Forest
A difficult land traversal tile great for hiding land units in FOW
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 2
Hide | Ground

## MNTN - Mountain
A foot soldier traversal tile with really high defense
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 4
Vision (Soldier) | +3

## RIVR - River
A foot soldier traversal tile with really low defense
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## ROAD - Road
A easy land traversal imperative for moving all land units quickly
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## BRDG - Bridge
Allows traversal of land units over rivers
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## SBRG - Suspension Bridge
Allows traversal of land units over seas
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## REEF - Reef
A sea tile that gives boosted defense for sea units
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 2
Hide | Sea

## WTLD - Wasteland
A destroyed piece of land, minimal defensive properties
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 2

## RUIN - Ruins
A destroyed building, provides a bit of defense
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 2

## SHOA - Shoals / Beaches
A tile that allows landers to drop off and pick up land units
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## MRSH - Marsh
Shallow seas which allows lander or (all naval but sub[possibly]), hover, tread, and foot soldier movement
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## SEAS - Sea
A deep sea tile for traversal of sea and undersea units
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## PIPE - Pipe
Indestructible tile that blocks movement
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## PIPR - Piperail
Traversable terrain that allows all non-sea units to cross it
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## SWMP - Swamp
Forest terrain located within a marsh/ river tile for foot soldiers
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 2

## MIST - Mist
Forest like terrain found in seas that allow sea units to hide
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 1

## RSEA - Rough Sea
A sea with a little bit of a higher movement cost
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## LAVA - Lava
A cracked tile revealing lava which causes a permanent fire effect
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0
Vision | 0~3

## SKYS - Sky
A tile only traversable by planes
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

## NULL - Null Void
A tile that has 0 movement cost and is all black [created in AWBW]
**Name** | **Info/Value**
 ---| ---
Terrain Stars | 0

# Unit Normal Movement

**Terrain** | **INFT** | **MECH** | **TREAD** | **TIRE A** | **TIRE B** |  **AIR** | **TRANSPORT** | **SEA** | **PIPE** | **HOVER**
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
PLIN | 1 | 1 | 1 | 2 | 1 | 1 | x | X | X | 1
FRST | 1 | 1 | 2 | 3 | 3 | 1 | X | X | X | 4
MNTN | 2 | 1 | X | X | X | 1 | X | X | X | X
RIVR | 2 | 1 | X | X | X | 1 | X | X | X | 1
ROAD | 1 | 1 | 1 | 1 | 1 | 1 | X | X | X | 1
BRDG | 1 | 1 | 1 | 1 | 1 | 1 | X | X | X | 1
SBRG | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | X | 1
REEF | X | X | X | X | X | 1 | 2 | 2 | X | 3
WTLD | 1 | 1 | 2 | 3 | 3 | 1 | X | X | X | 4
RUIN | 1 | 1 | 1 | 2 | 1 | 1 | X | X | X | 3
SHOA | 1 | 1 | 1 | 1 | 1 | 1 | 1 | X | X | 1
MRSH | 1 | 1 | 1 | 1 | 1 | 1 | 1 | X | X | 1
PIPE | X | X | X | X | X | X | X | X | 1 | X
PIPR | 1 | 1 | 1 | 1 | 1 | 1 | X | X | 1 | 1
SWMP | 2 | 2 | 3 | 4 | 4 | 1 | 2 | X | X | 4
MIST | X | X | X | X | X | 1 | 1 | 1 | X | 1
RSEA | X | X | X | X | X | 1 | 2 | 2 | X | 2
LAVA | 1 | 1 | 1 | 1 | 1 | 1 | X | X | X | X
SKYS | X | X | X | X | X | 1 | X | X | X | X
NULL | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | X | 0
