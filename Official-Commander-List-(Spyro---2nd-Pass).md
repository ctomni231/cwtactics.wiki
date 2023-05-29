![Custom Wars Tactics](https://i.imgur.com/dfAqrqs.png)

# CWT Commanders

***

# CWT Ruleset

* **D2D:** +10% offensive luck (all units)
* **COZ:** Default Range [0~2]
* **COP:** Default Boost (+10/+10) [+1 CO Zone when reached]
* **SCOP:** Default Boost (+10/+10) [+2 CO Zone when reached]
* **Synergy:** Only active if both Commanders are loaded into Units. Allows activation of Tag (and Merge) Powers.
* **Synergy CO Zone:** If COs are both on the field at once, each +/- 5% gives +/- 2 to all siege abilities
* **CO Swap:** Switches the active CO with the secondary CO.
* **Merge Power:** Activates both normal CO Powers at the same time. When turn ends, performs a CO Swap
* **Tag Power:** Activates active super CO power first, then swaps COs and activates secondary COs super power

* **Leader Unit:** Cost 1.5x base unit; Pocket CO Zone under unit; Can be upgraded or built only when CO Unit is on battlefield
* **CO Unit:** Cost 0.5x unit cost to load CO Unit, must load on allied property. If CO Unit is killed, morale bar is set to 0.

* **Rank Up:** Owned units rank up +1 by destroying enemy unit. Units can't rank up past owned CO Unit Rank. 
* **Pocket Zone:** Has abilities of all allied CO Units on the battlefield. If no CO Units are out, this zone does nothing.
* **Flash Token:** When CO Unit kills enemy at maximum rank, it creates a Flash Token. Flash Token is destroyed if CO Unit isn't on battlefield
* **Flash Power:** At start of turn consumes 1 Flash Token to spread CO Zone over whole map for 1 day unless CO Unit isn't on battlefield
* **Siege Flash Power:** If more than 1 Flash Token activates in one day, it gives +1 to all Siege Abilities per extra token on all owned units for one day unless CO Unit isn't on battlefield

* **Uneven Battle:** If a single CO faces Dual COs, the single CO activates a Flash token every power activation

* **Defensive Siege:** +1 defense per unit with Base 5 vision {owned units}
* **Luck Siege:** +1 luck per unit with 5+ vision {owned units}
* **Offensive Siege:** +1 attack per naval unit {owned units}

* **Seaplane Materials:** A player can build 4 Strikers per allied Aircraft Carrier on the battlefield
* **Temporary Building Materials:** A player can build one temp building per the combined total of allied APC and Gunboat units on the battlefield
* **Leader Unit Materials:** A player can upgrade or build one leader unit per the combined total of CO Unit Ranks and Labs on the battlefield

* **Sphere of Influence:** Owning a Temporary Building causes all allied buildings to emit a Pocket CO Zone of 0 range
* **Sphere of Influence Improvement:** Each extra Temporary building owned adds +1 Pocket CO Zone to all allied buildings
* **CO Leader Unit Bonus:** Putting a CO in a Leader Unit gives +2 to all Siege Abilities (+2 attack, +2 defense, and +2 luck) and makes HQ count as a temporary building
* **CO Leader Unit Rank Bonus:** +1 all Siege Abilities for each CO Leader Unit Rank (+1 attack, +1 defense, and +1 luck)

* **Communication Towers:** Gives +2 to all Siege Abilities (+2 attack, +2 defense, and +2 luck), counts as temporary building
* **Radars:** Base 5 vision, gives +1 vision to all owned units and all owned properties on battlefield, counts as temporary building
* **Labs:** +1 CO Leader Unit build slot, counts as temporary building
* **Empty Silos:** Can be upgraded to Labs from APC

## Keywords

* **Direct:** (1~1 range) Can move and fire in same turn
* **Indirect:** (1~1+ range) Can only move or fire in a turn, not both
* **Ballistic:** (1~1+ range) Can move and fire in same turn
* **Hidden:** Enemy must be adjacent to see or attack this unit
* **Immunity:** Causes that weather type to have +10% more chance to happen in any setting but is 15% in random weather. 
* **Penalty:** Stacks these weather effects onto the D2D
* **Damage:** Unit's damage from damage table. 

### Ranking (Normal)

* Guard (I): (+5/+0)
* Elite (II): (+10/+0)
* Veteran (V): (+20/+20)
* Ace (A): (+30/+30) Pocket CO Zone {Boss Commanders Only}

Unit Types - Direct Land

    INFT = Infantry
    MECH = Mech
    BIKE = Bike
    RECN = Recon
    FTNK = Flame Tank
    AAIR = Anti-Air
    APCR = APC Rig
    TANK = Tank
    MDTK = Medium Tank
    NTNK = Neotank
    WTNK = Mega Wartank
    TYDR = Tank Destroyer
    APCR = APC Rig
    OOZM = Oozium
   

Unit Types - Indirect Land
    
    ATNK = Anti-Tank
    ARTY = Artillery
    RCKT = Rockets
    MISS = Missiles
    PRNR = Piperunner
  

Unit Types - Air

    TCTR = Transport-Helicopter
    BCTR = Battle-Helicopter
    FGTR = Jet Fighter
    BMBR = Bomber
    STLH = Stealth
    SEAP = Seaplane
    DUST = Duster

Unit Types - Sea

    BSHP = Battleship
    CRUS = Cruiser
    SUBM = Submarine
    LNDR = Lander
    BKBT = Black Patrol-Boat
    ACAR = Aircraft-Carrier
    GNBT = Gunboat
    DSYR = Battle Cruiser

Terrain Types

    PLIN = Plain
    FRST = Forest
    MNTN = Mountain
    RIVR = River
    ROAD = Road
    BRDG = Bridge
    REEF = Reef
    WTLD = Wasteland
    RUIN = Ruins
    SHOA = Shoals
    SEAS = Seas
    METR = Meteor
    PLSM = Plasma
    PLSP = Plasma Pipe
    PSPS = Plasma Pipeseam
    PIPE = Pipe
    PIPR = Piperail
    SWMP = Swamp
    MIST = Mist
    RSEA = Rough Seas
    FIRE = Fire
    LAVA = Meteor Lava
    SKYS = Sky
    SBRG = Suspension Bridge
    NULL = Null

Property Types

    HQTR = Headquarters
    CITY = City
    BASE = Factory
    APRT = Airport
    PORT = Seaport
    CMTR = Communication-Tower
    SILO = Missile Silo
    PLTF = Missile Silo Platform
    RDAR = Radar
    TAPT = Temporary Airport
    TSPT = Temporary Seaport
    RUBL = Rubble
    PIPS = Pipeseam
    STRH = Stronghold
    LABS = Lab
    QURY = Query
    ORIG = Oil Rig
    PSTN = Pipestation
    WALL = Wall

Unit HP | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
_Capture Pts._ (1.5) | 15 | 13 | 12 | 10 | 9 | 7 | (6) | 4 | 3 | 1
_Capture Pts._ (1.4) | 14 | 12 | 11 | 9 | 8 | (7) | 5 | 4 | 2 | 1
_Capture Pts._ (1.38) | 13 | 12 | 11 | 9 | (8) | 6 | 5 | 4 | 2 | 1
_Capture Pts._ (1.3) | 13 | 11 | 10 | 9 | (7) | 6 | 5 | 3 | 2 | 1


Zone List
0~0
Sturm

0~1
Sami
Kanbei
Sonja
Jugger

0~2
Andy
Hachi
Olaf
Grit
Colin
Sasha
Eagle
Drake
Javier
Hawke
Von Bolt

0~3
Nell
Max
Rachel
Jake
Jess
Sensei
Grimm
Kindle
Koal
Adder
Lash
Flak

# Orange Star

***

## Nell

### Statistics

* **[Hit]** Willful Students
* **[Miss]** Downtime
* **[Specialty]** High Luck

### Daily Strengths (D2D)

* **[Veteran Rank]** Always attack with max luck {owned units}
* (0-20)% Luck Range {owned units}

### Daily Weaknesses (D2D)

* None

### Commander Zone (COZ) [0~3 Range]

* [Cheat Death] Units greater than .1HP has 25% chance of remaining at .1HP, ignoring destruction {owned units}
* Enemy CO Zones also act as your Pocket Zone

### Lucky Star (COP) [3*]

* (0-60)% Luck Range {owned units}

### Lady Luck (SCOP) [6*]

* (0-100)% Luck Range {owned units}

### Leader Unit - Jinx Artillery (from Artilery)
#### Traits
* [ARTY] Movement, Move Type, Vision, and Fuel
* [ARTY] Range: {2-3} → {2-5} (gameboy wars 3 arty)
* [RCKT] Primary Damage Values {all viable units}
#### Abilities
* [Jinx] Adds negative luck to enemy equal to this units positive luck within it's attack range

### Synergy

* [Nell] Windfall [3*]

***

## Andy

### Statistics

* **[Hit]** Mechanics
* **[Miss]** Waking up Early
* **[Specialty]** Fixing & Building

### Daily Strengths (D2D)

* **[Veteran Rank]** Repairs & HP Heal give additional +1 Heal {owned units}
* **[Veteran Rank]** Free HP Repairs Cost {owned units}
* Can Repair for +1 HP on neutral and enemy properties {owned units} [civ Andy]
* Temporary Buildings +2000% build rate {owned units} [civ Andy]
* -50% HP Repairs Cost {owned units}

### Daily Weaknesses (D2D)

* None

### Commander Zone (COZ) [0~2 Range]

* +1 HP Heal {owned units}

###  Hyper Repair (COP) [3~*]

* +2 HP Heal {owned units}
* Resupply fuel/ammo {owned units} 

### Hyper Upgrade (SCOP) [6*]

* +5 HP Heal {owned units}
* (+20/+0) {owned units}
* +1 move {owned units}

### Leader Unit - Repair Tank (from APC)
#### Traits
* [APCR] Movement, Move Type, Vision, and Fuel
#### Abilities 
* +1 HP Repair Heal {owned units adjacent to this unit}
* Repair costs a flat rate of 1000 G. 

### Synergy

* [Max] Power Wrench [1*]
* [Hawke] Shaky Alliance [1*] 
* [Eagle] Air Lift [2*]

***

## Max

### Statistics

* **[Hit]** Weight Training
* **[Miss]** Studying
* **[Specialty]** Non-Soldier Direct Units

### Daily Strengths (D2D)

* **[Veteran Rank]** (+30/+0) {owned non-soldier direct units}
* **[Veteran Rank]** (-0/-10) (indirect units)
* (+20/+0) {owned non-soldier direct units}

### Daily Weaknesses (D2D)

* [-10/-0] {owned indirect units}
* -1 Range {owned Indirect Units}

### Commander Zone (COZ) [0~1 Range]

* [+30/+0] {owned Direct-vehicle units}
* (-0/-20) vs. enemy indirect units

### Max Force (COP) [3*]

* [+20/+0] {owned non-soldier direct units}
* +1 moves {owned non-soldier direct units & transport units}

### Max Blast (SCOP) [6*]

* [+50/+0] {owned non-soldier direct units}
* +2 moves {owned non-soldier direct & transport units}

### Leader Unit - Battle Tank (from MD Tank)
#### Traits
* [NTNK] Movement, Move Type, Vision, and Fuel
* [NTNK] Offensive All Damage values
* [WTNK] Defense All Damage values
#### Abilities
* None 

### Synergy

* [Max] Power Wrench [1*]
* [Grit] Big Country [2*]

***

## Sami

### Statistics

* **[Hit]** Chocolate
* **[Miss]** Cowards
* **[Specialty]** Soldiers

### Daily Strengths (D2D)

* **[Veteran Rank]** [Revival] 20% chance a Killed unit can revive at nearest allied property {Owned Soldier units}
* **[Veteran Rank]**  +(0-20)% Luck Range Vs. [Tank] Units {Owned Soldier Units} 
* +50% Capture Rate
* [+30/+0] {Owned Soldier Units}
* +1 Move {Transport Units} 
* Can move after unloading {Owned Soldier units}

### Daily Weaknesses (D2D)

* [-10/-0] {owned non-soldier direct units}

### Commander Zone (COZ) [0~2 Range]

* [+10/+10] Vs. Enemy Direct Vehicle Units {owned units} 
* Counter attacks strike before the enemy attacks {owned soldier units} 


### Double Time (COP) [3*]

* [+20/+0] {Owned Soldier Units}
* +1 Move {Owned Soldier Units}
* Terrain Movement Costs (all weather): Reduced to 1 {Owned Soldier Units}


### Victory March (SCOP) [8*]

* Set 2000% Capture Rate
* [+50/+0] {Owned Soldier Units}
* +2 Move {Owned Soldier Units}


### Leader Unit - Commando (from Infantry)
#### Traits
* [INFT] +1 to Movement, Vision, and Fuel
* [MECH] Move Type
* Primary Weapon (Satchel Charge), Direct, 3 Ammo
* [ATNK] Primary Offensive Damage {Vehicles Only}
* Secondary Weapon (Heavy Machine Gun)
* [RECN] Secondary Offensive Damage 
#### Abilities
* Primary Weapon cannot counter.
* Automatically is Hidden in Mountains & Hiding Places (Forest & Ruins)

### Synergy

* [Sonja] Girl Power [*1]
* [Eagle] Earth and Sky [*3]

***

## Hachi

### Statistics

* **[Hit]** Tea
* **[Miss]** Medicine
* **[Specialty]** Price Control & City Deployment

### Daily Strengths (D2D)

* **[Veteran Rank]** -20% Deployment Cost during Powers {owned units}
* -10% Deployment Cost {owned units}

### Daily Weaknesses (D2D)

* None

### Commander Zone (COZ) [0~1]

* Can build ground units & copters from owned cities at +10% deployment cost

###  Barter (COP) [3*]

* -20% Deployment Price {Owned units}

### Merchant Union (SCOP) [6~*]

* **[Veteran Rank]**  -30% Deployment cost for City Deployment {owned units}
* +10% Deployment Price {enemy units}
* Can build ground units at +30% Deployment Cost

### Leader Unit - Smuggler (from Recon)
#### Traits
* [TANK] Movement, Move Type, and Fuel
* [TANK] +1 to Vision
* Primary Weapon (TOW Missile), 1 Ammo, Direct
* [ARTY] Primary Offensive Damage {only vehicle targets}
* Secondary Weapon (Machine Gun)
* [RECN] Secondary Offensive Damage {all viable targets}
* [FTNK] Defensive Damage {all viable targets}
#### Abilities
* [APC] Resupply with a limit of 1 before needs to be resupplied
* Free Repair & resupply any property 

### Synergy

* [Sensei] Grizzled Vets [1*]

***

## Jake

### Statistics

* **[Hit]** Clubbin' 
* **[Miss]** Easy Listening
* **[Specialty]** Plains & Vehicles

### Daily Strengths (D2D)

* **[Veteran Rank]** +1 Max Range {owned Vehicle Indirect Units)
* [+20/+0] On Plains & Wastelands {Owned Units}
* [+10/+0] Vehicle Units {Owned units}
* +1 Terrain Star to Plains & Wastelands {owned units}
* +1 Max Range {Owned Vehicle Indirect Units}

### Daily Weaknesses (D2D)

* None

### Commander Zone (COZ) [0~3 Range]

* **[Veteran Rank]** 20% chance to cripple on plains or wastelands {enemy units}
* Counter attacks strike before the enemy attacks  {Owned Vehicle units}
* When an owned indirect hits a unit, creates a 1 [0~1] 2 HP damage explosion {enemy units}

###  Beat Down (COP) [3*]

* [+10/+0] On Plains & Wastelands {Owned Units}
* +1 Max Range {Owned Vehicle Indirect Units}

### Block Rock (SCOP) [6*]

* [+30/+0] On Plains & Wastelands {Owned Units}
* +1 Max Range {Owned Vehicle Indirect Units}
* +2 Moves {Owned Vehicle units}


### Leader Unit - Cheetah Tank (from Medium Tank)
#### Traits
* [NTNK] Movement, Move Type, Vision, and Fuel
* [MDTK] Damage Values {All Viable targets}
#### Abilites
* +1 Movement when starting on plains or wastelands
* Terrain Movement Costs (all weather): Reduced to 1

### Synergy

* [Jess] Heavy Metal [1*]
* [Rachel] Orange Crush [2*]

***

## Rachel

### Statistics

* **[Hit]** Hard Work
* **[Miss]** Excuses
* **[Specialty]** Diligence (Reducing cost/more efficient) 

### Daily Strengths (D2D)

* **[Veteran Rank]** Player used Non-Lethal Projectiles does +2 additional HP Damage. {enemy units}
* +1 Repair Rate {owned units}
* 1.5x Temp Building & Leader Unit Limit (Rounds Down) {owned units}
* -50%  Cost to Leader and CO Unit {owned units}
* Takes no luck damage from enemy units {owned units}

### Daily Weaknesses (D2D)

* None

### Commander Zone (COZ) [0~2 Range]

* **[Veteran Rank]** Enemy Targeted Non-Lethal Projectiles can't strike inside her zone
* +1 repair rate {owned units}
* (0-10)% Bad Luck Range{enemy units}

###  Lucky Strike (COP) [3~*]

* (0-40)% Luck Range {owned units}
* 1 [0~2] range 3 HP damage missile (highest unit value)

### Covering Fire (SCOP) [6~*]

* 5% luck per terrain star {owned units}
* Missile 1: 1 [0~2] range 3 HP damage missile (highest capturing soldier & soldier concentration)
* Missile 2: 1 [0~2] range 3 HP damage missile (highest unit value)
* Missile 3: 1 [0~2] range 3 HP damage missile (highest combined HP)
 
### Leader Unit - Guidance Missiles  (from Missiles)
#### Traits
* [MISS] Movement, Move Type, Vision, and Fuel
* [MISS] Primary Offensive Damage
* [MECH] Defenses 
#### Abilities
* All Enemy Air & Indirect attacks disabled inside this units attack range

### Synergy

* [Jake] Orange Crush [2*]
* [Nell] Windfall [3*]

***
# Blue Moon
***

## Olaf 

### Statistics

* **[Hit]** Warm Boots
* **[Miss]** Rain Clouds
* **[Specialty]** Snow

### Daily Strengths (D2D)

* **[Veteran Rank]** Weather during powers last 1 extra day​​
* Terrain Movement Costs (Snow): Equal to Terrain Movement Costs (Sunny) {Owned Units}
* Causes Snow to have +10% more chance to happen per day in non random weather but 15% in random weather. {Owned Units}
* +1 movement when in snow {owned units}

### Daily Weaknesses (D2D)

* Terrain Movement Costs (Rain): Equal to Terrain Movement Costs (Snow) {Owned Units}

### Commander Zone (COZ) [0~2 Range]

*  [+10/+0] in snow {owned units} (from civ olaf)
* +1 movement {owned units} (based from Civ olaf)


###  Blizzard (COP) [3*]

* Current weather is set to Snow (1 Day)
* [+0/+10] {owned units}

### Winter Fury (SCOP) [7*~]

* Current weather is set to Snow (1 Day)
* -2 HP Damage {enemy units}
* [+0/+10] {owned units}

### Leader Unit - Tundra Tank (from MD Tank)
#### Traits
* [MDTK] Movement, Move Type, Vision, and Fuel
* [MDTK] Damage Values {All Viable targets}
#### Abilities
* Hidden in Snow 

### Synergy

* [Grit] Snow Patrol [1*]

***

## Grit

### Statistics

* **[Hit]** Cats
* **[Miss]** Rats
* **[Specialty]** Indirect 

### Daily Strengths (D2D)

* **[Veteran Rank]** Indirect Units can use assist twice in a turn {Owned Indirect units}
* +1 Max Range {Owned Indirect Units}
* [+10/+0] VS enemy with higher HP {Owned Indirect Units}
* [+10/+0] Vs enemy with higher terrain stars {Owned Indirect units}


### Daily Weaknesses (D2D)

* [-20/-0] {owned non-soldier direct units}

### Commander Zone (COZ) [0~2 Range]

* -1 Min Range (minimum 1) {owned indirect units}
* HP Reduction doesn't affect damage output {owned indirect units}

### Snipe Attack (COP) [3*]

* [+30/+0] {Owned Indirect Units}
* +1 Max Range {Owned Indirect Units}

### Super Snipe (SCOP) [6*]

* [+60/+0] {Owned Indirect Units}
* +2 Max Range {Owned Indirect Units}

### Leader Unit - Siege Cannon (from Artillery)
#### Traits
* [ARTY] Move Type and Vision
* [ARTY]  -2 to Movement
* [ARTY] -20 to Fuel
* Primary Weapon (Heavy cannon), 3 Ammo
* [ARTY] Range: {2-3} → {3-10}
* [RCKT] Primary Offensive Damage
* [ARTY] Defensive Value
#### Abilities
* Does not gain Range from D2D, CoZ or Powers
* (0-5%) Luck Range per additional Range from D2D, CoZ, and Powers

### Synergy

* 

***

## Colin

### Statistics

* **[Hit]** Olaf and Grit
* **[Miss]** Nations like Black Hole
* **[Specialty]** Cheap Units


### Daily Strengths (D2D)

* **[Veteran Rank]** Increases deployment funds by 50% during powers {owned units}
* -20% Unit Price {owned units}


### Daily Weaknesses (D2D)

* [-10/-10] {Owned Units}

### Commander Zone (COZ) [0~3 Range]

* [+10/+10] {Owned Units}
* 50% Conversion of Damage to Funds {Owned Units}

### Gold Rush (COP) [2*]

* Gains 50% funds per owned property 

### (SCOP) [6*]

* (+1/+0) per 300G deployment funds

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 

***

## Sasha

### Statistics

* **[Hit]** Truffles
* **[Miss]** Pork Rinds
* **[Specialty]** Market Control

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* All Properties: +100G Income per day {owned units}

### Daily Weaknesses (D2D)

* None

### Commander Zone (COZ) [0~1 Range]

* Cannot charge morale bar. {Enemy Units}

### Market Crash (COP) [2*]

* Enemy CO Power Bars drained by 0 to 100%: (Current Funds / 50,000) x 100

### War Bonds (SCOP) [6*]

* No funding next turn {enemy player}
* Receive 0.5 of enemy funds  on activation {player}
* -20% Unit Price {owned units}

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 

***
# Green Earth


***

## Eagle

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Drake

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Jess

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Javier

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 

***

# Yellow/Gold Comet

***

## Kanbei

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Sonja

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Sensei

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Grimm

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 

***

# Black Hole 


***

## Sturm

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Faust

### Statistics

* **[Hit]** 
* **[Miss]** Ladybugs They are Scary
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Flak

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Lash

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)

* 

### Synergy

* 


***

## Adder

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Hawke

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Jugger

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Koal

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Kindle

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Von Bolt

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 

***
# 12th Battalion


***

## Will

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Brenner

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Lin

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Isabella

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 

***
# Lazurian Army


***

## Tasha

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Gage

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Forsythe

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 

***

# New Rubinelle Army

***

## Waylon

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Greyfield

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 

***

# Intelligent Defense Systems


***

## Penny

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Tabitha

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 


***

## Caulder

### Statistics

* **[Hit]** 
* **[Miss]** 
* **[Specialty]** 

* **[Veteran Rank]** 

### Daily Strengths (D2D)

* 

### Daily Weaknesses (D2D)

* 

### Commander Zone (COZ) [0~? Range]

* 

###  (COP) [?*]

* 

### (SCOP) [?*]

* 

### Leader Unit - ??? (from ???)
#### Traits
* 
#### Abilities
*

### Synergy

* 