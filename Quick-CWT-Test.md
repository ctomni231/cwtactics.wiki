# CWT — Mod sheet

Written by `npm run sheet:export` from `data/` (the CWT blocks): rules, weather, weapons, units and 129 commanders, 53 built for CWT.

How to read it (docs/35-mod-sheet.md):

- A plain line is the action itself: edit it and the import changes the action. The comment at its end (hidden when rendered) is its ID.
- `(engine)` lines are actions the sheet has no words for yet; editing them changes nothing.
- `[[ … ]]` lines are designs no action says yet.
- In the field tables, a value is written as it is stored: numbers, `[lists]`, formulas; nested settings as `path.to.field`.

## Rules

### CWT — Rules

| Field | Value |
|---|---|
| type | rules |
| flow.startOfTurn.next | ["selectUnit", "endTurn"] |
| flow.selectUnit.next | ["preCombat", "selectUnit", "endTurn"] |
| flow.preCombat.next | ["combat"] |
| flow.combat.next | ["applyDamage"] |
| flow.applyDamage.next | ["postCombat"] |
| flow.postCombat.next | ["selectUnit", "endTurn"] |
| flow.endTurn.next | ["startOfTurn"] |
| buckets.startOfTurn.roles | ["src", "tgt", "tile", "plr"] |
| buckets.selectUnit.roles | ["src", "tgt", "tile", "plr"] |
| buckets.preCombat.roles | ["att", "def", "src", "tgt", "tile", "plr"] |
| buckets.combat.roles | ["att", "def", "src", "tgt", "tile", "plr"] |
| buckets.applyDamage.roles | ["att", "def", "src", "tgt", "tile", "plr"] |
| buckets.postCombat.roles | ["att", "def", "src", "tgt", "tile", "plr"] |
| buckets.struck.roles | ["att", "def", "src", "tgt", "tile", "plr"] |
| buckets.endTurn.roles | ["src", "tgt", "tile", "plr"] |
| buckets.unitDestroyed.roles | ["src", "tgt", "tile", "plr"] |
| buckets.propertyCaptured.roles | ["src", "tgt", "tile", "plr"] |
| buckets.inventionDestroyed.roles | ["src", "tgt", "tile", "plr"] |
| buckets.dayStart.roles | ["src", "tgt", "tile", "plr"] |
| buckets.unitBuilt.roles | ["src", "tgt", "tile", "plr"] |
| buckets.unitMoved.roles | ["src", "tgt", "tile", "plr"] |
| buckets.move.roles | ["src", "tgt", "tile", "plr"] |
| buckets.wait.roles | ["src", "tgt", "tile", "plr"] |
| buckets.capture.roles | ["src", "tgt", "tile", "plr"] |
| buckets.load.roles | ["src", "tgt", "tile", "plr"] |
| buckets.unload.roles | ["src", "tgt", "tile", "plr"] |
| buckets.supply.roles | ["src", "tgt", "tile", "plr"] |
| buckets.join.roles | ["src", "tgt", "tile", "plr"] |
| buckets.hide.roles | ["src", "tgt", "tile", "plr"] |
| buckets.launch.roles | ["src", "tgt", "tile", "plr"] |
| buckets.buildTemp.roles | ["src", "tgt", "tile", "plr"] |
| buckets.flare.roles | ["src", "tgt", "tile", "plr"] |
| buckets.repair.roles | ["src", "tgt", "tile", "plr"] |
| buckets.explode.roles | ["src", "tgt", "tile", "plr"] |
| buckets.delete.roles | ["src", "tgt", "tile", "plr"] |
| buckets.build.roles | ["src", "tgt", "tile", "plr"] |
| buckets.power.roles | ["src", "tgt", "tile", "plr"] |
| buckets.yield.roles | ["src", "tgt", "tile", "plr"] |
| buckets.loadCO.roles | ["src", "tgt", "tile", "plr"] |
| buckets.decoy.roles | ["src", "tgt", "tile", "plr"] |
| buckets.upgrade.roles | ["src", "tgt", "tile", "plr"] |
| buckets.mine.roles | ["src", "tgt", "tile", "plr"] |
| allow.combat.tags | ["combat", "co", "weather", "terrain", "property"] |
| buttons | ["MOVE", "CANC", "WAIT", "FIRE", "CAPT", "LOAD", "UNLD", "SUPP", "JOIN", "HIDE", "LNCH", "BLDT", "FLRE", "REPR", "EXPL", "DELE", "DECY", "ELUP", "MINE", "BULD", "POWR", "ENDT", "YELD", "COUN"] |
| damage | ((({att:_BASE_DMG} * {att:=ATK} / 100 + {att:_LUCK}) * {att:=FIRE_HP} / 100 * (200 - ({def:=DEF} + {tile:=DEF} * {def:=DEF_HP} / 10)) / 100 ^^ 0) + (({att:_BASE_DMG} + {att:_LUCK}) * {att:=FIRE_HP} / 100 * {att:=ATK} / ({def:=DEF} + {tile:=DEF} * {def:=DEF_HP} / 10) ^^ 0)) / 2 \|_ |
| charge.AWDS.taken | (({def:_STAR_VALUE} > 0) * {def:_STAR_VALUE} * 100 + ({def:_STAR_VALUE} <= 0) * {def:_COST}) * {att:_DMG_DEALT} * (1 + {ZONE_CHARGE} * {def:_IN_ZONE}) / 100 \|_ |
| charge.AWDS.dealt | (({def:_STAR_VALUE} > 0) * {def:_STAR_VALUE} * 100 + ({def:_STAR_VALUE} <= 0) * {def:_COST}) * {att:_DMG_DEALT} * (1 + {ZONE_CHARGE} * {att:_IN_ZONE}) / 200 \|_ |
| charge.AW2.taken | {def:_COST} * {att:_DMG_DEALT} * (1 + {ZONE_CHARGE} * {def:_IN_ZONE}) / 100 \|_ |
| charge.AW2.dealt | {def:_COST} * {att:_DMG_DEALT} * (1 + {ZONE_CHARGE} * {att:_IN_ZONE}) / 200 \|_ |
| charge.CWT.taken | ({def:_IN_ZONE} * (({def:_STAR_VALUE} > 0) * {def:_STAR_VALUE} * 100 + ({def:_STAR_VALUE} <= 0) * {def:_COST}) + (1 - {def:_IN_ZONE}) * {def:_COST}) * {att:_DMG_DEALT} / 100 \|_ |
| charge.CWT.dealt | ({att:_IN_ZONE} * (({def:_STAR_VALUE} > 0) * {def:_STAR_VALUE} * 100 + ({def:_STAR_VALUE} <= 0) * {def:_COST}) + (1 - {att:_IN_ZONE}) * {def:_COST}) * {att:_DMG_DEALT} / 200 \|_ |
| starSize | (9000 + 1800 * {plr:_POWERS_USED}) * ({plr:_POWERS_USED} < 10) + 18000 * ({plr:_POWERS_USED} >= 10) |
| powerBoost.ATK | 10 * {tgt:_IN_ZONE} |
| powerBoost.DEF | 10 |
| coUnit.zone | [0, 2] |
| coUnit.rank | 3 |
| coUnit.boardAt | ["HQTR", "BASE", "APRT", "PORT"] |
| coUnit.cost | {src:d_COST} * {plr:=BOARDING} / 100 \|_ |
| coUnit.wholeMap | hq |
| coUnit.wholeMapRank | 4 |
| coUnit.wholeMapOwnHq | 1 |
| coUnit.materials | 0 |
| coUnit.rankMaterials | 1 |
| medallion | 1 |
| entrench | 1 |
| elite.build | 150 |
| elite.upgrade | 50 |
| elite.buildMaterial | 1 |
| elite.upgradeMaterial | 1 |
| BOARDING.value | 50 |
| BOARDING.min | 0 |
| BOARDING.max | 100 |
| defeat | ["HQ_ANY", "LABS_ALL", "UNITS_ALL", "CO_UNIT", "TURN_LIMIT", "PROPS_TO_WIN"] |
| settings.fog | 1 |
| settings.detect | 0 |
| settings.dark | 0 |
| settings.weather.CLEAR | 50 |
| settings.startFunds | 0 |
| settings.income | 1000 |
| settings.turnLimit | 0 |
| settings.propsToWin | 0 |
| settings.charge | CWT |
| settings.zoneCharge | 0 |
| settings.offensiveSiege | 0 |
| settings.defensiveSiege | 0 |
| settings.entrench | 0 |
| settings.leaders | both |
| settings.unitCap | 0 |
| settings.time | [0, 0, 0] |
| settings.powers | 1 |
| settings.ranks | 1 |
| settings.weaponChoice | auto |

#### defaults

- (engine) set -POS_LUCK 0 (A unit) <!-- CWT_luck_pos_min json -->
- set luck to 9, every day (all units), 10 priority <!-- CWT_luck_pos_max -->
- (engine) set -NEG_LUCK 0 (A unit) <!-- CWT_luck_neg_min json -->
- set bad luck to 0, every day (all units), 10 priority <!-- CWT_luck_neg_max -->
- (engine) +[0 - {tgt:=FUEL_DAILY}] fuel, every day (all units at start of turn) — if ({tgt:_OWNER} = {ACTIVE}) * ({tgt:=FUEL_DAILY} > 0) <!-- CWT_fuel_daily json -->
- (engine) set _DMG "{tgt:_DMG} * {tgt:=COUNTER_PCT} / 100" (A unit) — if {IS_COUNTER} * ({tgt:=COUNTER_PCT} != 100); target {"center":"att","expansion":"circle","radius":0,"level":"perfect"} <!-- CWT_counter_pct json -->
- (engine) set _DMG "{_DMG} __ ({def:_HP} - 1)" (A unit) — if {HIT_NONLETHAL} <!-- CWT_nonlethal json -->
- (engine) force _DEF 0 (A terrain) — if {tgt:_BURNING} > 0 <!-- CWT_fire_no_stars json -->
- (engine) +[5 * {tgt:_RANK}]% attack, every day (all units) — if {tgt:_RANK} > 0 <!-- CWT_rank_atk json -->
- (engine) +[5 * {tgt:_RANK}]% defense, every day (all units) — if {tgt:_RANK} > 0 <!-- CWT_rank_def json -->
- (engine) set _OUTER_POCKET 0 (A unit) — if ({tgt:_RANK} >= 3) * (1 - {tgt:#CO_UNIT}) <!-- CWT_rank_pocket json -->
- (engine) add _OUTER_POCKET "{READY_POWERS}" (A unit) — if {tgt:#CO_UNIT} * ({READY_POWERS} > 0) <!-- CWT_pocket_ready json -->
- (engine) add _OUTER_POCKET 1 (A unit) — if {tgt:#CO_UNIT} * ({POWER_COUNT} = 1) * ({READY_POWERS} > 0) <!-- CWT_pocket_single json -->

## Weather

### ACID — Acid Rain

| Field | Value |
|---|---|
| type | weather |
| tags | ["ACID", "weather"] |
| text.name | Acid Rain |

#### light

- (engine) set _FOG "({d_FOG} < 2) * 2 + ({d_FOG} >= 2) * (3 ^^ {d_FOG})" (A player) <!-- ACID_fog_light json -->
- -1 vision, every day (all units) <!-- ACID_vision -->
- (engine) action (A unit) <!-- ACID_lethal json -->

#### heavy

- (engine) set _FOG "({d_FOG} < 2) * 4 + ({d_FOG} >= 2) * (5 ^^ {d_FOG})" (A player) <!-- ACID_fog_heavy json -->
- set vision to 1, every day (all units) <!-- ACID_vision_1 -->
- (engine) add _COST[@TIR] 1 (A terrain) — if {tgt:#@NATURE} <!-- ACID_cost_TIR json -->
- (engine) add _COST[@BIK] 1 (A terrain) — if {tgt:#@NATURE} <!-- ACID_cost_BIK json -->
- (engine) add _COST[@THR] 1 (A terrain) — if {tgt:#@NATURE} <!-- ACID_cost_THR json -->
- (engine) action (A unit) <!-- ACID_lethal_heavy json -->

#### immune

- (engine) set _FOG "({d_FOG} < 2) * 2 + ({d_FOG} >= 2) * (3 ^^ {d_FOG})" (A player) <!-- ACID_fog_immune json -->

### CLEAR — Clear

| Field | Value |
|---|---|
| type | weather |
| tags | ["CLEAR", "weather"] |
| text.name | Clear |

#### light


#### heavy


#### immune


### HEAT — Heatwave

| Field | Value |
|---|---|
| type | weather |
| tags | ["HEAT", "weather"] |
| text.name | Heatwave |

#### light

- (engine) add %REPAIR -50 (A property) <!-- HEAT_repair json -->

#### heavy

- (engine) add %REPAIR -50 (A property) <!-- HEAT_repair_heavy json -->
- (engine) -20% defense, every day (all units) — if {tile:=DEF} < 2 <!-- HEAT_low_cover_def json -->

#### immune


### QUAK — Earthquake

| Field | Value |
|---|---|
| type | weather |
| tags | ["QUAK", "weather"] |
| text.name | Earthquake |

#### light

- (engine) action (A property) <!-- QUAK_no_income_build json -->

#### heavy

- (engine) action (A property) <!-- QUAK_no_income_build_heavy json -->

#### immune


### RAIN — Rain

| Field | Value |
|---|---|
| type | weather |
| tags | ["RAIN", "weather"] |
| text.name | Rain |

#### light

- (engine) set _FOG "({d_FOG} < 2) * 2 + ({d_FOG} >= 2) * (3 ^^ {d_FOG})" (A player) <!-- RAIN_fog_light json -->
- -1 vision, every day (all units) <!-- RAIN_vision -->

#### heavy

- (engine) set _FOG "({d_FOG} < 2) * 4 + ({d_FOG} >= 2) * (5 ^^ {d_FOG})" (A player) <!-- RAIN_fog_heavy json -->
- set vision to 1, every day (all units) <!-- RAIN_vision_1 -->
- (engine) add _COST[@TIR] 1 (A terrain) — if {tgt:#@NATURE} <!-- RAIN_cost_TIR json -->
- (engine) add _COST[@BIK] 1 (A terrain) — if {tgt:#@NATURE} <!-- RAIN_cost_BIK json -->
- (engine) add _COST[@THR] 1 (A terrain) — if {tgt:#@NATURE} <!-- RAIN_cost_THR json -->

#### immune

- (engine) set _FOG "({d_FOG} < 2) * 2 + ({d_FOG} >= 2) * (3 ^^ {d_FOG})" (A player) <!-- RAIN_fog_immune json -->

### SAND — Sandstorm

| Field | Value |
|---|---|
| type | weather |
| tags | ["SAND", "weather"] |
| text.name | Sandstorm |

#### light

- -1 range, every day (all @IND units) <!-- SAND_range -->

#### heavy

- -1 range, every day (all @IND units) <!-- SAND_range_heavy -->
- -30% attack, every day (all units) <!-- SAND_atk -->

#### immune


### SNOW — Snow

| Field | Value |
|---|---|
| type | weather |
| tags | ["SNOW", "weather"] |
| text.name | Snow |

#### light

- (engine) add %FUEL 100 (A unit) <!-- SNOW_fuel_x2 json -->
- -1 movement, every day (all units) <!-- SNOW_move_minus1 -->

#### heavy

- (engine) add _COST[@INF] 1 (A terrain) — if {tgt:#@NATURE} <!-- SNOW_cost_nature_INF json -->
- (engine) add _COST[@THR] 1 (A terrain) — if {tgt:#@NATURE} <!-- SNOW_cost_nature_THR json -->
- (engine) add _COST[@TIR] 1 (A terrain) — if {tgt:#@NATURE} <!-- SNOW_cost_nature_TIR json -->
- (engine) add _COST[@BIK] 1 (A terrain) — if {tgt:#@NATURE} <!-- SNOW_cost_nature_BIK json -->
- (engine) add _COST[@PIP] 1 (A terrain) — if {tgt:#@NATURE} <!-- SNOW_cost_nature_PIP json -->
- (engine) add _COST[@HVR] 1 (A terrain) — if {tgt:#@NATURE} <!-- SNOW_cost_nature_HVR json -->
- (engine) add _COST[@OOZ] 1 (A terrain) — if {tgt:#@NATURE} <!-- SNOW_cost_nature_OOZ json -->
- (engine) add _COST[@ARL] 1 (A terrain) <!-- SNOW_cost_air_sea_ARL json -->
- (engine) add _COST[@ARM] 1 (A terrain) <!-- SNOW_cost_air_sea_ARM json -->
- (engine) add _COST[@ARH] 1 (A terrain) <!-- SNOW_cost_air_sea_ARH json -->
- (engine) add _COST[@SEA] 1 (A terrain) <!-- SNOW_cost_air_sea_SEA json -->
- (engine) add _COST[@LDR] 1 (A terrain) <!-- SNOW_cost_air_sea_LDR json -->

#### immune


### STRM — Thunderstorm

| Field | Value |
|---|---|
| type | weather |
| tags | ["STRM", "weather"] |
| text.name | Thunderstorm |

#### light

- (engine) set _FOG "({d_FOG} < 2) * 2 + ({d_FOG} >= 2) * (3 ^^ {d_FOG})" (A player) <!-- STRM_fog_light json -->
- -1 vision, every day (all units) <!-- STRM_vision -->
- -3 HP damage, every day (all units at start of turn) <!-- STRM_lightning -->

#### heavy

- (engine) set _FOG "({d_FOG} < 2) * 4 + ({d_FOG} >= 2) * (5 ^^ {d_FOG})" (A player) <!-- STRM_fog_heavy json -->
- set vision to 1, every day (all units) <!-- STRM_vision_1 -->
- (engine) add _COST[@TIR] 1 (A terrain) — if {tgt:#@NATURE} <!-- STRM_cost_TIR json -->
- (engine) add _COST[@BIK] 1 (A terrain) — if {tgt:#@NATURE} <!-- STRM_cost_BIK json -->
- (engine) add _COST[@THR] 1 (A terrain) — if {tgt:#@NATURE} <!-- STRM_cost_THR json -->
- -3 HP damage, every day (all units at start of turn) <!-- STRM_heavy_lightning -->

#### immune

- (engine) set _FOG "({d_FOG} < 2) * 2 + ({d_FOG} >= 2) * (3 ^^ {d_FOG})" (A player) <!-- STRM_fog_immune json -->

### WIND — Windstorm

| Field | Value |
|---|---|
| type | weather |
| tags | ["WIND", "weather"] |
| text.name | Windstorm |

#### light

- +1 movement, every day (all @GRD units) <!-- WIND_move_ground -->
- +1 movement, every day (all @WTR units) <!-- WIND_move_naval -->

#### heavy

- +1 movement, every day (all @GRD units) <!-- WIND_move_ground_heavy -->
- +2 movement, every day (all @WTR units) <!-- WIND_move_naval_heavy -->
- -20% defense, every day (all @SKY units) <!-- WIND_air_def -->

#### immune


## Weapons

### AAMS — Air-to-Air Missiles

| Field | Value |
|---|---|
| type | weapon |
| tags | ["AAMS"] |
| counters | 1 |
| splash | null |
| text.name | Air-to-Air Missiles |

### BOMB — Bombs

| Field | Value |
|---|---|
| type | weapon |
| tags | ["BOMB"] |
| counters | 1 |
| splash | null |
| text.name | Bombs |

### BZKA — Bazooka

| Field | Value |
|---|---|
| type | weapon |
| tags | ["BZKA"] |
| counters | 1 |
| splash | null |
| text.name | Bazooka |

### CANN — Cannon

| Field | Value |
|---|---|
| type | weapon |
| tags | ["CANN"] |
| counters | 1 |
| splash | null |
| text.name | Cannon |

### FLAK — Flak

| Field | Value |
|---|---|
| type | weapon |
| tags | ["FLAK"] |
| counters | 1 |
| splash | null |
| text.name | Flak |

### MGUN — Machine Gun

| Field | Value |
|---|---|
| type | weapon |
| tags | ["MGUN"] |
| counters | 1 |
| splash | null |
| text.name | Machine Gun |

### MISL — Missiles

| Field | Value |
|---|---|
| type | weapon |
| tags | ["MISL"] |
| counters | 1 |
| splash | null |
| text.name | Missiles |

### MRTR — Mortar

| Field | Value |
|---|---|
| type | weapon |
| tags | ["MRTR"] |
| counters | 0 |
| splash | null |
| text.name | Mortar |

### NPLM — Napalm

| Field | Value |
|---|---|
| type | weapon |
| tags | ["NPLM"] |
| counters | 1 |
| splash | null |
| text.name | Napalm |

### PIPC — Pipe Cannon

| Field | Value |
|---|---|
| type | weapon |
| tags | ["PIPC"] |
| counters | 1 |
| splash | null |
| text.name | Pipe Cannon |

### ROKT — Rockets

| Field | Value |
|---|---|
| type | weapon |
| tags | ["ROKT"] |
| counters | 1 |
| splash | null |
| text.name | Rockets |

### TORP — Torpedo

| Field | Value |
|---|---|
| type | weapon |
| tags | ["TORP"] |
| counters | 1 |
| splash | null |
| text.name | Torpedo |

### VLCN — Vulcan

| Field | Value |
|---|---|
| type | weapon |
| tags | ["VLCN"] |
| counters | 1 |
| splash | null |
| text.name | Vulcan |

## Units

### AAIR — Anti-Air

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["AAIR", "@GRD", "@DIR", "@THR", "@VEH"] |
| HP | 100 |
| STAR_VALUE | 50 |
| MATERIAL | 0 |
| build.COST | 8000 |
| build.at | @GRD |
| MOVE | 6 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 60 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Anti-Air |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| VLCN | D | [-1, 1] | [15, 60] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 105 |
| MECH | 100 |
| BIKE | 100 |
| AAIR | 45 |
| TANK | 30 |
| ARTY | 45 |
| BCTR | 105 |
| MDTK | 20 |
| NTNK | 10 |
| WTNK | 5 |
| RCKT | 55 |
| BMBR | 75 |
| DUST | 85 |
| RECN | 60 |
| FTNK | 50 |
| ATNK | 30 |
| MISS | 55 |
| PRNR | 30 |
| FGTR | 65 |
| STLH | 75 |
| BKBM | 120 |
| SEAP | 85 |
| APCR | 50 |
| TCTR | 105 |
| OOZM | 30 |

### ACAR — Carrier

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BSHP |
| tags | ["ACAR", "@WTR", "@IND", "@SEA", "@SHP", "@CAR", "@TRN"] |
| HP | 100 |
| STAR_VALUE | 110 |
| MATERIAL | 4 |
| build.COST | 22000 |
| build.at | @WTR |
| MOVE | 5 |
| VISION | [-1, 4] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 1 |
| CAPACITY | 2 |
| cargo | ["@SKY"] |
| abilities | ["TRAN", "CREP"] |
| text.name | Carrier |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| AAMS | I | [3, 8] | [40, 60] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| BCTR | 120 |
| BMBR | 100 |
| DUST | 120 |
| FGTR | 100 |
| STLH | 100 |
| BKBM | 120 |
| SEAP | 120 |
| TCTR | 120 |

### ACRT — Artillerycraft

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | RCKT |
| tags | ["ACRT", "@GRD", "@IND", "@HVR", "@VEH", "@FLT"] |
| HP | 100 |
| STAR_VALUE | 60 |
| MATERIAL | 0 |
| build.COST | 10000 |
| build.at | @GRD |
| MOVE | 4 |
| VISION | [-1, 4] |
| VISION_TYPE | 0 |
| FUEL | 70 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Artillerycraft |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| CANN | I | [3, 4] | [10, 35] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 95 |
| MECH | 90 |
| TANK | 75 |
| MDTK | 50 |
| RECN | 85 |
| AAIR | 80 |
| MISS | 85 |
| ARTY | 80 |
| RCKT | 85 |
| APCR | 75 |
| LNDR | 55 |
| CRUS | 50 |
| SUBM | 50 |
| BSHP | 40 |
| NTNK | 45 |
| MTNK | 20 |
| PRNR | 75 |
| BKBT | 55 |
| ACAR | 45 |
| BCRT | 85 |
| ACRT | 85 |
| SRNR | 75 |
| DSYR | 50 |
| OOZM | 10 |

#### damage.defbase

| Target | 1 | 2 |
|---|---|---|
| INFT | 25 |  |
| MECH | 65 | 35 |
| BIKE | 35 |  |
| TANK | 65 | 35 |
| MDTK | 95 | 45 |
| NTNK | 125 | 65 |
| RECN | 35 |  |
| AAIR | 55 |  |
| ARTY | 80 |  |
| RCKT | 85 |  |
| PRNR | 85 |  |
| CRUS | 65 |  |
| BSHP | 95 |  |
| DSYR | 95 |  |
| BCTR | 65 | 35 |
| BMBR | 105 |  |
| STLH | 85 |  |
| GNBT | -1 | 35 |

### APCR — APC

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["APCR", "@GRD", "@THR", "@VEH", "@TRN"] |
| HP | 100 |
| STAR_VALUE | 40 |
| MATERIAL | 1 |
| build.COST | 5000 |
| build.at | @GRD |
| MOVE | 6 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 70 |
| FUEL_DAILY | 0 |
| CAPACITY | 1 |
| cargo | ["INFT", "MECH"] |
| weapons | [] |
| abilities | ["SUPP", "TRAN", "BLDT"] |
| text.name | APC |

### ARTY — Artillery

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | RCKT |
| tags | ["ARTY", "@GRD", "@IND", "@THR", "@VEH"] |
| HP | 100 |
| STAR_VALUE | 50 |
| MATERIAL | 0 |
| build.COST | 6000 |
| build.at | @GRD |
| MOVE | 5 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 50 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Artillery |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| CANN | I | [2, 3] | [10, 35] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 90 |
| MECH | 85 |
| BIKE | 85 |
| AAIR | 75 |
| TANK | 70 |
| ARTY | 75 |
| MDTK | 60 |
| NTNK | 45 |
| WTNK | 30 |
| RCKT | 80 |
| RECN | 80 |
| FTNK | 75 |
| ATNK | 55 |
| MISS | 80 |
| PRNR | 70 |
| GNBT | 90 |
| SUBM | 60 |
| CRUS | 65 |
| ACAR | 45 |
| DSYR | 40 |
| BSHP | 30 |
| APCR | 75 |
| BKBT | 90 |
| LNDR | 55 |
| OOZM | 5 |

### ATNK — Anti-Tank

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | RCKT |
| tags | ["ATNK", "@GRD", "@IND", "@BIK", "@VEH"] |
| HP | 100 |
| STAR_VALUE | 60 |
| MATERIAL | 0 |
| build.COST | 11000 |
| build.at | @GRD |
| MOVE | 4 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 50 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Anti-Tank |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| FLAK | I | [1, 3] | [15, 40] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 75 |
| MECH | 65 |
| BIKE | 65 |
| AAIR | 75 |
| TANK | 75 |
| ARTY | 65 |
| BCTR | 45 |
| MDTK | 65 |
| NTNK | 55 |
| WTNK | 45 |
| RCKT | 70 |
| RECN | 80 |
| FTNK | 80 |
| ATNK | 45 |
| MISS | 70 |
| PRNR | 75 |
| APCR | 65 |
| TCTR | 55 |
| OOZM | 5 |

### BCRT — Battlecraft

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["BCRT", "@GRD", "@DIR", "@HVR", "@VEH", "@FLT"] |
| HP | 100 |
| STAR_VALUE | 60 |
| MATERIAL | 0 |
| build.COST | 10000 |
| build.at | @GRD |
| MOVE | 5 |
| VISION | [-1, 3] |
| VISION_TYPE | 0 |
| FUEL | 70 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Battlecraft |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| CANN | D | [-1, 1] | [10, 35] | 9 |
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 85 |
| MECH | -1 | 75 |
| TANK | 95 | 6 |
| MDTK | 75 | 1 |
| RECN | 95 | 35 |
| AAIR | 95 | 5 |
| MISS | 80 | 25 |
| ARTY | 80 | 35 |
| RCKT | 80 | 45 |
| APCR | 95 | 35 |
| LNDR | 50 |  |
| CRUS | 35 |  |
| SUBM | 35 |  |
| BSHP | 15 |  |
| TCTR | -1 | 35 |
| BCTR | -1 | 8 |
| NTNK | 55 | 1 |
| MTNK | 30 | 1 |
| PRNR | 70 | 6 |
| BKBT | 50 |  |
| ACAR | 15 |  |
| BCRT | 95 | 35 |
| ACRT | 95 | 35 |
| SRNR | 95 |  |
| DSYR | 35 |  |
| OOZM | 30 | 20 |

#### damage.defbase

| Target | 1 | 2 |
|---|---|---|
| INFT | 25 |  |
| MECH | 65 | 35 |
| BIKE | 35 |  |
| TANK | 65 | 35 |
| MDTK | 95 | 45 |
| NTNK | 125 | 65 |
| RECN | 35 |  |
| AAIR | 55 |  |
| ARTY | 80 |  |
| RCKT | 85 |  |
| PRNR | 85 |  |
| CRUS | 65 |  |
| BSHP | 95 |  |
| DSYR | 95 |  |
| BCTR | 65 | 35 |
| BMBR | 105 |  |
| STLH | 85 |  |
| GNBT | -1 | 35 |

### BCTR — B-Copter

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["BCTR", "@SKY", "@DIR", "@ARL", "@CTR"] |
| HP | 100 |
| STAR_VALUE | 60 |
| MATERIAL | 0 |
| build.COST | 9000 |
| build.at | @SKY |
| MOVE | 6 |
| VISION | [-1, 3] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 2 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | B-Copter |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| ROKT | D | [-1, 1] | [10, 35] | 6 |
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 75 |
| MECH | -1 | 65 |
| BIKE | -1 | 65 |
| AAIR | 25 | 8 |
| TANK | 70 | 8 |
| ARTY | 65 | 25 |
| BCTR | -1 | 65 |
| MDTK | 55 | 5 |
| NTNK | 35 | 1 |
| WTNK | 25 | 1 |
| RCKT | 75 | 35 |
| RECN | 75 | 35 |
| FTNK | 75 | 30 |
| ATNK | 20 | 1 |
| MISS | 75 | 35 |
| PRNR | 70 | 8 |
| GNBT | 85 |  |
| SUBM | 25 |  |
| CRUS | 55 |  |
| ACAR | 25 |  |
| DSYR | 25 |  |
| BSHP | 25 |  |
| APCR | 70 | 30 |
| TCTR | -1 | 85 |
| BKBT | 85 |  |
| LNDR | 25 |  |
| OOZM | 25 | 20 |

### BIKE — Bike

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | INFT |
| tags | ["BIKE", "@GRD", "@DIR", "@BIK", "@SLR", "@VEH"] |
| HP | 100 |
| STAR_VALUE | 20 |
| MATERIAL | 0 |
| build.COST | 2500 |
| build.at | @GRD |
| MOVE | 5 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 70 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | ["CAPT"] |
| text.name | Bike |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 65 |
| MECH | 55 |
| BIKE | 55 |
| AAIR | 8 |
| TANK | 8 |
| ARTY | 25 |
| BCTR | 12 |
| MDTK | 5 |
| NTNK | 1 |
| WTNK | 1 |
| RCKT | 35 |
| RECN | 18 |
| FTNK | 15 |
| ATNK | 35 |
| MISS | 35 |
| PRNR | 8 |
| APCR | 30 |
| TCTR | 35 |
| OOZM | 20 |

### BKBM — Black Bomb

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["BKBM", "@SKY", "@DIR", "@ARM", "@NUK"] |
| HP | 100 |
| STAR_VALUE | 30 |
| MATERIAL | 0 |
| build.COST | 25000 |
| build.at | @SKY |
| MOVE | 9 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 45 |
| FUEL_DAILY | 5 |
| CAPACITY | 0 |
| cargo | [] |
| weapons | [] |
| abilities | ["EXPL"] |
| text.name | Black Bomb |

### BKBT — Black Boat

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BSHP |
| tags | ["BKBT", "@WTR", "@LDR", "@TRN"] |
| HP | 100 |
| STAR_VALUE | 50 |
| MATERIAL | 1 |
| build.COST | 7500 |
| build.at | @WTR |
| MOVE | 7 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 60 |
| FUEL_DAILY | 1 |
| CAPACITY | 2 |
| cargo | ["INFT", "MECH"] |
| weapons | [] |
| abilities | ["TRAN", "REPR", "BLDT"] |
| text.name | Black Boat |

### BMBR — Bomber

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["BMBR", "@SKY", "@DIR", "@ARH", "@PLN"] |
| HP | 100 |
| STAR_VALUE | 90 |
| MATERIAL | 0 |
| build.COST | 20000 |
| build.at | @SKY |
| MOVE | 7 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 5 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Bomber |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| BOMB | D | [-1, 1] | [10, 35] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 115 |
| MECH | 110 |
| BIKE | 110 |
| AAIR | 95 |
| TANK | 105 |
| ARTY | 105 |
| MDTK | 95 |
| NTNK | 85 |
| WTNK | 60 |
| RCKT | 105 |
| RECN | 105 |
| FTNK | 105 |
| ATNK | 80 |
| MISS | 105 |
| PRNR | 105 |
| GNBT | 120 |
| SUBM | 95 |
| CRUS | 85 |
| ACAR | 65 |
| DSYR | 85 |
| BSHP | 75 |
| APCR | 105 |
| BKBT | 120 |
| LNDR | 95 |
| OOZM | 35 |

### BSHP — Battleship

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BSHP |
| tags | ["BSHP", "@WTR", "@IND", "@SEA", "@SHP"] |
| HP | 100 |
| STAR_VALUE | 110 |
| MATERIAL | 0 |
| build.COST | 25000 |
| build.at | @WTR |
| MOVE | 5 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 1 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Battleship |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| CANN | I | [2, 6] | [10, 35] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 95 |
| MECH | 90 |
| BIKE | 90 |
| AAIR | 85 |
| TANK | 85 |
| ARTY | 80 |
| MDTK | 70 |
| NTNK | 55 |
| WTNK | 40 |
| RCKT | 85 |
| RECN | 90 |
| FTNK | 90 |
| ATNK | 65 |
| MISS | 85 |
| PRNR | 85 |
| GNBT | 105 |
| SUBM | 95 |
| CRUS | 95 |
| ACAR | 60 |
| DSYR | 60 |
| BSHP | 50 |
| APCR | 80 |
| BKBT | 105 |
| LNDR | 95 |
| OOZM | 20 |

### CRUS — Cruiser

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BSHP |
| tags | ["CRUS", "@WTR", "@DIR", "@SEA", "@SHP", "@CAR", "@TRN"] |
| HP | 100 |
| STAR_VALUE | 80 |
| MATERIAL | 0 |
| build.COST | 14000 |
| build.at | @WTR |
| MOVE | 6 |
| VISION | [-1, 3] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 1 |
| CAPACITY | 2 |
| cargo | ["@CTR"] |
| abilities | ["TRAN", "CSUP"] |
| text.name | Cruiser |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| TORP | D | [-1, 1] | [5, 20] | 9 |
| VLCN | D | [-1, 1] | [40, 60] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| BCTR | -1 | 105 |
| BMBR | -1 | 95 |
| DUST | -1 | 95 |
| FGTR | -1 | 85 |
| STLH | -1 | 95 |
| BKBM | -1 | 120 |
| SEAP | -1 | 95 |
| GNBT | 85 |  |
| SUBM | 95 |  |
| CRUS | 35 |  |
| ACAR | 35 |  |
| DSYR | 35 |  |
| BSHP | 35 |  |
| TCTR | -1 | 105 |
| BKBT | 85 |  |
| LNDR | 40 |  |

### DSYR — Destroyer

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BSHP |
| tags | ["DSYR", "@WTR", "@IND", "@SEA", "@SHP", "@BAL"] |
| HP | 100 |
| STAR_VALUE | 90 |
| MATERIAL | 0 |
| build.COST | 20000 |
| build.at | @WTR |
| MOVE | 6 |
| VISION | [-1, 3] |
| VISION_TYPE | 0 |
| FUEL | 80 |
| FUEL_DAILY | 1 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Destroyer |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| FLAK | I | [3, 5] | [10, 60] | 3 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 75 |
| MECH | 70 |
| BIKE | 70 |
| AAIR | 65 |
| TANK | 65 |
| ARTY | 70 |
| BCTR | 75 |
| MDTK | 50 |
| NTNK | 40 |
| WTNK | 30 |
| RCKT | 75 |
| DUST | 75 |
| RECN | 70 |
| FTNK | 70 |
| ATNK | 55 |
| MISS | 75 |
| PRNR | 65 |
| BKBM | 105 |
| SEAP | 65 |
| GNBT | 40 |
| SUBM | 30 |
| CRUS | 30 |
| ACAR | 20 |
| DSYR | 20 |
| BSHP | 10 |
| APCR | 70 |
| TCTR | 75 |
| BKBT | 40 |
| LNDR | 35 |
| OOZM | 5 |

### DUST — Duster

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["DUST", "@SKY", "@DIR", "@ARM", "@PLN"] |
| HP | 100 |
| STAR_VALUE | 70 |
| MATERIAL | 0 |
| build.COST | 13000 |
| build.at | @SKY |
| MOVE | 7 |
| VISION | [-1, 5] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 5 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Duster |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| MGUN | D | [-1, 1] | [15, 60] | 9 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 55 |
| MECH | 45 |
| BIKE | 45 |
| AAIR | 10 |
| TANK | 10 |
| ARTY | 15 |
| BCTR | 75 |
| MDTK | 5 |
| NTNK | 1 |
| WTNK | 1 |
| RCKT | 20 |
| DUST | 55 |
| RECN | 20 |
| FTNK | 15 |
| ATNK | 5 |
| MISS | 20 |
| PRNR | 10 |
| BKBM | 105 |
| SEAP | 45 |
| APCR | 20 |
| TCTR | 90 |
| OOZM | 20 |

### FGTR — Fighter

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["FGTR", "@SKY", "@DIR", "@ARH", "@PLN"] |
| HP | 100 |
| STAR_VALUE | 90 |
| MATERIAL | 0 |
| build.COST | 18000 |
| build.at | @SKY |
| MOVE | 9 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 5 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Fighter |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| AAMS | D | [-1, 1] | [40, 65] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| BCTR | 120 |
| BMBR | 100 |
| DUST | 120 |
| FGTR | 55 |
| STLH | 85 |
| BKBM | 120 |
| SEAP | 100 |
| TCTR | 120 |

### FTNK — Flame Tank

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["FTNK", "@GRD", "@DIR", "@THR", "@VEH", "@RCN"] |
| HP | 100 |
| STAR_VALUE | 50 |
| MATERIAL | 0 |
| build.COST | 5000 |
| build.at | @GRD |
| MOVE | 5 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 60 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Flame Tank |

#### weapons

| id | type | RANGE | LEVELS | AMMO | button |
|---|---|---|---|---|---|
| MRTR | I | [0, 5] | [5, 100] | 3 | FLRE |
| NPLM | D | [-1, 1] | [10, 35] | -1 |  |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 120 |
| MECH | -1 | 110 |
| BIKE | -1 | 110 |
| AAIR | -1 | 20 |
| TANK | -1 | 15 |
| ARTY | -1 | 20 |
| MDTK | -1 | 10 |
| NTNK | -1 | 5 |
| WTNK | -1 | 5 |
| RCKT | -1 | 35 |
| RECN | -1 | 35 |
| FTNK | -1 | 30 |
| ATNK | -1 | 15 |
| MISS | -1 | 35 |
| PRNR | -1 | 15 |
| GNBT | -1 | 15 |
| SUBM | -1 | 1 |
| CRUS | -1 | 10 |
| ACAR | -1 | 1 |
| DSYR | -1 | 1 |
| BSHP | -1 | 1 |
| APCR | -1 | 25 |
| BKBT | -1 | 15 |
| LNDR | -1 | 5 |
| OOZM | -1 | 35 |

### GNBT — Gunboat

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BSHP |
| tags | ["GNBT", "@WTR", "@DIR", "@LDR", "@SHP", "SWEEP"] |
| HP | 100 |
| STAR_VALUE | 50 |
| MATERIAL | 0 |
| build.COST | 6000 |
| build.at | @WTR |
| MOVE | 7 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 1 |
| CAPACITY | 1 |
| cargo | ["INFT", "MECH"] |
| abilities | ["TRAN", "CAPT"] |
| text.name | Gunboat |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| MISL | D | [-1, 1] | [10, 20] | 1 |
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 65 |
| MECH | -1 | 60 |
| BIKE | -1 | 60 |
| AAIR | -1 | 8 |
| TANK | -1 | 8 |
| ARTY | -1 | 35 |
| BCTR | -1 | 15 |
| MDTK | -1 | 5 |
| NTNK | -1 | 1 |
| WTNK | -1 | 1 |
| RCKT | -1 | 45 |
| RECN | -1 | 12 |
| FTNK | -1 | 10 |
| ATNK | -1 | 20 |
| MISS | -1 | 45 |
| PRNR | -1 | 8 |
| GNBT | 75 |  |
| SUBM | 40 |  |
| CRUS | 40 |  |
| ACAR | 40 |  |
| DSYR | 40 |  |
| BSHP | 40 |  |
| APCR | -1 | 35 |
| TCTR | -1 | 35 |
| BKBT | 75 |  |
| LNDR | 55 |  |
| OOZM | -1 | 20 |

### INFT — Infantry

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | INFT |
| tags | ["INFT", "@GRD", "@DIR", "@INF", "@SLR", "@FOT"] |
| HP | 100 |
| STAR_VALUE | 20 |
| MATERIAL | 0 |
| build.COST | 1000 |
| build.at | @GRD |
| MOVE | 3 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | ["CAPT", "LNCH"] |
| text.name | Infantry |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 55 |
| MECH | 45 |
| BIKE | 45 |
| AAIR | 5 |
| TANK | 5 |
| ARTY | 15 |
| BCTR | 8 |
| MDTK | 3 |
| NTNK | 1 |
| WTNK | 1 |
| RCKT | 25 |
| RECN | 12 |
| FTNK | 10 |
| ATNK | 30 |
| MISS | 25 |
| PRNR | 5 |
| APCR | 20 |
| TCTR | 30 |
| OOZM | 20 |

### LNDR — Lander

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BSHP |
| tags | ["LNDR", "@WTR", "@LDR", "@TRN"] |
| HP | 100 |
| STAR_VALUE | 60 |
| MATERIAL | 0 |
| build.COST | 10000 |
| build.at | @WTR |
| MOVE | 6 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 1 |
| CAPACITY | 2 |
| cargo | ["@GRD"] |
| weapons | [] |
| abilities | ["TRAN"] |
| text.name | Lander |

### MDTK — Medium Tank

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["MDTK", "@GRD", "@DIR", "@THR", "@VEH", "@TNK"] |
| HP | 100 |
| STAR_VALUE | 80 |
| MATERIAL | 0 |
| build.COST | 16000 |
| build.at | @GRD |
| MOVE | 5 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 50 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Medium Tank |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| CANN | D | [-1, 1] | [10, 35] | 5 |
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 90 |
| MECH | -1 | 80 |
| BIKE | -1 | 80 |
| AAIR | 90 | 10 |
| TANK | 70 | 10 |
| ARTY | 85 | 50 |
| BCTR | -1 | 22 |
| MDTK | 55 | 5 |
| NTNK | 35 | 1 |
| WTNK | 30 | 1 |
| RCKT | 90 | 60 |
| RECN | 95 | 45 |
| FTNK | 90 | 40 |
| ATNK | 40 | 1 |
| MISS | 90 | 60 |
| PRNR | 70 | 10 |
| GNBT | 60 |  |
| SUBM | 5 |  |
| CRUS | 45 |  |
| ACAR | 5 |  |
| DSYR | 5 |  |
| BSHP | 5 |  |
| APCR | 90 | 55 |
| TCTR | -1 | 40 |
| BKBT | 60 |  |
| LNDR | 25 |  |
| OOZM | 25 | 20 |

### MECH — Mech

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | INFT |
| tags | ["MECH", "@GRD", "@DIR", "@MEC", "@SLR", "@FOT"] |
| HP | 100 |
| STAR_VALUE | 20 |
| MATERIAL | 0 |
| build.COST | 3000 |
| build.at | @GRD |
| MOVE | 2 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 70 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | ["CAPT", "LNCH"] |
| text.name | Mech |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| BZKA | D | [-1, 1] | [15, 35] | 3 |
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 65 |
| MECH | -1 | 55 |
| BIKE | -1 | 55 |
| AAIR | 55 | 8 |
| TANK | 55 | 8 |
| ARTY | 70 | 25 |
| BCTR | -1 | 12 |
| MDTK | 25 | 5 |
| NTNK | 15 | 1 |
| WTNK | 15 | 1 |
| RCKT | 85 | 35 |
| RECN | 85 | 18 |
| FTNK | 80 | 15 |
| ATNK | 55 | 35 |
| MISS | 85 | 35 |
| PRNR | 55 | 8 |
| APCR | 75 | 30 |
| TCTR | -1 | 35 |
| OOZM | 30 | 20 |

### MISS — Missiles

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | RCKT |
| tags | ["MISS", "@GRD", "@IND", "@TIR", "@VEH"] |
| HP | 100 |
| STAR_VALUE | 70 |
| MATERIAL | 0 |
| build.COST | 12000 |
| build.at | @GRD |
| MOVE | 5 |
| VISION | [-1, 5] |
| VISION_TYPE | 0 |
| FUEL | 50 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Missiles |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| AAMS | I | [3, 6] | [40, 60] | 5 |

#### damage.atkbase

| Target | 1 |
|---|---|
| BCTR | 120 |
| BMBR | 100 |
| DUST | 105 |
| FGTR | 100 |
| STLH | 100 |
| BKBM | 120 |
| SEAP | 105 |
| TCTR | 120 |

### MTNK — Mega Tank

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["MTNK", "@GRD", "@DIR", "@THR", "@VEH", "@TNK"] |
| HP | 100 |
| STAR_VALUE | 110 |
| MATERIAL | 0 |
| build.COST | 20000 |
| build.at | @GRD |
| MOVE | 4 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 50 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Mega Tank |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| CANN | D | [-1, 1] | [10, 35] | 3 |
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 135 |
| MECH | -1 | 125 |
| TANK | 85 | 10 |
| MDTK | 55 | 1 |
| RECN | 105 | 65 |
| AAIR | 105 | 17 |
| MISS | 105 | 55 |
| ARTY | 105 | 65 |
| RCKT | 105 | 75 |
| APCR | 105 | 65 |
| LNDR | 35 |  |
| CRUS | 30 |  |
| SUBM | 10 |  |
| BSHP | 10 |  |
| TCTR | -1 | 55 |
| BCTR | -1 | 22 |
| NTNK | 45 | 1 |
| MTNK | 25 | 1 |
| PRNR | 85 | 10 |
| BKBT | 35 |  |
| ACAR | 10 |  |
| BCRT | 95 | 75 |
| ACRT | 95 | 75 |
| SRNR | 85 |  |
| DSYR | 25 |  |
| OOZM | 30 | 30 |

#### damage.defbase

| Target | 1 | 2 |
|---|---|---|
| INFT | 1 |  |
| MECH | 5 | 1 |
| BIKE | 1 |  |
| TANK | 10 | 1 |
| MDTK | 25 | 1 |
| NTNK | 40 | 1 |
| RECN | 1 |  |
| AAIR | 1 |  |
| ARTY | 20 |  |
| RCKT | 35 |  |
| PRNR | 25 |  |
| BSHP | 25 |  |
| DSYR | 25 |  |
| BCTR | 10 | 1 |
| BMBR | 35 |  |
| STLH | 15 |  |
| GNBT | -1 | 1 |

### NTNK — Neotank

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["NTNK", "@GRD", "@DIR", "@THR", "@VEH", "@TNK"] |
| HP | 100 |
| STAR_VALUE | 90 |
| MATERIAL | 0 |
| build.COST | 22000 |
| build.at | @GRD |
| MOVE | 6 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Neotank |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| CANN | D | [-1, 1] | [10, 35] | 6 |
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 105 |
| MECH | -1 | 95 |
| BIKE | -1 | 95 |
| AAIR | 105 | 12 |
| TANK | 85 | 12 |
| ARTY | 105 | 55 |
| BCTR | -1 | 28 |
| MDTK | 75 | 8 |
| NTNK | 55 | 1 |
| WTNK | 45 | 1 |
| RCKT | 105 | 65 |
| RECN | 105 | 50 |
| FTNK | 105 | 45 |
| ATNK | 45 | 1 |
| MISS | 105 | 65 |
| PRNR | 85 | 12 |
| GNBT | 65 |  |
| SUBM | 10 |  |
| CRUS | 55 |  |
| ACAR | 10 |  |
| DSYR | 10 |  |
| BSHP | 10 |  |
| APCR | 105 | 60 |
| TCTR | -1 | 45 |
| BKBT | 65 |  |
| LNDR | 35 |  |
| OOZM | 30 | 20 |

### OOZM — Oozium

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | INFT |
| tags | ["OOZM", "@GRD", "@DIR", "@OOZ", "IMMUNE_CO_DAMAGE", "IMMUNE_CO_HEAL", "IMMUNE_MISSILE"] |
| HP | 100 |
| STAR_VALUE | 150 |
| MATERIAL | 0 |
| build.COST | 11000 |
| build.at | @GRD |
| MOVE | 1 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | -1 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| weapons | [] |
| abilities | ["EAT"] |
| text.name | Oozium |

### PRNR — Piperunner

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | RCKT |
| tags | ["PRNR", "@GRD", "@IND", "@PIP", "@VEH"] |
| HP | 100 |
| STAR_VALUE | 100 |
| MATERIAL | 0 |
| build.COST | 20000 |
| build.at | @GRD |
| MOVE | 9 |
| VISION | [-1, 4] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Piperunner |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| PIPC | I | [2, 5] | [10, 60] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 95 |
| MECH | 90 |
| BIKE | 90 |
| AAIR | 85 |
| TANK | 80 |
| ARTY | 85 |
| BCTR | 105 |
| MDTK | 70 |
| NTNK | 55 |
| WTNK | 40 |
| RCKT | 90 |
| BMBR | 75 |
| DUST | 85 |
| RECN | 90 |
| FTNK | 85 |
| ATNK | 65 |
| MISS | 90 |
| PRNR | 80 |
| FGTR | 65 |
| STLH | 75 |
| BKBM | 120 |
| SEAP | 85 |
| GNBT | 105 |
| SUBM | 75 |
| CRUS | 80 |
| ACAR | 60 |
| DSYR | 55 |
| BSHP | 45 |
| APCR | 85 |
| TCTR | 105 |
| BKBT | 105 |
| LNDR | 70 |
| OOZM | 15 |

### RCKT — Rockets

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | RCKT |
| tags | ["RCKT", "@GRD", "@IND", "@TIR", "@VEH"] |
| HP | 100 |
| STAR_VALUE | 70 |
| MATERIAL | 0 |
| build.COST | 15000 |
| build.at | @GRD |
| MOVE | 5 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 50 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Rockets |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| ROKT | I | [3, 5] | [10, 35] | 5 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 95 |
| MECH | 90 |
| BIKE | 90 |
| AAIR | 85 |
| TANK | 80 |
| ARTY | 85 |
| MDTK | 70 |
| NTNK | 55 |
| WTNK | 40 |
| RCKT | 90 |
| RECN | 90 |
| FTNK | 85 |
| ATNK | 65 |
| MISS | 90 |
| PRNR | 80 |
| GNBT | 105 |
| SUBM | 75 |
| CRUS | 80 |
| ACAR | 60 |
| DSYR | 55 |
| BSHP | 45 |
| APCR | 85 |
| BKBT | 105 |
| LNDR | 70 |
| OOZM | 15 |

### RECN — Recon

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["RECN", "@GRD", "@DIR", "@TIR", "@VEH", "@RCN", "SWEEP"] |
| HP | 100 |
| STAR_VALUE | 50 |
| MATERIAL | 0 |
| build.COST | 4000 |
| build.at | @GRD |
| MOVE | 8 |
| VISION | [-1, 5] |
| VISION_TYPE | 0 |
| FUEL | 80 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Recon |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 75 |
| MECH | 65 |
| BIKE | 65 |
| AAIR | 10 |
| TANK | 10 |
| ARTY | 45 |
| BCTR | 18 |
| MDTK | 5 |
| NTNK | 1 |
| WTNK | 1 |
| RCKT | 55 |
| RECN | 40 |
| FTNK | 35 |
| ATNK | 25 |
| MISS | 55 |
| PRNR | 8 |
| APCR | 50 |
| TCTR | 35 |
| OOZM | 20 |

### SEAP — Striker

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["SEAP", "@SKY", "@DIR", "@ARM", "@PLN"] |
| HP | 100 |
| STAR_VALUE | 70 |
| MATERIAL | 0 |
| build.COST | 15000 |
| build.at | @WTR |
| build.condition | {count:O:#APRT} |
| MOVE | 8 |
| VISION | [-1, 4] |
| VISION_TYPE | 0 |
| FUEL | 40 |
| FUEL_DAILY | 5 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Striker |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| MISL | D | [-1, 1] | [5, 60] | 3 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 75 |
| MECH | 70 |
| BIKE | 70 |
| AAIR | 55 |
| TANK | 65 |
| ARTY | 60 |
| BCTR | 85 |
| MDTK | 55 |
| NTNK | 45 |
| WTNK | 25 |
| RCKT | 70 |
| DUST | 70 |
| RECN | 70 |
| FTNK | 70 |
| ATNK | 50 |
| MISS | 70 |
| PRNR | 65 |
| BKBM | 105 |
| SEAP | 55 |
| GNBT | 105 |
| SUBM | 75 |
| CRUS | 85 |
| ACAR | 65 |
| DSYR | 65 |
| BSHP | 55 |
| APCR | 65 |
| TCTR | 95 |
| BKBT | 105 |
| LNDR | 85 |
| OOZM | 25 |

### SPYP — Spyplane

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["SPYP", "@SKY", "@ARH", "@PLN", "@RCN"] |
| HP | 100 |
| STAR_VALUE | 110 |
| MATERIAL | 0 |
| build.COST | 15000 |
| build.at | @SKY |
| MOVE | 8 |
| VISION | [-1, 7] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 5 |
| CAPACITY | 0 |
| cargo | [] |
| weapons | [] |
| abilities | [] |
| text.name | Spyplane |

#### damage.defbase

| Target | 1 |
|---|---|
| AAIR | 45 |
| MISS | 65 |
| PRNR | 45 |
| ACAR | 65 |
| FGTR | 65 |
| STLH | 45 |

### SRNR — Shuttlerunner

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | RCKT |
| tags | ["SRNR", "@GRD", "@PIP", "@VEH", "@TRN"] |
| HP | 100 |
| STAR_VALUE | 50 |
| MATERIAL | 0 |
| build.COST | 10000 |
| build.at | @GRD |
| MOVE | 11 |
| VISION | [-1, 3] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 0 |
| CAPACITY | 2 |
| cargo | ["INFT", "MECH", "TANK", "MDTK", "RECN", "AAIR", "MISS", "ARTY", "RCKT", "APCR", "NTNK", "MTNK", "PRNR"] |
| weapons | [] |
| abilities | ["TRAN"] |
| text.name | Shuttlerunner |

#### damage.defbase

| Target | 1 |
|---|---|
| MECH | 55 |
| TANK | 55 |
| MDTK | 85 |
| NTNK | 105 |
| AAIR | 25 |
| ARTY | 70 |
| RCKT | 80 |
| PRNR | 80 |
| BSHP | 80 |
| DSYR | 105 |
| BCTR | 55 |
| BMBR | 105 |
| STLH | 80 |

### STLH — Stealth

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["STLH", "@SKY", "@DIR", "@ARH", "@PLN", "@STL"] |
| HP | 100 |
| STAR_VALUE | 100 |
| MATERIAL | 0 |
| build.COST | 22000 |
| build.at | @SKY |
| MOVE | 6 |
| VISION | [-1, 4] |
| VISION_TYPE | 0 |
| FUEL | 60 |
| FUEL_DAILY | 5 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | ["HIDE"] |
| text.name | Stealth |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| MISL | D | [-1, 1] | [10, 65] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 100 |
| MECH | 95 |
| BIKE | 95 |
| AAIR | 75 |
| TANK | 85 |
| ARTY | 80 |
| BCTR | 105 |
| MDTK | 80 |
| NTNK | 70 |
| WTNK | 45 |
| RCKT | 90 |
| BMBR | 70 |
| DUST | 85 |
| RECN | 90 |
| FTNK | 90 |
| ATNK | 65 |
| MISS | 85 |
| PRNR | 85 |
| FGTR | 45 |
| STLH | 55 |
| BKBM | 120 |
| SEAP | 70 |
| GNBT | 85 |
| SUBM | 55 |
| CRUS | 70 |
| ACAR | 45 |
| DSYR | 45 |
| BSHP | 35 |
| APCR | 85 |
| TCTR | 120 |
| BKBT | 85 |
| LNDR | 65 |
| OOZM | 30 |

### SUBM — Submarine

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BSHP |
| tags | ["SUBM", "@WTR", "@DIR", "@SEA", "@STL"] |
| HP | 100 |
| STAR_VALUE | 90 |
| MATERIAL | 0 |
| build.COST | 18000 |
| build.at | @WTR |
| MOVE | 5 |
| VISION | [-1, 5] |
| VISION_TYPE | 0 |
| FUEL | 60 |
| FUEL_DAILY | 1 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | ["DIVE"] |
| text.name | Submarine |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| TORP | D | [-1, 1] | [5, 20] | 6 |

#### damage.atkbase

| Target | 1 |
|---|---|
| GNBT | 120 |
| SUBM | 55 |
| CRUS | 25 |
| ACAR | 85 |
| DSYR | 75 |
| BSHP | 65 |
| BKBT | 120 |
| LNDR | 95 |

### TANK — Tank

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["TANK", "@GRD", "@DIR", "@THR", "@VEH", "@TNK"] |
| HP | 100 |
| STAR_VALUE | 50 |
| MATERIAL | 0 |
| build.COST | 7000 |
| build.at | @GRD |
| MOVE | 6 |
| VISION | [-1, 3] |
| VISION_TYPE | 0 |
| FUEL | 70 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Tank |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| CANN | D | [-1, 1] | [10, 35] | 6 |
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 75 |
| MECH | -1 | 70 |
| BIKE | -1 | 70 |
| AAIR | 70 | 10 |
| TANK | 55 | 10 |
| ARTY | 70 | 45 |
| BCTR | -1 | 18 |
| MDTK | 35 | 5 |
| NTNK | 20 | 1 |
| WTNK | 15 | 1 |
| RCKT | 85 | 55 |
| RECN | 85 | 40 |
| FTNK | 80 | 35 |
| ATNK | 35 | 1 |
| MISS | 85 | 55 |
| PRNR | 55 | 8 |
| GNBT | 55 |  |
| SUBM | 1 |  |
| CRUS | 20 |  |
| ACAR | 1 |  |
| DSYR | 1 |  |
| BSHP | 1 |  |
| APCR | 75 | 50 |
| TCTR | -1 | 40 |
| BKBT | 55 |  |
| LNDR | 10 |  |
| OOZM | 20 | 20 |

### TCTR — T-Copter

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["TCTR", "@SKY", "@ARL", "@CTR", "@TRN"] |
| HP | 100 |
| STAR_VALUE | 50 |
| MATERIAL | 0 |
| build.COST | 5000 |
| build.at | @SKY |
| MOVE | 6 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 99 |
| FUEL_DAILY | 2 |
| CAPACITY | 1 |
| cargo | ["INFT", "MECH"] |
| weapons | [] |
| abilities | ["TRAN"] |
| text.name | T-Copter |

### WTNK — War Tank

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | TANK |
| tags | ["WTNK", "@GRD", "@DIR", "@THR", "@VEH", "@TNK"] |
| HP | 100 |
| STAR_VALUE | 110 |
| MATERIAL | 0 |
| build.COST | 28000 |
| build.at | @GRD |
| MOVE | 4 |
| VISION | [-1, 1] |
| VISION_TYPE | 0 |
| FUEL | 50 |
| FUEL_DAILY | 0 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | War Tank |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| CANN | D | [-1, 1] | [10, 35] | 3 |
| MGUN | D | [-1, 1] | [15, 40] | -1 |

#### damage.atkbase

| Target | 1 | 2 |
|---|---|---|
| INFT | -1 | 125 |
| MECH | -1 | 115 |
| BIKE | -1 | 115 |
| AAIR | 115 | 15 |
| TANK | 105 | 15 |
| ARTY | 115 | 60 |
| BCTR | -1 | 30 |
| MDTK | 90 | 8 |
| NTNK | 75 | 1 |
| WTNK | 55 | 1 |
| RCKT | 125 | 70 |
| RECN | 125 | 55 |
| FTNK | 115 | 50 |
| ATNK | 50 | 1 |
| MISS | 125 | 70 |
| PRNR | 105 | 15 |
| GNBT | 70 |  |
| SUBM | 15 |  |
| CRUS | 60 |  |
| ACAR | 15 |  |
| DSYR | 15 |  |
| BSHP | 15 |  |
| APCR | 125 | 65 |
| TCTR | -1 | 50 |
| BKBT | 70 |  |
| LNDR | 40 |  |
| OOZM | 35 | 20 |

### ZPLN — Zeppelin

| Field | Value |
|---|---|
| type | unit |
| mod | [] |
| core | BMBR |
| tags | ["ZPLN", "@SKY", "@IND", "@ARM", "@FLT"] |
| HP | 100 |
| STAR_VALUE | 60 |
| MATERIAL | 0 |
| build.COST | 10000 |
| build.at | @SKY |
| MOVE | 5 |
| VISION | [-1, 2] |
| VISION_TYPE | 0 |
| FUEL | 70 |
| FUEL_DAILY | 2 |
| CAPACITY | 0 |
| cargo | [] |
| abilities | [] |
| text.name | Zeppelin |

#### weapons

| id | type | RANGE | LEVELS | AMMO |
|---|---|---|---|---|
| ROKT | I | [2, 4] | [5, 65] | 9 |

#### damage.atkbase

| Target | 1 |
|---|---|
| INFT | 50 |
| MECH | 45 |
| TANK | 40 |
| MDTK | 25 |
| RECN | 45 |
| AAIR | 40 |
| MISS | 45 |
| ARTY | 40 |
| RCKT | 45 |
| APCR | 40 |
| LNDR | 30 |
| CRUS | 30 |
| SUBM | 45 |
| BSHP | 25 |
| TCTR | 50 |
| BCTR | 50 |
| FGTR | 35 |
| BMBR | 40 |
| NTNK | 20 |
| MTNK | 10 |
| PRNR | 40 |
| BKBT | 30 |
| ACAR | 30 |
| STLH | 45 |
| BKBM | 100 |
| BCRT | 45 |
| ACRT | 45 |
| SRNR | 40 |
| ZPLN | 55 |
| SPYP | 22 |
| DSYR | 30 |
| OOZM | 5 |

#### damage.defbase

| Target | 1 |
|---|---|
| AAIR | 115 |
| MISS | 115 |
| PRNR | 105 |
| ACAR | 115 |
| FGTR | 120 |
| STLH | 85 |

## Commanding Officers

## ADAM — Adam — Jade Sun [JS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] |
| Elite Leader base | RECN |

### Notes

- ADAM_KO units
  - Have a light blue outline around unit
- ADAM_COP_BOOST
  - Have a yellow outline around unit
- ADAM_KO + ADAM_COP_BOOST
  - Have a light green outline around unit

### Statistics

- Hit: Vectors
- Miss: Percent Errors

### Day-to-Day (D2D)

- [[Max luck when enemy near death (owned units)]]
  - set _LUCK "{att:+POS_LUCK} - {att:-NEG_LUCK}"
- [[-3% attack per HP lost (owned units)]]
  - +[-3 * (10 - ({_HP} / 10 |^))]% attack (owned units)
- [[+15% defense (owned units with enemy unit KO)]]
  - +15% defense (owned ADAM_KO units)

### Medallion — Calculus

- [[+15% positive luck (owned units with enemy unit KO while owned medallion is active)]]
  - +15% luck (owned ADAM_KO units while medallion is active)

### Commander Zone (COZ)

- [[+15% attack (owned veteran+ units with enemy unit KO)]]
  - +15% attack (owned ADAM_KO units)

### COP — Decimation [3*]

- [[+20% attack (owned units)]]
- [[+15% attack and +1 move (randomly targeted [0~0] range owned unit after enemy unit KO)]]
  - +15% attack (owned ADAM_COP_BOOST units)
  - +1 movement (owned ADAM_COP_BOOST units)

### SCOP — Cartesian Cleanup [7*]

- [[+40% attack (owned units)]]
- [[+10% defense (owned units)]]
- [[-2 HP damage (randomly targeted [0~0] range enemy unit)]]
- [[Reanimation with -30% attack and -10% defense (owned units with enemy unit KO)]]
  - -30% attack (owned ADAM_REANIM units)
  - -10% defense (owned ADAM_REANIM units)

### Elite Leader — Euler Recon (from RECN)

- [[+1 rank up (randomly targeted [0~0] range owned unit after this unit has enemy unit KO)]]
  - +1 rank up (owned ADAM_LEADER_BOOST units)

### Synergy

- KOSH: Geek Out [2*] +10
- VONB: -10
- STUR: -20
- NELL: Adam hates luck-based COs [0*] -5
- JUGG: -5
- FLAK: -5

### Classic block (CW): what Adam plays in CWT until built

### Classic D2D

> Adam's units get one-hit-kills more often. Units who destroy an enemy recieve a defense boost. However, the attack penalty from lost HP is increased. (Max luck OHKO, +15 def win, -3 atk per HP lost)

- (engine) set _LUCK "{att:+POS_LUCK} - {att:-NEG_LUCK}" (O unit) — if {DMG_MAX} >= {def:_HP}; target {"center":"att","expansion":"circle","radius":0} <!-- ADAM_d2d_ohko_luck json -->
- (engine) add_tag "ADAM_KO" (O unit) — if {def:_HP} <= 0; target {"center":"att","expansion":"circle","radius":0} <!-- ADAM_d2d_win_tag json -->
- +15% defense (owned ADAM_KO units) <!-- ADAM_d2d_win_def -->
- (engine) remove_tag "ADAM_KO" (O unit) — if {tgt:#ADAM_KO} <!-- ADAM_d2d_win_clear json -->
- (engine) remove_tag "ADAM_COP_BOOST" (O unit) — if {tgt:#ADAM_COP_BOOST} <!-- ADAM_d2d_boost_clear json -->
- (engine) remove_tag "ADAM_REANIM" (O unit) — if {tgt:#ADAM_REANIM} <!-- ADAM_d2d_reanim_clear json -->
- +[-3 * (10 - ({_HP} / 10 |^))]% attack (owned units) <!-- ADAM_d2d_hp_penalty -->

### Classic COP — Decimation [3*]

> Firepower rises slightly. After one of Adam's units destroys another unit, another allied unit's movement and firepower rises even more. (120/100, +15 atk +1M ally after KO)

- +20% attack (owned units) <!-- ADAM_cop_atk -->
- (engine) add_tag "ADAM_COP_BOOST" (O unit) — if ({def:_HP} <= 0) * {att:owner} * ({tgt:_ID} != {att:_ID}) * ({tgt:_LOAD} == -1) * (1 - {tgt:#ADAM_COP_BOOST}); target {"center":"global","select":{"mode":"random","count":1}} <!-- ADAM_cop_ko_pick json -->
- +15% attack (owned ADAM_COP_BOOST units) <!-- ADAM_cop_boost_atk -->
- +1 movement (owned ADAM_COP_BOOST units) <!-- ADAM_cop_boost_move -->

### Classic SCOP — Cartesian Cleanup [7*]

> Firepower rises and an enemy unit suffers two HP of damage. Units who destroy can move again although weaker, and an enemy unit suffers two HP of damage. (140/110,reanimation -30 -10 2dmg per KO)

- +40% attack (owned units) <!-- ADAM_scop_atk -->
- +10% defense (owned units) <!-- ADAM_scop_def -->
- -2 HP damage (enemy units) <!-- ADAM_scop_press_dmg -->
- (engine) can act again (owned units) — if {def:_HP} <= 0; target {"center":"att","expansion":"circle","radius":0}; bucket "postCombat" <!-- ADAM_scop_ko_acted json -->
- (engine) can move again (owned units) — if {def:_HP} <= 0; target {"center":"att","expansion":"circle","radius":0}; bucket "postCombat" <!-- ADAM_scop_ko_moved json -->
- (engine) add_tag "ADAM_REANIM" (O unit) — if {def:_HP} <= 0; target {"center":"att","expansion":"circle","radius":0} <!-- ADAM_scop_ko_tag json -->
- -30% attack (owned ADAM_REANIM units) <!-- ADAM_scop_reanim_atk -->
- -10% defense (owned ADAM_REANIM units) <!-- ADAM_scop_reanim_def -->
- (engine) -2 HP damage (enemy units) — if {def:_HP} <= 0; target {"center":"global","select":{"mode":"random","count":1}}; bucket "postCombat" <!-- ADAM_scop_ko_dmg json -->

## ADDE — Adder — Black Hole [BH]

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | TANK |

### Notes

- Synergy^ -> This CO has to start the power to get the affinity ability

### Statistics

- Hit: His Own Face
- Miss: Dirty Things

### Day-to-Day (D2D)

> No daily abilities.

### Medallion — Snakebite

- [[Perfect Movement (owned units while owned medallion is active)]]
  - set movement cost to 1 (owned units while medallion is active)

### Commander Zone (COZ)

- [[First-strike counterattacks (owned veteran+ units)]]
  - counterattacks first (owned veteran+ units)

### COP — Sideslip [2*]

> +1 movement (owned units).

- +1 movement (owned units) <!-- ADDE_cop_move -->

### SCOP — Sidewinder [5*]

> +2 movement (owned units).

- +2 movement (owned units) <!-- ADDE_scop_move -->

### Elite Leader — Viper (from TANK)

> Perfect movement: every tile it can enter costs 1 movement.

- perfect movement (this unit) <!-- ADDE_elite_perfect_movement -->
- [[In combat, damage rounds down to the nearest 0.1 HP (enemy units vs. this unit)]]

### Synergy

- KOAL: Creepy Crawly [1*] +10
- FLAK: +5
- LASH^: +5
- HAWK^: +5
- NAPO: Snakes in the Grass [1*] +10

### Quotes

- Power: Heh heh heh... kneel before Adder! / Heh heh heh... it only hurts for a moment. / The look of terror on your face... It's absolutely delicious. / Heh heh heh... I'm going to enjoy breaking you! / Heh heh heh... Can't a guy have a little fun!? / Wriggle, worm...wriggle!
- Victory: Heh heh heh... What did you expect? / My apologies. Should I have gone easier on you? / Don't forget me now. That would be a shame.
- Defeat: Hssss! Today was... unlucky. A bad day. Nothing more. / It's the blasted weather! That was the problem! Hssss!
- Swap: Hee hee hee! This is gonna be good... / My venom courses through your veins.
- Tag KOAL: ADDE: Heh heh heh... What a pair we make! | KOAL: Heh heh heh... Like water and fish. / ADDE: Heh heh heh... All we have to do is win. | KOAL: Heh heh heh... I couldn't agree more.

## AINN — Ain — Amber Blaze Idealist [AB]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] |
| Elite Leader base | STLH |

### Statistics

- Hit: Laughter and hope
- Miss: Machiavelli

### Day-to-Day (D2D)

- [[Show counterattack display for enemy attacks]]
  - set _SHOW_PREVIEW[E] 2
- [[Set positive luck to 0 (enemy units vs. owned units)]]
  - set _POS_LUCK 0 (enemy units attacking owned units)
- [[Set negative luck to 0 (enemy units vs. owned units)]]
  - set _NEG_LUCK 0 (enemy units attacking owned units)

### Medallion — Socrates Slam

- [[0.5x terrain stars [rounded up] (enemy units while owned medallion is active)]]

### Commander Zone (COZ)

- [[+1 terrain star (owned veteran+ units)]]

### COP — Diversionary Tactics [3*]

- [[Reanimation with movement (owned units)]]
- [[Mist of War active (all units)]]
  - set _FOG "{FOG} ^^ 2"
- [[-1 vision [minimum 1] (enemy units)]]
  - -1 vision (enemy units)
  - set -VISION_OUT 1 (enemy units)

### SCOP — Ace of Swords [6*]

- [[Reanimation with movement (owned units)]]
- [[Mist of War active (all units)]]
  - set _FOG "{FOG} ^^ 2"
- [[-2 vision [minimum 0] (enemy units)]]
  - -1 vision (enemy units)
  - set -VISION_OUT 0 (enemy units)
- [[Enemy units block enemy movement]]
  - NO_ALLY_PASS

### Elite Leader — Plato Storm (from STLH)

- [[2x vision range (this unit)]]

### Synergy

- GRAV: Jenseits von Gut und Böse [2*] +20
- SABA: High Visionary [2*] +10
- ZAND: Winds of War [1*] +5
- KOSH: +5
- THAN: -10
- LEVE: -10
- VONB: -10
- STUR: -20
- VARL: -30

### Classic block (CW): what Ain plays in CWT until built

### Classic D2D

> Ain receives damage estimations from counterattacks. With this, he's able to keep enemy retaliation to a minimum. (Counter %, no luck enemy counters)

- (engine) set _SHOW_PREVIEW[E] 2 (S player) <!-- AINN_d2d_counter_preview json -->
- (engine) set _LUCK 0 (E unit) — if {IS_COUNTER}; target {"center":"att","expansion":"circle","radius":0} <!-- AINN_d2d_no_counter_luck json -->

### Classic COP — Diversionary Tactics [3*]

> Units are able to move again, but cannot preform actions. Creates mist of war and reduces enemy vision by one. (Limited reanimation, Mist, -1 vision min 1)

- can move again (owned units) <!-- AINN_cop_move_again -->
- (engine) add_tag "MOVE_ONLY" (O unit) <!-- AINN_cop_move_only json -->
- (engine) set _FOG "{FOG} ^^ 2" (E player) <!-- AINN_cop_mist json -->
- -1 vision (enemy units) <!-- AINN_cop_vision -->
- (engine) set -VISION_OUT 1 (E unit) <!-- AINN_cop_vision_min json -->

### Classic SCOP — Ace of Swords [6*]

> Units are able to move again, but cannot preform actions. Creates mist of war and reduces enemy vision by two. Enemies can no longer pass through allies. (Limited reanimation, Mist, -2 vision, no ally pass)

- can move again (owned units) <!-- AINN_scop_move_again -->
- (engine) add_tag "MOVE_ONLY" (O unit) <!-- AINN_scop_move_only json -->
- (engine) set _FOG "{FOG} ^^ 2" (E player) <!-- AINN_scop_mist json -->
- -2 vision (enemy units) <!-- AINN_scop_vision -->
- (engine) add_tag "NO_ALLY_PASS" (E unit) <!-- AINN_scop_no_ally_pass json -->

## AIRA — Aira — Blue Moon Army [BM]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | DUST |

### Statistics

- Hit: Cool breezes
- Miss: Surprises

### Day-to-Day (D2D)

### Medallion — Dust Devil

- [[Windstorms last +1 extra day while owned medallion is active)]]

### Commander Zone (COZ)

- [[Windstorm Immunity (owned veteran+ units)]]

### COP — Gust Storm [4*]

- [[Windstorm active (1 day)]]
- [[5x fuel [2 days] (enemy units)]]
- [[Resupply disabled (enemy units)]]

### SCOP — Hurricannon [7*]

- [[Windstorm active (1 day)]]
- [[-3 HP damage (enemy units < 16000 G. cost and enemy air units)]]
- [[2x movement cost (enemy non-air units >= 16000 G. cost)]]

### Elite Leader — Ace Tornado (from DUST)

- [[+1 movement (this unit in windy weather)]]

### Synergy

- OLAF: Endless Storm [1*] +10
- ANDY: A is for Average [1*] +10
- COLI: +5
- SASH: +5
- GRIM: -10
- VONB: -10
- STUR: -20
- DRAK: -30

### Classic block (CW): what Aira plays in CWT until built

### Classic D2D

> Aira never felt a need to specialize, so all units possess average abilities.

### Classic COP — Gust Storm [4*]

> Enemies expend 5 times more fuel for the next two days. They cannot be supplied from other units.

- (engine) add %FUEL_DAILY 400 (E unit) <!-- AIRA_cop_fuel json -->
- (engine) add_tag "NO_SUPPLY" (E unit) <!-- AIRA_cop_nosupply json -->

### Classic SCOP — Hurricannon [7*]

> Weak enemy units and air units suffer 3 HP of damage. All other units have double movement costs.

- (engine) -3 HP damage (enemy units) — if ({tgt:d_COST} < 16000) + {tgt:#@SKY} > 0 <!-- AIRA_scop_damage json -->
- (engine) add %COST[*] 100 (E unit) — if ({tgt:d_COST} >= 16000) * (1 - {tgt:#@SKY}) <!-- AIRA_scop_movecost json -->

## ALEX — Alexander — Blue Moon Army [BM]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | BIKE |

### Statistics

- Hit: Peace
- Miss: Cruelty

### Day-to-Day (D2D)

### Medallion — Filibuster

- [[2x repair costs (enemy units while owned medallion is active)]]

### Commander Zone (COZ)

- [[+1 Repair Heal (owned veteran+ on owned properties)]]

### COP — Peace Riots [2*]

- [[+50% capture rate (owned soldier units)]]
- [[Captures reset (capturing enemy units)]]
  - set _CAPTURE "{tgt:d_CAPTURE}"

### SCOP — Inevitable Revolution [6*]

- [[No income (enemy players)]]
  - force _INCOME 0
- [[Gain +50% funds (enemy player)]]
  - +[{sum:E:_FUNDS} / 2] funds (owned players), 40 priority
  - +[0 - {tgt:_FUNDS} / 2] funds (enemy players)

### Elite Leader — Flagbearer (from BIKE)

- [[+3 capture rate (this unit)]]

### Synergy

- OLAF: Iron Fist [2*] +20
- SASH: Perestroika [1*] +10
- VONB: -10
- STUR: -20
- HACH: -20

### Classic block (CW): what Alexander plays in CWT until built

### Classic D2D

> Alexander possesses no strengths in battle, having no favored style in the commanding of his on-field troops.

### Classic COP — Peace Riots [2*]

> Alexander's troops capture at a faster rate while opponents forced to contend with nation-wide revolts. All in-progress enemy captures are reset.

- (engine) set _CAPTURE "{tgt:d_CAPTURE}" (A property) — if ({tgt:_CAPTURE} < {tgt:d_CAPTURE}) * ({count:E:*:near(tgt,0)} > 0) <!-- ALEX_cop_reset json -->
- +50% capture (owned units) <!-- ALEX_cop_capture -->

### Classic SCOP — Inevitable Revolution [6*]

> Enemies receive no income, and half of their current funds are diverted to Alexander.

- (engine) force _INCOME 0 (E property) <!-- ALEX_scop_noincome json -->
- +[{sum:E:_FUNDS} / 2] funds (owned players), 40 priority <!-- ALEX_scop_gain -->
- +[0 - {tgt:_FUNDS} / 2] funds (enemy players) <!-- ALEX_scop_steal -->

## ALXS — Alexis — Beige Quantum Army [NE]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | NTNK |

### Notes

- ALXS_SCOP affected owned units
  - Have a light blue outline around unit
- ALXS_SCOP affected enemy units
  - Have a light red outline around unit

### Statistics

- Hit: Crystals
- Miss: Experiments

### Day-to-Day (D2D)

- [[+1 HP heal (owned units within [0~1] range from allied property)]]
- [[Boarding cost +25% (owned units)]]

### Medallion — Amethyst

- [[+15% luck (owned units within [0~2] range from allied property while owned medallion is active)]]

### Commander Zone (COZ)

- [[Owned units in pocket zones count as being on a property]]

### COP — Crystal Edge [5*]

- [[+40% attack (owned units within [0~3] range from allied property)]]
- [[-1 HP damage (enemy units within [0~3] range from allied property)]]

### SCOP — Crystal Brace [5*]

- [[+30% defense (owned units within [0~3] range from allied property)]]
- [[+40% counterattack (owned units within [0~3] range from allied property)]]
- [[+3 HP heal (owned units within [0~3] range from allied property)]]

### Elite Leader — Tigers Eye (from NTNK)

- [[First-strike counterattack (this unit if within [0~2] range from allied property)]]

### Synergy

- TALY: Earthen Fusion [2*] +20
- OZZY: Whole Lotta Love [1*] +10
- MINA: +5
- LASH: -5
- LEVE: -10
- VONB: -10
- STUR: -20
- CASS: Diamond and Sapphire [1*] +10

### Classic block (CW): what Alexis plays in CWT until built

### Classic D2D

> Units adjacent to an allied property restore one HP of health. Possesses two super CO powers. (+1HP adjacent allied prop)

- (engine) heal 1 HP (owned units at start of turn) — if ({dist:O:#@PROP} <= 1) + ({dist:F:#@PROP} <= 1) > 0 <!-- ALXS_d2d_prop_heal json -->

### Classic SCOP — Crystal Edge [5*]

> Units nearby an allied property receive firepower bonuses. Enemies nearby their own properties suffer one HP of damage. (140/100 1HP dmg 3 spaces near prop)

- (engine) +40% attack (owned units) — if ({dist:O:#@PROP} <= 3) + ({dist:F:#@PROP} <= 3) > 0 <!-- ALXS_scop1_atk json -->
- (engine) -1 HP damage (enemy units) — if {dist:E:#@PROP} <= 3 <!-- ALXS_scop1_mapdmg json -->

### Classic SCOP — Crystal Brace [5*]

> Units nearby an allied property receive offensive and defensive bonuses, and restore three HP of health. Affected units have stronger counterattacks. (100/130 +3HP 140/100 counters 3 spaces near prop)

- (engine) +30% defense (owned units) — if ({dist:O:#@PROP} <= 3) + ({dist:F:#@PROP} <= 3) > 0 <!-- ALXS_scop2_def json -->
- (engine) heal 3 HP (owned units) — if ({dist:O:#@PROP} <= 3) + ({dist:F:#@PROP} <= 3) > 0 <!-- ALXS_scop2_heal json -->
- (engine) +40% counterattack damage (owned units) — if ({dist:O:#@PROP} <= 3) + ({dist:F:#@PROP} <= 3) > 0 <!-- ALXS_scop2_counter json -->

## ALIC — Alice — ? [GE]

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | MECH |

### Statistics

- Hit: Gossip, Rabbits
- Miss: Snitches

### Day-to-Day (D2D)

> Owned CITY hide owned ground units in fog -10% attack (owned non-RECN direct units) +30% attack (owned soldier units)

- (engine) add_tag "HIDE:@GRD" (O property) — if {tgt:#CITY} <!-- ALIC_d2d_city_hide json -->
- -10% attack (owned @DIR non-RECN units) <!-- ALIC_d2d_direct -->
- +30% attack (owned @SLR units) <!-- ALIC_d2d_soldier -->
- [[@GRD Hidden Tile (owned units on owned CITY properties)]]

### Medallion — Infiltrate

- [[@GRD Hidden Tile (owned units on any properties while owned medallion is active)]]

### Commander Zone (COZ)

- [[+20% attack (owned veteran+ units on hidden tiles)]]

### COP — Disruption [3*]

> +25% defense (owned foot-soldier units) +1 movement (owned foot-soldier units) -1 ammo (enemy vehicle units vs. owned soldier units)

- +25% defense (owned @FOT units) <!-- ALIC_cop_slr_def -->
- +1 movement (owned @FOT units) <!-- ALIC_cop_slr_move -->
- (engine) -1 ammo (enemy units) — if {tgt:#@VEH} * ({att:#@SLR} + {def:#@SLR} > 0); bucket "postCombat" <!-- ALIC_cop_ammo json -->
- [[-1 ammo (enemy units vs. owned @SLR units)]]

### SCOP — Sabotage [7*]

> +50% defense (owned foot-soldier units) +2 movement (owned foot-soldier units) Ammo set to 0 (enemy vehicle units vs. owned soldier units)

- +50% defense (owned @FOT units) <!-- ALIC_scop_slr_def -->
- +2 movement (owned @FOT units) <!-- ALIC_scop_slr_move -->
- (engine) set ammo to 0 (enemy units) — if {tgt:#@VEH} * ({att:#@SLR} + {def:#@SLR} > 0); bucket "preCombat" <!-- ALIC_scop_ammo json -->
- [[Ammo set to 0 (enemy units vs. owned @SLR units)]]

### Elite Leader — Marksmen (from MECH)

- [[@IND unit with [1~2] range (this unit)]]
- [[Primary ammo uses FTNK damage (this unit)]]
- [[First-strike counterattack (this unit vs. enemy @SLR units)]]

### Synergy

- VELI: Covert Ops [1*] +10
- VONB: -10
- STUR: -20

### Quotes

- Power: Time to go undercover. / I hope you brought extra supplies. / Those are some nice vehicles. Would be a shame if anything happened to them. / I have already infiltrated your ranks. / Time to sabotage your operation. / You don't want me as your enemy.
- Victory: Like taking candy from a baby.
- Defeat: My cover's blown! Abort the mission! / Someone snitched. I'll find out who.
- Swap: Going undercover. Cover me. / I'll handle this quietly.

## MAND — Amanda “Mandy” — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Amanda “Mandy” plays in CWT until built

### Classic D2D

> 80/100. +10% attack for units at full health. Units heal 1 HP each day.

- -20% attack (owned units) <!-- MAND_d2d_atk -->
- (engine) +10% attack (owned units) — if {_HP} >= {+HP} <!-- MAND_d2d_full_atk json -->
- heal 1 HP (owned units at start of turn) <!-- MAND_d2d_heal -->

### Classic COP — Flathead [2*]

> Units heal 1 HP. +30% attack for units at full health. Damaged units are fully resupplied.

- (engine) refill fuel (owned units), 40 priority — if {_HP} < {+HP} <!-- MAND_cop_refuel json -->
- (engine) refill ammo (owned units), 40 priority — if {_HP} < {+HP} <!-- MAND_cop_rearm json -->
- heal 1 HP (owned units) <!-- MAND_cop_heal -->
- (engine) +30% attack (owned units) — if {_HP} >= {+HP} <!-- MAND_cop_full_atk json -->

### Classic SCOP — Screwdriver [5*]

> Units' current health is doubled (max is still 10 HP). +30% attack for units at full health. Damaged units are fully resupplied.

- (engine) refill fuel (owned units), 40 priority — if {_HP} < {+HP} <!-- MAND_scop_refuel json -->
- (engine) refill ammo (owned units), 40 priority — if {_HP} < {+HP} <!-- MAND_scop_rearm json -->
- (engine) set _HP "{_HP} * 2" (O unit) <!-- MAND_scop_double_hp json -->
- (engine) +30% attack (owned units) — if {_HP} >= {+HP} <!-- MAND_scop_full_atk json -->

## AMYY — Amy — Jade Sun [JS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] |
| Elite Leader base | MDTK |

### Notes

- {Synergy} -> Any CO’s under {Faction} give Synergy bonus

### Statistics

- Hit: Quantum Theory
- Miss: Hawke

### Day-to-Day (D2D)

- [[+20% attack (owned @FLT units)]]
- [[Perfect Movement on REEF (owned units in Clear weather)]]
  - set _COST[REEF] 1

### Medallion — Quantum Alignment

- [[Perfect Movement on Hidden Tiles (owned units in Clear weather while owned medallion is active)]]

### Commander Zone (COZ)

- [[+10% negative luck (enemy non-@SLR units vs. owned veteran+ units)]]

### COP — EMP Surge [3*]

- [[+5% attack (owned @FLT units)]]
- [[+1 movement (owned @FLT units)]]
- [[+25% defense (owned @FLT and @VEH units)]]
- [[+1 outer range (owned @IND @VEH and @IND @FLT units)]]
- [[+10% luck (owned units)]]
- [[-5% luck (enemy units)]]

### SCOP — Photon Discharge [6*]

- [[+30% attack (owned @FLT units)]]
- [[+2 movement (owned @FLT units)]]
- [[+50% defense (owned @FLT and @VEH units)]]
- [[+2 outer range (owned @IND @VEH and @IND @FLT units)]]
- [[Counterattack disabled (enemy non-@SLR units)]]
- [[-30% attack (enemy non-@SLR units)]]

### Elite Leader — Heavycraft (from MDTK)

- [[BCRT movement (this unit)]]
- [[Gains @HVR and @FLT tags (this unit)]]
- [[Loses @THR and @TNK tags (this unit)]]

### Synergy

- DRAK: Hydration Agents [2*] +15
- WALT: Cosmology [1*] +10
- JARE: Atomisation [1*] +10
- Faction {JS} +5
- VONB: -10
- STUR: -20
- HAWK: -30

### Classic block (CW): what Amy plays in CWT until built

### Classic D2D

> Particularly adept with Jade Sun' signature units, she can command hovercraft units at optimal level. Reefs pose no problem for Amy's units. (120/100 hov, 1M cost reefs in clear weather)

- +20% attack (owned @HVR units) <!-- AMYY_d2d_hov_atk -->
- (engine) set _COST[REEF] 1 (O unit) — if {WEATHER:#CLEAR} * ({tgt:#@WTR} + {tgt:#@HVR} > 0) <!-- AMYY_d2d_reef_cost json -->

### Classic COP — EMP Surge [3*]

> Enemy non-infantry units become unreliable. Hovercraft units are strengthened, and they gain one extra movement and extended one range. (125/125 +1M +1R hov, +10%L, -5% enemy L)

- +5% attack (owned @HVR units) <!-- AMYY_cop_hov_atk -->
- +25% defense (owned @HVR units) <!-- AMYY_cop_hov_def -->
- +1 movement (owned @HVR units) <!-- AMYY_cop_hov_move -->
- +1 range (owned @HVR units) <!-- AMYY_cop_hov_range -->
- +10 luck (owned units) <!-- AMYY_cop_luck -->
- +5 bad luck (enemy non-@SLR units) <!-- AMYY_cop_enemy_luck -->

### Classic SCOP — Photon Discharge [6*]

> Enemy non-infantry units are weakened and cannot counterattack. Hovercraft units receive a firepower boost. (Enemy non-infs cannot counter and 0.7x atk)

- counterattack disabled (enemy non-@SLR units) <!-- AMYY_scop_no_counter -->
- -30% attack (enemy non-@SLR units) <!-- AMYY_scop_enemy_atk -->

## ANDY — Andy — Orange Star Army [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | APCR |

### Statistics

- Hit: Mechanics
- Miss: Waking up Early

### Day-to-Day (D2D)

> No standing day-to-day ability.

### Medallion — Tune-Up

- [[Free Repairs (owned units while owned medallion is active)]]

### Commander Zone (COZ)

- [[+1 HP heal (owned veteran+ units)]]

### COP — Hyper Repair [3*]

> Restores 2 HP to all units.

- heal 2 HP (owned units) <!-- ANDY_cop_heal -->

### SCOP — Hyper Upgrade [6*]

> Restores 5 HP to all units. Firepower +20% and movement +1 for all units.

- heal 5 HP (owned units) <!-- ANDY_scop_heal -->
- +20% attack (owned units) <!-- ANDY_scop_all_atk -->
- +1 movement (owned units) <!-- ANDY_scop_move -->
- [[{ +20 / +0 }% (owned units)]]

### Elite Leader — Repair Tank (from APCR)

> +1 HP repair for owned units next to this unit at the start of your turn.

- (engine) heal 1 HP (owned units at start of turn) — if ({tgt:_OWNER} = {ACTIVE}) * (1 - ({tgt:_ID} = {src:_ID})); target {"center":"self","expansion":"circle","radius":1,"level":"perfect"} <!-- ANDY_elite_repair json -->
- [[+1 HP Repair Heal (owned units within [1~1] range from this unit)]]

### Synergy

- EAGL: Air Lift [2*] +15
- MAXX: Power Wrench [1*] +10
- HAWK: Shaky Alliance [1*] +5
- NELL: +5
- SAMI: +5
- VONB: -10
- STUR: -30
- AIRA: A is for Average [1*] +10

### Quotes

- Power: I haven't even cranked the engine yet! / Pass me my wrench!! / I'm not giving up! / It's time for a tune-up! / Never give up, and never lose! I'm on my way! / I'm not worried! I can fix anything!
- Victory: We won! Wooooooohooo! / I can fix anything! / I did it! Did you see that!?
- Defeat: Oh, come on! / Next time I see you, you're in trouble!
- Swap: Time to roll up my sleeves! / If it needs fixing, I'm your man!
- Tag MAXX: ANDY: Let's do it, Max! | MAXX: Yeah! We'll break their lines like toothpicks! / ANDY: If it's a tag battle... | MAXX: We're the best!
- Tag EAGL: ANDY: Success! I'm ready for more! I can fight all day! | EAGL: Ha! Spoken like my true rival! / ANDY: We won! Yippee! | EAGL: Naturally. Only I can beat me. And I never do.
- Tag HAWK: ANDY: We won! | HAWK: Well fought. I can see why you beat me last time... / ANDY: Hey, we're friends now! Come on, let's shake! | HAWK: Er... No. Trusting is hard.

## ARTE — Artemis — Orange Star Army [OS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~0] |
| Elite Leader base | GNBT |

### Statistics

- Hit: Rainy days
- Miss: Tripping over his own feet

### Day-to-Day (D2D)

> Artemis' troops receive an attack bonus during rain. They suffer no vision penalty in rain.

- [[Rain, Acid Rain, and Thunderstorm immunity (owned units)]]
- [[+10% attack (owned units in rain, acid rain, and thunderstorm weather)]]

### Medallion — Great Deluge

- [[+1 duration for rain, acid rain, and thunderstorm weather (while medallion is active)]]

### Commander Zone (COZ)

- [[+20% defense (owned veteran+ units in rain, acid rain, and thunderstorm weather)]]

### COP — Flash Flood [4*]

- [[Thunderstorm weather (1 day)]]
- [[+15% attack (owned units in rain, acid rain, and thunderstorm weather)]]
- [[-0.35 HP damage per movement (enemy units)]]
- [[Vision disabled (enemy properties)]]

### SCOP — Torrential Rain [5*]

- [[Thunderstorm weather (1 day)]]
- [[+25% attack (owned units in rain, acid rain, and thunderstorm weather)]]
- [[-1 vision [min 0] (enemy units)]]
- [[Vision disabled (enemy properties)]]

### Elite Leader — Whirlpool (from GNBT)

- [[-1 HP damage (enemy units within [1~1] range from this unit)]]

### Synergy

- RACH: Ray of Hope [2*] +15
- JULI: Doublethink [2*] +10
- MINA: Kinship’s Bond [1*] +10
- NELL: +5
- OLAF: -10
- VONB: -10
- STUR: -20
- EMBE: -20
- NANA: [1*] +10
- OZZY: +5
- [[Dreadnaught: -20]]

### Classic block (CW): what Artemis plays in CWT until built

### Classic D2D

> Artemis' troops receive an attack bonus during rain. They suffer no vision penalty in rain.

- +10% attack (owned units in Rain weather) <!-- ARTE_d2d_rain_atk -->
- (engine) add_tag "IMMUNE_RAIN" (O unit) <!-- ARTE_d2d_rain_immune json -->

### Classic COP — Flash Flood [4*]

> Causes rain to fall. Enemies take damage if they move and as such, the more they move, the more damage is dealt.

- set weather to heavy Rain (all terrain) <!-- ARTE_cop_weather -->
- (engine) add _HP "0 - {TILES_MOVED} * 3.5" (E unit) <!-- ARTE_cop_flood json -->

### Classic SCOP — Torrential Rain [5*]

> Causes rain to fall. Enemies lose an additional one vision and cannot see their properties being captured. Firepower is increased.

- set weather to heavy Rain (all terrain) <!-- ARTE_scop_weather -->
- +15% attack (owned units in Rain weather) <!-- ARTE_scop_rain_atk -->
- -1 vision (enemy units) <!-- ARTE_scop_vision -->
- (engine) set _SHOW_CAPTURE[S] 0 (E player) <!-- ARTE_scop_hidecap json -->

## BILY — Billy — ? [BM]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] |
| Elite Leader base | LNDR |

### Notes

- While in debt, Build command is unavailable

### Statistics

- Hit: Yachts
- Miss: Shacks

### Day-to-Day (D2D)

- [[10000G. debt limit (owned player build and repairs)]]
- [[-50% income while in debt (owned properties)]]
- [[Set attack to [((owned funds - enemy funds) / 5000G.) * 5] (owned units)]]

### Medallion — Credit Line

- [[+50% income (owned properties while owned medallion is active)]]

### Commander Zone (COZ)

- [[+5% defense per 10000G. funds (owned veteran+ units)]]

### COP — Foreclosure [4*]

- [[20000G. debt limit (owned player build and repairs)]]
- [[+5% attack per 5000G. funds (owned units)]]
- [[Debt is split evenly among opponents (enemy players)]]
- [[Funds set to 0 end of turn (owned player)]]

### SCOP — Bankrupt [8*]

- [[30000G. debt limit (owned player build and repairs)]]
- [[+5% attack per 5000G. funds (owned units)]]
- [[+5% attack per 5000G. enemy funds (owned units)]]
- [[Debt is split evenly among opponents (enemy players)]]
- [[Funds set to 0 end of turn (owned player)]]

### Elite Leader — Contraband (from LNDR)

- [[+1 @GRD load capacity (this unit)]]

### Synergy

- COLI: Lost Boy [1*] +5
- SASH: Lost Girl [1*] +5
- VONB: -10
- STUR: -20

### Classic block (CW): what Billy plays in CWT until built

### Classic D2D

> Can go up to 10000G into debt, but can't build while in debt; repairs and builds can take him there. +5% attack per 5000G of his funds, -5% per 5000G of enemy funds.

- (engine) set _DEBT_LIMIT 10000 (O player) <!-- BILY_d2d_debt_limit json -->
- +[(({plr:_FUNDS} ^^ 0) / 5000 |_) * 5]% attack (owned units) <!-- BILY_d2d_own_funds -->
- +[0 - (((({sum:E:_FUNDS} / ({ENEMIES} ^^ 1)) ^^ 0) / 5000 |_) * 5)]% attack (owned units) <!-- BILY_d2d_enemy_funds -->

### Classic COP — Foreclosure [4*]

> +5% attack per 5000G of funds. Debt limit 20000G. At the end of the turn, his debt is split evenly among his enemies and his funds return to 0G.

- (engine) action (O unit) <!-- BILY_cop_replace_daily json -->
- +[(({plr:_FUNDS} ^^ 0) / 5000 |_) * 5]% attack (owned units) <!-- BILY_cop_own_funds -->
- (engine) set _DEBT_LIMIT 20000 (O player) <!-- BILY_cop_debt_limit json -->
- (engine) +[0 - ((0 - {src:_FUNDS}) / ({ENEMIES} ^^ 1) |_)] funds (enemy players at end of turn), 40 priority — if ({ACTIVE} = {src:_ID}) * ({src:_FUNDS} < 0) <!-- BILY_cop_hand_over_debt json -->
- (engine) set funds to 0 (owned players at end of turn), 60 priority — if ({ACTIVE} = {src:_ID}) * ({src:_FUNDS} < 0) <!-- BILY_cop_clear_debt json -->

### Classic SCOP — Bankrupt [8*]

> +5% attack per 5000G of funds and per 5000G of enemy funds. Debt limit 30000G. At the end of the turn, his debt is split evenly among his enemies and his funds return to 0G.

- (engine) action (O unit) <!-- BILY_scop_replace_daily json -->
- +[(({plr:_FUNDS} ^^ 0) / 5000 |_) * 5]% attack (owned units) <!-- BILY_scop_own_funds -->
- +[(((({sum:E:_FUNDS} / ({ENEMIES} ^^ 1)) ^^ 0) / 5000 |_) * 5)]% attack (owned units) <!-- BILY_scop_enemy_funds -->
- (engine) set _DEBT_LIMIT 30000 (O player) <!-- BILY_scop_debt_limit json -->
- (engine) +[0 - ((0 - {src:_FUNDS}) / ({ENEMIES} ^^ 1) |_)] funds (enemy players at end of turn), 40 priority — if ({ACTIVE} = {src:_ID}) * ({src:_FUNDS} < 0) <!-- BILY_scop_hand_over_debt json -->
- (engine) set funds to 0 (owned players at end of turn), 60 priority — if ({ACTIVE} = {src:_ID}) * ({src:_FUNDS} < 0) <!-- BILY_scop_clear_debt json -->

## BREN — Brenner — 12th Battalion [RF]

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | RECN |

### Statistics

- Hit: Life
- Miss: Dishonor

### Day-to-Day (D2D)

> { +5 / +15 }% (owned units). Owned temporary buildings repair and resupply: Stronghold ground units, Temp Airport air units, Temp Seaport sea units.

- +5% attack (owned units) <!-- BREN_d2d_all_atk -->
- +15% defense (owned units) <!-- BREN_d2d_all_def -->
- (engine) heal 2 HP (owned units at start of turn) — if {tile:#FORT} * {tile:owner} * {tgt:#@GRD} <!-- BREN_d2d_fort_heal json -->
- (engine) refill fuel (owned units at start of turn) — if {tile:#FORT} * {tile:owner} * {tgt:#@GRD} <!-- BREN_d2d_fort_resupply_fuel json -->
- (engine) refill ammo (owned units at start of turn) — if {tile:#FORT} * {tile:owner} * {tgt:#@GRD} <!-- BREN_d2d_fort_resupply_ammo json -->
- [[Repair and Resupply (Owned units on owned temporary properties)]]
  - Stronghold [STRG] repairs and resupplies Ground Units
  - Temp Airport [TAPT] repairs and resupplies Air Units
  - Temp Seaport [TSPT] repairs and resupplies Sea Units

### Medallion — Reinforce

- [[***{Cheat Death}*** If this unit is greater than 0.1 HP, it remains at 0.1 HP, ignoring destruction (owned units during owned powers)]]

### Commander Zone (COZ)

- [[+10% attack (owned veteran+ units)]]
- [[+30% defense (owned veteran+ units)]]
- [[Free Repairs (owned veteran+ units on owned properties)]]

### COP — First Aid [3*]

> { +0 / +20 }% (owned units). +1 HP heal (owned units, loaded ones too). +1 movement (owned loaded units).

- +20% defense (owned units) <!-- BREN_cop_all_def -->
- (engine) heal 1 HP (owned units) — if {tgt:_LOAD} = -1 <!-- BREN_cop_heal json -->
- (engine) heal 1 HP (owned units) — if {tgt:_LOAD} != -1 <!-- BREN_cop_heal_loaded json -->
- (engine) +1 movement (owned units) — if {tgt:_CARGO} > 0 <!-- BREN_cop_move_transport json -->
- [[+1 HP heal (owned units)]]
- [[+1 HP heal (owned units inside loaded units)]]
- [[+1 movement (owned loaded units)]]

### SCOP — Lifeline [7*]

> { +0 / +20 }% (owned units). +3 HP heal (owned units, loaded ones too). +2 movement (owned loaded units).

- +20% defense (owned units) <!-- BREN_scop_all_def -->
- (engine) heal 3 HP (owned units) — if {tgt:_LOAD} = -1 <!-- BREN_scop_heal json -->
- (engine) heal 3 HP (owned units) — if {tgt:_LOAD} != -1 <!-- BREN_scop_heal_loaded json -->
- (engine) +2 movement (owned units) — if {tgt:_CARGO} > 0 <!-- BREN_scop_move_transport json -->
- [[+3 HP heal (owned units)]]
- [[+3 HP heal (owned units inside loaded units)]]
- [[+2 movement (owned loaded units)]]

### Elite Leader — IFV (from RECN)

> APC defense; carries 1 foot soldier; +100% capture rate.

- [[+1 @FOT load capacity (this unit)]]
- [[APCR defense (this unit)]]
- [[+100% capture rate (this unit)]]

### Synergy

- LINN: Heartbreak [3*] +30
- WILL: Mentorship [1*] +10

### Quotes

- Power: Launch search-and-rescue operations. Nobody gets left behind! / Ready the troops. It's time to attack! / We have to tend to the wounded. / You fought hard out there, but we've got a long road ahead of us. / Everyone gets out of here alive. / Heads up, soldiers! We will survive this!
- Victory: The world ends, but war rages on... / Never take me for a fool. / Attend to the wounded!
- Defeat: Fall back! Get the wounded out first! / We lost the battle... but not our people.
- Swap: I'll take it from here. Stay together! / Brenner here. Nobody gets left behind.

## BUGG — Bug — Black Hole [BH]

| Field | Value |
|---|---|
| CO Zone | [0~0] |
| Elite Leader base | SUBM |

### Statistics

- Hit: Basement
- Miss: Outdoors

### Day-to-Day (D2D)

> Earns 10% of the income of every neutral property. Owned units on neutral properties are resupplied.

- +[({count:A:#@PROP} - {count:O:#@PROP} - {count:F:#@PROP} - {count:E:#@PROP}) * {INCOME_RATE} / 10 |_] funds (owned players at start of turn) <!-- BUGG_d2d_neutral_income -->
- (engine) refill fuel (owned units at start of turn) — if {tile:#@PROP} * ({tile:_OWNER} < 0) <!-- BUGG_d2d_neutral_resupply_fuel json -->
- (engine) refill ammo (owned units at start of turn) — if {tile:#@PROP} * ({tile:_OWNER} < 0) <!-- BUGG_d2d_neutral_resupply_ammo json -->
- [[+10% income (neutral properties)]]
- [[Resupply (owned units on neutral properties)]]

### Medallion — DDOS

- [[+10% income (enemy properties while owned medallion is active)]]

### Commander Zone (COZ)

- [[Repair (owned veteran+ units on neutral and enemy properties)]]

### COP — Power Surge [2*]

> Enemy units can't capture. Enemy properties other than HQs with under 11 capture points turn neutral.

- (engine) set _CAPTURE_RATE 0 (E unit) <!-- BUGG_cop_no_capture json -->
- (engine) set _OWNER -1 (E property) — if (1 - {tgt:#HQTR}) * ({tgt:_CAPTURE} < 11) <!-- BUGG_cop_neutralize json -->
- [[Capture disabled (enemy units)]]
- [[Transform to neutral property (enemy non-HQTR properties under 11 capture points)]]

### SCOP — Circuit Breaker [6*]

> Can use any property as his own; all properties count as neutral for calculations. Enemy properties other than HQs with under 20 capture points turn neutral.

- (engine) set _OWNER -1 (E property) — if (1 - {tgt:#HQTR}) * ({tgt:_CAPTURE} < 20) <!-- BUGG_scop_neutralize json -->
- [[Can build owned units (on enemy properties)]]
- [[Counts as neutral properties for calculations (enemy properties)]]
- [[Transform to neutral property (enemy non-HQTR properties under 20 capture points)]]

### Elite Leader — Trojan Horse (from SUBM)

- [[+2 @GRD load capacity (this unit)]]
- [[Can only load/unload while surfaced (this unit)]]

### Synergy

- Faction {BH} +5

### Quotes

- Power: Y0u'r3 m1n3! / t1m3 70 d1v1d3 3v3ry7h1n9 8y 0! / c4n y0u und3r574nd 7h15? / i'll 8y73 un71l y0u'r3 8175
- Victory: all y0ur 8453 4r3 83l0n9 70 u5!
- Defeat: p0w3r 0/=/=
- Swap: 1'm 1n. / 4cc355 9r4n73d!

## CARL — Carla — ? [RC]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | AAIR |

### Notes

- Incendiary Rounds set defending unit tiles on fire after combat

### Statistics

- Hit: Skydiving
- Miss: Energy Drinks

### Day-to-Day (D2D)

- [[-1 daily fuel (owned @GRD units)]]
- [[Destroy unit if (owned @GRD unit fuel < 0)]]
- [[+20% attack (owned repaired units)]]

### Medallion — Pit Stop

- [[Resupply and Repair (owned units within [0~3] range from owned @SKY or @TRD units when owned power is activated while owned medallion is active)]]

### Commander Zone (COZ)

- [[+2 daily fuel (owned veteran+ units)]]
- [[+10% HP repair heal (owned veteran+ units on owned properties)]]

### COP — Horsepower [3*]

- [[Resupply (owned units within [1~1] range from owned @SKY or @TRD units)]]
- [[+1 movement (owned @SKY or @TRD units)]]
- [[+20% attack (owned repaired units)]]

### SCOP — Hybrid Eccentric [7*]

- [[Resupply (owned units within [1~1] range from owned @SKY or @TRD units)]]
- [[+2 movement (owned @SKY or @TRD units)]]
- [[+20% attack (owned repaired units)]]
- [[+20% defense (owned repaired units)]]

### Elite Leader — Hot Rod (from AAIR)

- [[Incendiary Rounds (this unit)]]
- [[+1 movement (this unit)]]

### Synergy

- ANDY: Hybrid Synergy [2*] +30
- VONB: -10
- STUR: -20

### Classic block (CW): what Carla plays in CWT until built

### Classic D2D

> Land units use 1 extra fuel per day and are destroyed if their fuel drops below 0. Repaired units gain +20% attack.

- (engine) add _FUEL_DAILY "1" (O unit) — if {tgt:#@GRD} <!-- CARL_d2d_fuel json -->
- (engine) +20% attack (owned units) — if {_REPAIRED} <!-- CARL_d2d_repaired_atk json -->
- (engine) set -FUEL "-99" (O unit) — if {tgt:#@GRD} <!-- CARL_d2d_fuel_min json -->
- (engine) set HP to 0 (owned units at start of turn), 60 priority — if {tgt:#@GRD} * ({_FUEL} < 0) <!-- CARL_d2d_fuel_destroy json -->

### Classic COP — Horsepower [3*]

> Units next to vehicle or air units are fully resupplied. +1 move for tread and air units. Repaired units gain +20% attack.

- (engine) refill fuel (owned units) — if ({count:O:#@VEH:near(tgt,1)} + {count:O:#@SKY:near(tgt,1)} - {tgt:#@VEH} - {tgt:#@SKY}) > 0 <!-- CARL_cop_refuel json -->
- (engine) refill ammo (owned units) — if ({count:O:#@VEH:near(tgt,1)} + {count:O:#@SKY:near(tgt,1)} - {tgt:#@VEH} - {tgt:#@SKY}) > 0 <!-- CARL_cop_rearm json -->
- +1 movement (owned @THR or @SKY units) <!-- CARL_cop_move -->
- (engine) +20% attack (owned units) — if {_REPAIRED} <!-- CARL_cop_repaired_atk json -->

### Classic SCOP — Hybrid Eccentric [7*]

> Units next to vehicle or air units are fully resupplied. +2 move for tread and air units. Repaired units gain +20% attack and +20% defense.

- (engine) refill fuel (owned units) — if ({count:O:#@VEH:near(tgt,1)} + {count:O:#@SKY:near(tgt,1)} - {tgt:#@VEH} - {tgt:#@SKY}) > 0 <!-- CARL_scop_refuel json -->
- (engine) refill ammo (owned units) — if ({count:O:#@VEH:near(tgt,1)} + {count:O:#@SKY:near(tgt,1)} - {tgt:#@VEH} - {tgt:#@SKY}) > 0 <!-- CARL_scop_rearm json -->
- +2 movement (owned @THR or @SKY units) <!-- CARL_scop_move -->
- (engine) +20% attack (owned units) — if {_REPAIRED} <!-- CARL_scop_repaired_atk json -->
- (engine) +20% defense (owned units) — if {_REPAIRED} <!-- CARL_scop_repaired_def json -->

## CARM — Carmen — Amber Blaze Mercenary [AB]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~0] |
| Elite Leader base | ACAR |

### Notes

- Frozen Morale Bar does not gain or lose any charge until effect wears off

### Statistics

- Hit: Geography
- Miss: Red Hands

### Day-to-Day (D2D)

- [[+30% attack (owned units vs. enemy units on any property)]]

### Medallion — Architecture

- [[+50% capture rate (owned @SLR units while owned medallion is active)]]

### Commander Zone (COZ)

- [[+20% defense (owned veteran+ units on properties)]]

### COP — Metropolitan [2*]

- [[+20% attack (owned units vs. enemy units on any property)]]
- [[Freeze morale bar (enemy players)]]

### SCOP — Callous Conquer [5*]

- [[+50% attack (owned units vs. enemy units on any property)]]
- [[Transform to owned CITY tile (random non-occupied enemy CITY property)]]
- [[Set Property minimum movement cost to 0 (all properties)]]
- [[Set Property movement cost to 0 (owned units)]]

### Elite Leader — Alexandria (from ACAR)

- [[Can now load/unload 2 @GRD and @SKY owned units]]
- [[Repairs and Resupply (owned units loaded into this unit)]]

### Synergy

- YUKI: Perceivable Opaque [2*] +20
- ERIC: +5
- EDWA: +5
- VONB: -10
- KANB: -15
- SONJ: -15
- STUR: -20

### Classic block (CW): what Carmen plays in CWT until built

### Classic D2D

> Carmen's extensive knowledge of the layout of various cities gives her troops an attack boost when attacking an enemy on a property. (130/100 vs on-prop)

- +30% attack (owned units vs. enemy units on @PROP) <!-- CARM_d2d_prop_atk -->

### Classic COP — Metropolitan [2*]

> Enemy power gauges do not charge. Firepower increases even further when attacking an enemy on a property. (No enemy charge, 150/100 vs on-prop)

- (engine) set _CHARGE_RATE 0 (E player) <!-- CARM_cop_no_charge json -->
- +20% attack (owned units vs. enemy units on @PROP) <!-- CARM_cop_prop_atk -->

### Classic SCOP — Callous Conquer [5*]

> Carmen seizes control of a city. Properties do not cost any movement to traverse. Firepower greatly increases when attacking an enemy on a property. (Seize city, 0 M cost on props, 180/100 vs on-prop)

- (engine) set _OWNER "{plr:_ID}" (E property) — if {tgt:#CITY}; target {"center":"chosen","expansion":"circle","radius":0,"level":"perfect"} <!-- CARM_scop_seize json -->
- (engine) set _COST[@PROP] 1 (O unit) <!-- CARM_scop_prop_cost json -->
- +50% attack (owned units vs. enemy units on @PROP) <!-- CARM_scop_prop_atk -->

## CARR — Carrie — Jade Sun [JS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~1] |
| Elite Leader base | BKBM |

### Statistics

- Hit: Commando Crisis
- Miss: Bullies

### Day-to-Day (D2D)

- [[+10% attack (owned units vs. enemy units of the same type [@SKY @GRD @WTR])]]

### Medallion — Tinkerbell

- [[+30% attack (owned units vs. enemy exact match unit type while owned medallion is active)]]

### Commander Zone (COZ)

- [[+20% defense (owned veteran+ units vs. enemy units of the same type [@SKY @GRD @WTR])]]

### COP — Engine Restart [4*]

- [[Reanimate (targeting top 20% [0~0] range [highest cost * HP/100] owned units)]]

### SCOP — Critical Malfunction [7*]

- [[Stun (targeting random 50% [0~0] range enemy units)]]

### Elite Leader — Firebull (from BKBM)

- [[Spreads fire [0~3] range where this unit is destroyed]]

### Synergy

- DRAK: Hydration Agents [2*] +15
- WALT: Cosmology [1*] +10
- JARE: Atomisation [1*] +10
- Faction {JS} +5
- VONB: -10
- STUR: -20
- KOSH: Otaku Attack [1*] +10
- AMYY: +5
- HACH: +5
- SONJ: +5
- NELL: -10
- FLAK: -10
- JUGG: -10
- RACH: -15

### Classic block (CW): what Carrie plays in CWT until built

### Classic D2D

> Units receive a firepower boost when attacking an enemy of the same domain (ground, sea or air). (110/100 vs same type)

- (engine) +10% attack (owned units in combat) — if ({att:#@GRD} * {def:#@GRD} + {att:#@WTR} * {def:#@WTR} + {att:#@SKY} * {def:#@SKY} > 0) * {att:owner} * (1 - {IS_COUNTER}) <!-- CARR_d2d_same_type json -->

### Classic COP — Engine Restart [4*]

> Engine performance is put into high gear, allowing her most expensive units to receive orders twice. (20% most expensive reanimation)

- reanimate (owned units) <!-- CARR_cop_reanimate_acted+CARR_cop_reanimate_moved -->

### Classic SCOP — Critical Malfunction [7*]

> Half of opponent's units become paralyzed. (Half enemy units paralyzed)

- stun (enemy units) <!-- CARR_scop_stun -->

## CASS — Cassidy — Noir Enigma [NE]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | TCTR |

### Statistics

- Hit: Statistics
- Miss: Probability

### Day-to-Day (D2D)

- [[0.25 HP damage per used ammo (owned units targeting defending [0~0] range enemy units)]]
- [[Set 50% remaining ammo Resupply [rounded up] (this player start of turn)]]

### Medallion — Arts and Crafts

- [[Primary weapons expend no ammo (allied units while owned medallion is active)]]

### Commander Zone (COZ)

- [[Enemy Primary weapons expend 2x ammo (enemy units vs. owned veteran+ units)]]

### COP — Number Crunching [3*]

- [[Ammo set to 0 (enemy units vs. owned units after attacking)]]
- [[Resupply disabled (enemy properties)]]

### SCOP — Spreadsheet Scramble [7*]

- [[Units can fire primary weapon with 0 ammo (owned units)]]
- [[+5% attack per used ammo (owned units)]]
- [[+1 HP heal per used ammo (owned units)]]
- [[Lose 1 ammo per 15% damage taken until depleted (owned units)]]

### Elite Leader — Abacus Transport (from TCTR)

- [[+1 @FOT load capacity (this unit)]]
- [[+1 movement (this unit)]]
- [[-1 movement per loaded unit (this unit)]]

### Synergy

- ALXS: Diamond and Sapphire [2*] +15
- XAVI: Hidden Agendas [1*] +10
- VARL: Decisive Ambush [1*] +5
- VARL: Decisive Ambush [1*] +5
- VONB: -10
- STUR: -20
- JESS: -20
- THAN: Decisive Ambush [1*] +10

### Classic block (CW): what Cassidy plays in CWT until built

### Classic D2D

> As Cassidy's units spend ammo, their effectiveness in battle increases. However, her resupplying skills are poor and cannot completely restore ammo. (0.25HP dmg per ammo under max, half resupply)

- (engine) add _DMG "({att:d_AMMO[1]} - {att:_AMMO[1]}) * 2.5" (O unit) — if {att:_AMMO[1]} >= 0 <!-- CASS_d2d_ammo_dmg json -->
- (engine) add %RESUPPLY "-50" (O unit) <!-- CASS_d2d_resupply json -->

### Classic COP — Number Crunching [3*]

> Attacks with primary weapons deplete enemy ammunition stocks. (Atks deplete all enemy ammo and cannot resupply)

- (engine) set ammo to 0 (enemy units) — if ({def:_AMMO[1]} > 0) * ({att:#@DIR} + {att:#@IND} > 0); bucket "postCombat" <!-- CASS_cop_drain_ammo json -->
- (engine) add %RESUPPLY "-100" (E unit) <!-- CASS_cop_no_resupply json -->

### Classic SCOP — Spreadsheet Scramble [7*]

> As ammo is spent, HP is restored and they receive firepower boosts. Instead of taking damage, units lose ammo instead. No ammo is spent when attacking. (+5 atk +1HP used ammo, 1.5HP = 1 ammo, no ammo use)

- (engine) +[({d_AMMO[1]} - {_AMMO[1]}) * 5]% attack (owned units) — if {_AMMO[1]} >= 0 <!-- CASS_scop_ammo_atk json -->
- (engine) add _HP "({d_AMMO[1]} - {_AMMO[1]}) * 10" (O unit) — if {_AMMO[1]} >= 0 <!-- CASS_scop_heal json -->
- (engine) +[0 - ({DMG} / 15 |^)] ammo (owned units), 40 priority — if {_AMMO[1]} > 0; bucket "applyDamage" <!-- CASS_scop_dmg_to_ammo json -->
- (engine) set _DMG "0" (O unit) — if {d_AMMO[1]} > 0 <!-- CASS_scop_dmg_absorb json -->
- (engine) +1 ammo (owned units) — if {att:_AMMO[1]} >= 0; bucket "postCombat" <!-- CASS_scop_no_ammo_use json -->

## CAUL — Caulder — Intelligent Defense Systems [GS]

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | BKBM |

### Statistics

- Hit: Experiments
- Miss: Ethics

### Day-to-Day (D2D)

> { +20 / +20 }% (owned units). +1 HP heal at the start of each turn (owned units). His morale bar doesn't grow his zone.

- +20% attack (owned units) <!-- CAUL_d2d_all_atk -->
- +20% defense (owned units) <!-- CAUL_d2d_all_def -->
- heal 1 HP (owned units at start of turn) <!-- CAUL_d2d_heal -->
- [[+1 HP Repair Heal (owned units)]]
- [[CO Bar Zone Expansion Disabled]]

### Medallion — Eureka Spores

- [[+2 HP Repair Heal (owned units while medallion is active)]]

### Commander Zone (COZ)

- [[+50% attack (owned veteran+ units)]]
- [[+50% defense (owned veteran+ units)]]
- [[+2 HP Repair Heal (owned veteran+ units)]]

### SCOP — Doomed Experiment [10*]

> +3 HP heal (owned units). -3 HP damage (enemy units).

- heal 3 HP (owned units) <!-- CAUL_scop_heal -->
- -3 HP damage (enemy units) <!-- CAUL_scop_mapdmg -->
- [[Acid Rain (1 day)]]
- [[+3 HP Repair Heal (owned units)]]

### COP — [[none]] [0*]

- [[So powerful, he doesn’t need a CO Power]]

### Elite Leader — Creeper (from BKBM)

> Free repairs; heals owned units 5 HP in range 0-2 when destroyed or deleted.

- free repairs (this unit) <!-- CAUL_elite_free_repair -->
- [[Deleting or destroying this unit creates:]]
  - 1 [0~2] range 5 HP heal explosion on that spot (affects owned units)

### Synergy

- TABI: Weathervane [2*] +20

### Quotes

- Power: This new weapon... how does it work in battle? / Time for a new experiment. / This poison... how do you feel when I use it? / Prepare to be part of my new experiment. / Science doesn't need rules. We want to get further in development. / Fascinating.
- Victory: Many thanks. That was very enlightening. / Death and destruction... How fascinating! / These results are satisfactory.
- Defeat: Well, I'll lose, but I learned how you fear me. / No. I don't want to lose. I didn't want to find out what dying is like.
- Swap: You fear to use those weapons. I don't... / Now I can do more research.

## COLD — Coldsteel — ? [BH]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] |
| Elite Leader base | ARTY |

### Statistics

- Hit: Nine Inch Nails
- Miss: Max

### Day-to-Day (D2D)

> +1 move (owned TANK, ARTY, and BCTR units) +10% attack (owned TANK, ARTY, and BCTR units) -10% attack (owned non-transport units)

- [[+1 movement (owned TANK or ARTY or BCTR units)]]
- [[+10% attack (owned non-@SLR units <= 10000G. cost)]]
- [[-10% attack (owned non-@TRN units)]]

### Medallion — Lightweight

- [[+20% defense (owned units <= 10000G. cost while owned medallion is active)]]

### Commander Zone (COZ)

- [[+20% defense (owned non-@SLR veteran+ units <= 10000G)]]

### COP — Blitz [2*]

- [[+2 movement (owned TANK or ARTY or BCTR units)]]
- [[+10% attack (owned non-@SLR units <= 10000G. cost)]]

### SCOP — Breakthrough [6*]

- [[+3 movement (owned TANK or ARTY or BCTR units)]]
- [[+40% attack (owned non-@SLR units <= 10000G. cost)]]

### Elite Leader — Blitzrieg (from ARTY)

- [[-1 inner range (this unit)]]
- [[Can counterattack (this unit)]]

### Synergy

- Faction {BH} +5
- MAXX: -20

### Classic block (CW): what Coldstl plays in CWT until built

### Classic D2D

> +1 move (owned TANK, ARTY, and BCTR units) +10% attack (owned TANK, ARTY, and BCTR units) -10% attack (owned non-transport units)

- +1 movement (owned TANK or ARTY or BCTR units) <!-- COLD_d2d_tab_move -->
- +10% attack (owned TANK or ARTY or BCTR units) <!-- COLD_d2d_tab_atk -->
- -10% attack (owned non-@TRN units) <!-- COLD_d2d_other_atk -->

### Classic COP — Blitz [2*]

> +2 move (owned TANK, ARTY, and BCTR units)

- +2 movement (owned TANK or ARTY or BCTR units) <!-- COLD_cop_tab_move -->

### Classic SCOP — Breakthrough [6*]

> +3 move (owned TANK, ARTY, and BCTR units) +40% attack (owned TANK, ARTY, and BCTR units)

- +3 movement (owned TANK or ARTY or BCTR units) <!-- COLD_scop_tab_move -->
- +40% attack (owned TANK or ARTY or BCTR units) <!-- COLD_scop_tab_atk -->

## COLI — Colin — Blue Moon Army [BM]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | INFT |

### Statistics

- Hit: Olaf and Grit
- Miss: Black Hole

### Day-to-Day (D2D)

> Deployment costs -20%, but all units -10% firepower and defense.

- -20% unit cost (owned units) <!-- COLI_d2d_cost -->
- -10% attack (owned units) <!-- COLI_d2d_all_atk -->
- -10% defense (owned units) <!-- COLI_d2d_all_def -->
- [[-20% deployment costs (owned units)]]

### Medallion — Screw the Rules

- [[+25% deployment funds (this player during owned powers when medallion is active)]]

### Commander Zone (COZ)

- [[Disables Negative D2D effects (owned veteran+ units)]]

### COP — Gold Rush [2*]

> Funds +25%.

- +[{tgt:_FUNDS} * 0.25] funds (owned players) <!-- COLI_cop_funds -->
- [[+25% deployment funds (this player)]]

### SCOP — Power of Money [6*]

> All units +1% firepower for every 300G of current funds.

- +[{plr:_FUNDS} / 300 |_]% attack (owned units) <!-- COLI_scop_atk -->
- [[{ +1 / +0 }% per 300G current funds (owned units)]]

### Elite Leader — Partisan (from INFT)

> Infinite incendiary ammo; +20% income from the owned property it stands on.

- +20% income (owned properties) <!-- COLI_elite_income -->
- [[Secondary Weapon Incendiary ammo (this unit)]]
- [[+20% income (owned property occupied by this unit)]]

### Synergy

- SASH: Trust Fund [3*] +30
- OLAF: +5
- GRIT: +5
- LASH: -10
- VONB: -10
- STUR: -20
- EDWA: Business School [1*] +10

### Quotes

- Power: Let me show you the power of money! / This is not a drill... I won't give up so easily! / People of Blue Moon!  I need your help! / I'll give it everything I've got! / You're not getting away with this! / I'll show you what I can do!
- Victory: I w-won! Whew! / I'll win if I try my best! / Whew... I won! I really won!
- Defeat: If only Commander Olaf were here... / Wait till I tell my sis! Then you'll be sorry!
- Swap: Let me do the buying! / I'll give it my all!
- Tag SASH: COLI: If I lose, Sasha will flip out! She's so stressed! | SASH: Did you say something? ...I didn't think so. / COLI: H-how was that, Sis? | SASH: Meh. Not great. I can do better.

## CONR — Conrad — Green Earth Army [GE]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~0] |
| Elite Leader base | MISS |

### Statistics

- Hit: Techno
- Miss: Blackouts

### Day-to-Day (D2D)

- [[Luck disabled (owned units)]]
- [[[0.5 * remaining HP / 100] HP damage (owned unit vs. enemy defending unit)]]
- [[+0.1 HP damage per owned unit vision covering defending enemy unit (owned unit vs. enemy defending unit)]]
- [[-20% counterattacks (owned units)]]

### Medallion — Overflow Assault

- [[+2 vision (owned units while medallion is active)]]

### Commander Zone (COZ)

- [[5 HP damage (defending enemy unit vs. owned veteran+ unit only if they attacked first this turn)]]

### COP — Calculated Strike [3*]

- [[+1 vision (owned units)]]
- [[+0.4 HP damage per owned unit vision covering defending enemy unit (owned unit vs. enemy defending unit)]]

### SCOP — Precision Assault [7*]

- [[+8% luck per enemy unit (owned units)]]
- [[+0.2 HP damage per owned unit vision covering defending enemy unit (owned unit vs. enemy defending unit)]]
- [[+0.1 HP damage for each attacking unit HP damage over 100% previous combat (owned attacking unit vs. enemy defending unit each combat)]]

### Elite Leader — Sightline (from MISS)

- [[2x vision range (this unit)]]

### Synergy

- PETE: Show of Skill [1*] +10
- HAWK: -10
- FALC: -10
- SKYE: -10
- VONB: -10
- STUR: -20
- SONJ: Master Plan [1*] +10

### Classic block (CW): what Conrad plays in CWT until built

### Classic D2D

> Damage estimations show exact damage to be dealt. Firepower increases as more units are within vision range. Weak counters. (HP/2 extra dmg, +0.1 dmg per unit within vision)

- force luck to 0 (owned units) <!-- CONR_d2d_no_pos_luck -->
- force bad luck to 0 (owned units) <!-- CONR_d2d_no_neg_luck -->
- (engine) add _DMG "({att:_HP} / 10 |^) / 2" (O unit) — target {"center":"att","expansion":"circle","radius":0,"level":"perfect"} <!-- CONR_d2d_fixed_bonus json -->
- (engine) add _DMG "1 * {count:A:*:in_vision}" (O unit) — target {"center":"att","expansion":"circle","radius":0,"level":"perfect"} <!-- CONR_d2d_vision_bonus json -->
- -10% counterattack damage (owned units) <!-- CONR_d2d_weak_counters -->

### Classic COP — Calculated Strike [3*]

> Unit vision is extended. Firepower rises even higher as more units are within vision range. (+1V, additional .5 dmg per unit in vision)

- +1 vision (owned units) <!-- CONR_cop_vision -->
- (engine) add _DMG "5 * {count:A:*:in_vision}" (O unit) — target {"center":"att","expansion":"circle","radius":0,"level":"perfect"} <!-- CONR_cop_vision_bonus json -->

### Classic SCOP — Precision Assault [7*]

> Firepower is greatly increased, however effectiveness drops as more orders are issued. (+8%L per enemy unit, excess L is used for next attack, +0.3 dmg per unit in vision)

- force luck to [8 * {count:E:*} + {_LUCK_CARRY}] (owned units), 60 priority <!-- CONR_scop_luck -->
- (engine) set _LUCK_CARRY "({DMG} - {DMG_DEALT}) ^^ 0" (O unit) — target {"center":"att","expansion":"circle","radius":0,"level":"perfect"} <!-- CONR_scop_luck_carry json -->
- (engine) add _DMG "2 * {count:A:*:in_vision}" (O unit) — target {"center":"att","expansion":"circle","radius":0,"level":"perfect"} <!-- CONR_scop_vision_bonus json -->

## CROL — Caroline — ? [UW]

| Field | Value |
|---|---|
| CO Zone | [0~3] |
| Elite Leader base | ATNK |

### Statistics

- Hit: Cloverfields
- Miss: Dead Plants

### Day-to-Day (D2D)

> Enemy units have -10% negative luck.

- +10 bad luck (enemy units) <!-- CROL_d2d_negluck -->

### Medallion — Pot of Gold

- [[+20 bad luck (enemy units while medallion is active)]]

### Commander Zone (COZ)

- [[-5 Base Damage from attacks (min 0) (owned veteran+ unit vs. enemy units)]]

### COP — Shamrock [4*]

> -30% negative luck (enemy units).

- +30 bad luck (enemy units) <!-- CROL_cop_negluck -->

### SCOP — Four Leaf Clover [6*]

> -70% negative luck (enemy units).

- +70 bad luck (enemy units) <!-- CROL_scop_negluck -->

### Elite Leader — Leprechaun (from ATNK)

- [[-20% luck (enemy units vs. this unit)]]

### Synergy

- RACH: Windfall [3*] +30
- ANDY: +5
- SAMI: +5
- MAXX: +5
- VONB: -10
- STUR: -20

### Quotes

- Power: Feeling lucky? I didn't think so! / A little shamrock magic, coming right up! / Fortune smiles on me. You? Not so much. / Four leaves, zero chances for you! / Better check your pockets. Your luck just ran off! / Bad day to be my enemy, isn't it?
- Victory: Luck of the draw! ...My draw, anyway. / There's a pot of gold at the end of every battle! / Told you the clovers never lie!
- Defeat: Even a four-leaf clover wilts sometimes... / My luck finally ran dry...
- Swap: Let me bring a little luck to this fight! / Time to find my clover!

## DEEJ — Deejus — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Deejus plays in CWT until built

### Classic D2D

> (+10/+10) (owned INFT, RECN and ARTY units) +1 movement (owned RECN and transport units) +10% defense (owned RECN and transport units) -30% attack (owned MECH, NTNK and RCKT units)

- +10% attack (owned INFT or RECN or ARTY units) <!-- DEEJ_d2d_ira_atk -->
- +10% defense (owned INFT or RECN or ARTY units) <!-- DEEJ_d2d_ira_def -->
- +1 movement (owned RECN or @TRN units) <!-- DEEJ_d2d_rt_move -->
- +10% defense (owned RECN or @TRN units) <!-- DEEJ_d2d_rt_def -->
- -30% attack (owned MECH or NTNK or RCKT units) <!-- DEEJ_d2d_weak -->

### Classic COP — Infantry Wall [2*]

> +40% defense (owned INFT units)

- +40% defense (owned INFT units) <!-- DEEJ_cop_inft_def -->

### Classic SCOP — Move Planner [5*]

> First strike counterattacks (owned units) +50% positive luck (owned units) +1 vision (owned units)

- counterattacks first (owned units) <!-- DEEJ_scop_first_strike -->
- +50 luck (owned units) <!-- DEEJ_scop_luck -->
- +1 vision (owned units) <!-- DEEJ_scop_vision -->

## DRAK — Drake — Green Earth Army [GE]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | GNBT |

### Statistics

- Hit: The Sea
- Miss: Heights

### Day-to-Day (D2D)

> Immune to rain. Naval units +10% firepower, +5% defense and +1 movement. Air units -30% firepower.

- (engine) add_tag "IMMUNE_RAIN" (O unit) <!-- DRAK_d2d_rain_immune json -->
- +10% attack (owned @WTR units) <!-- DRAK_d2d_naval_atk -->
- +5% defense (owned @WTR units) <!-- DRAK_d2d_naval_def -->
- +1 movement (owned @WTR units) <!-- DRAK_d2d_naval_move -->
- -30% attack (owned @SKY units) <!-- DRAK_d2d_air_atk -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Tsunami [4*]

> Deals 1 HP damage to all enemy units and halves their fuel.

- -1 HP damage (enemy units) <!-- DRAK_cop_damage -->
- halve fuel (enemy units) <!-- DRAK_cop_halve_fuel -->

### SCOP — Typhoon [7*]

> Causes heavy rain for 1 day, deals 2 HP damage to all enemy units and halves their fuel.

- set weather to heavy Rain (all terrain) <!-- DRAK_scop_weather -->
- -2 HP damage (enemy units) <!-- DRAK_scop_damage -->
- halve fuel (enemy units) <!-- DRAK_scop_halve_fuel -->

### Elite Leader — Frigate (from GNBT)

> Ballistic primary 0-3 with 3 ammo and Artillery damage; +7% Light Rain chance.

### Synergy

- EAGL: Stormwatch [1*] +10
- TEMP: Hailstorm [1*] +10
- AMYY: Unwavering Debt [1*] +10

### Quotes

- Power: Panic is for landlubbers! / Prepare to be washed away! / Time to show you how we do things at sea! / Wave good-bye to your troops! / Can't you just feel the riptide washing you out to open sea? / Drake is taking the helm!
- Victory: I'm just glad I survived that... / That was some rough sailing! / Blow me down... we finally won.
- Defeat: A job well done! You've beaten me. / Curses! I've been defeated. Time to hoist sail and flee!
- Swap: Slow down, matey. What's the rush? / I've got to toughen up by the next turn!
- Tag EAGL: DRAK: You're really tough, Eagle. You make me feel safe. | EAGL: What? Hey, don't be so weird. You helped too! / DRAK: Whew! I was on pins and needles that whole time! | EAGL: Just as I thought... No one can beat us.

## DRKV — Drakov — ? [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Pillaging
- Miss: Turnips

### Day-to-Day (D2D)

> Units on properties repair +2 HP, at half cost, on any property whose repair type matches. Enemy properties under his units give no income.

- (engine) add %REPAIR_PCT 100 (O unit) — if {tile:#@PROP} <!-- DRKV_d2d_repair json -->
- (engine) add %REPAIR_COST -50 (O unit) <!-- DRKV_d2d_repair_cost json -->
- (engine) set _REPAIR_ANY 1 (O player) <!-- DRKV_d2d_repair_any json -->
- (engine) set _INCOME 0 (E property) — if {count:O:*:near(tgt,0)} <!-- DRKV_d2d_no_income json -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Bloodbath [4*]

> -1 movement and -50% remaining fuel (enemy non-soldier units). -1 primary ammo (enemy units).

- -1 movement (enemy non-@SLR units) <!-- DRKV_cop_move -->
- halve fuel (enemy non-@SLR units) <!-- DRKV_cop_fuel -->
- (engine) add _AMMO[1] -1 (E unit) — if {_AMMO[1]} > 0 <!-- DRKV_cop_ammo json -->

### SCOP — Bathe in Blood [7*]

> Gains the income of each property his units stand on. -2 movement and -50% remaining fuel (enemy non-soldier units). Primary ammo drops to 1 (enemy units).

- +[{sum:A:d=INCOME:occupied(O)} * {INCOME_RATE} / 1000 |_] funds (owned players) <!-- DRKV_scop_income -->
- -2 movement (enemy non-@SLR units) <!-- DRKV_scop_move -->
- halve fuel (enemy non-@SLR units) <!-- DRKV_scop_fuel -->
- (engine) set _AMMO[1] 1 (E unit) — if {_AMMO[1]} > 1 <!-- DRKV_scop_ammo json -->

### Quotes

- Power: Take everything that isn't nailed down! / Leave them nothing! Not a drop of fuel, not a single shell! / Their supplies are ours now! / The plunder begins! / Bleed them dry! / To the victor go the spoils, and I intend to win!
- Victory: Spoils of war, all mine! / Strip this field clean! / Nothing left for you but turnips.
- Defeat: Retreat! And grab whatever you can carry! / Bah! Not even worth the loot...
- Swap: My turn to plunder! / Raiders, follow me!

## EAGL — Eagle — Green Earth Army [GE]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | STLH |

### Statistics

- Hit: Lucky Goggles
- Miss: Swimming

### Day-to-Day (D2D)

> Air units +15% firepower, +10% defense and use 2 less fuel a day. Naval units -30% firepower.

- +15% attack (owned @SKY units) <!-- EAGL_d2d_air_atk -->
- +10% defense (owned @SKY units) <!-- EAGL_d2d_air_def -->
- (engine) add _FUEL_DAILY -2 (O unit) — if {tgt:#@SKY} <!-- EAGL_d2d_air_fuel json -->
- -30% attack (owned @WTR units) <!-- EAGL_d2d_naval_atk -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Lightning Drive [5*]

> Air units +15% firepower and +10% defense. Air units that have acted can move again at 50% firepower and defense.

- +15% attack (owned @SKY units) <!-- EAGL_cop_air_atk -->
- +10% defense (owned @SKY units) <!-- EAGL_cop_air_def -->
- (engine) remove_tag "EAGL_REANIMATED" (O unit) <!-- EAGL_cop_unmark json -->
- (engine) add_tag "EAGL_REANIMATED" (O unit) — if ({tgt:#@SKY}) * {tgt:_ACTED} <!-- EAGL_cop_mark json -->
- (engine) can act again (owned units) — if ({tgt:#@SKY}) * {tgt:_ACTED} <!-- EAGL_cop_reanimate_acted json -->
- can move again (owned EAGL_REANIMATED units), 60 priority <!-- EAGL_cop_reanimate_moved -->
- -50% attack (owned EAGL_REANIMATED units) <!-- EAGL_cop_reanimated_atk -->
- -50% defense (owned EAGL_REANIMATED units) <!-- EAGL_cop_reanimated_def -->

### SCOP — Lightning Strike [9*]

> Air units +15% firepower and +10% defense. Non-soldier units that have acted can move again at 50% firepower and defense.

- +15% attack (owned @SKY units) <!-- EAGL_scop_air_atk -->
- +10% defense (owned @SKY units) <!-- EAGL_scop_air_def -->
- (engine) remove_tag "EAGL_REANIMATED" (O unit) <!-- EAGL_scop_unmark json -->
- (engine) add_tag "EAGL_REANIMATED" (O unit) — if (1 - {tgt:#@SLR}) * {tgt:_ACTED} <!-- EAGL_scop_mark json -->
- (engine) can act again (owned units) — if (1 - {tgt:#@SLR}) * {tgt:_ACTED} <!-- EAGL_scop_reanimate_acted json -->
- can move again (owned EAGL_REANIMATED units), 60 priority <!-- EAGL_scop_reanimate_moved -->
- -50% attack (owned EAGL_REANIMATED units) <!-- EAGL_scop_reanimated_atk -->
- -50% defense (owned EAGL_REANIMATED units) <!-- EAGL_scop_reanimated_def -->

### Elite Leader — Spirit (from STLH)

> Shadow: passes through enemy units while hidden; primary weapon range 0-2 (ballistic).

### Synergy

- ANDY: Air Lift [1*] +10
- SAMI: Earth and Sky [1*] +10
- DRAK: Stormwatch [1*] +10
- PETE: Sky Tactics [1*] +10

### Quotes

- Power: Checkmate! / All units, ready for attack! Don't even give them time for regret! / Do you think you can keep up? / The Eagle soars above you! / I have no interest in underlings. Begone! / I've caught you with your guard down!
- Victory: Hmph! As expected! / Where's the challenge in that? / Another victory! Was there ever any doubt?
- Defeat: This is what happens when you lose focus! / Impossible! I'm getting angrier by the moment!
- Swap: Do you really want to challenge me? / You're wastin' my time!
- Tag ANDY: EAGL: This ends here! | ANDY: You're as strong as ever, Eagle. / EAGL: Someday, Andy, you and I should have a skirmish! | ANDY: Go ahead--I'll win that one, too!
- Tag SAMI: EAGL: You stay here where it's safe. I've got this one. | SAMI: Hey, I'm a CO, too! Don't be a jerk! / EAGL: Our victory is secured. | SAMI: Ha! That's my Eagle!
- Tag DRAK: EAGL: You can take the next battle, Drake. | DRAK: Maybe we'll fight on an ocean... / EAGL: This is the power of Green Earth! | DRAK: That's right! Don't make us mad!

## EDGE — Edge — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Disadvantages
- Miss: Cheaters

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- SASH: Confident Abilities [1*] +10
- GRIM: Daredevil Business [1*] +10
- JARE: Forward Drive [1*] +10
- COLI: -10

### Classic block (CW): what Edge plays in CWT until built

### Classic D2D

> -10% attack vs. units with lower deployment cost; +20% attack vs. units with higher deployment cost.

- (engine) -10% attack (owned units) — if {def:d_COST} < {att:d_COST} <!-- EDGE_d2d_atk_low json -->
- (engine) +20% attack (owned units) — if {def:d_COST} > {att:d_COST} <!-- EDGE_d2d_atk_high json -->

### Classic COP — Eccentricity [3*]

> +40% attack vs. units with higher deployment cost.

- (engine) +40% attack (owned units) — if {def:d_COST} > {att:d_COST} <!-- EDGE_cop_atk_high json -->

### Classic SCOP — Tempestous Technique [7*]

> -20% deployment costs. +10% attack and first-strike counterattacks vs. units with higher deployment cost.

- -20% unit cost (owned units) <!-- EDGE_scop_cost -->
- (engine) +10% attack (owned units) — if {def:d_COST} > {att:d_COST} <!-- EDGE_scop_atk_high json -->
- (engine) counterattacks first (owned units) — if {att:d_COST} > {def:d_COST} <!-- EDGE_scop_first_strike json -->

## EDWA — Edward — Amber Blaze Mercenary [AB]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Business
- Miss: Green Earth

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- COLI: Business School [1*] +10
- YUKI: Black Merchants [1*] +10

### Classic block (CW): what Edward plays in CWT until built

### Classic D2D

> Units possess average capabilities. (Bland)

### Classic COP — Smuggled Goods [3*]

> Can immediately issue orders to ground units that have been deployed this turn. Deployment prices drop. (75% costs, deployed units reanimate, limit 1 per base)

- -25% unit cost (owned units) <!-- EDWA_cop_cost -->
- reanimate (owned @GRD units) <!-- EDWA_cop_reanimate_acted+EDWA_cop_reanimate_moved -->

### Classic SCOP — Diverted Funds [6*]

> Steals half of opponents' income. Enemy units on their own properties suffer one HP of damage. Deployment prices drop. (85% costs, 1HP dmg on-props, steals 50% enemy income)

- -15% unit cost (owned units) <!-- EDWA_scop_cost -->
- (engine) -1 HP damage (enemy units) — if {tile:#@PROP} * ({tile:_OWNER} == {tgt:_OWNER}) <!-- EDWA_scop_prop_dmg json -->
- -50% income (enemy properties) <!-- EDWA_scop_steal_income -->

## EMBE — Ember — Black Hole Army [BH]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Roses
- Miss: Violets

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- KOAL: Road Rage [0*] +10
- KIND: Fire Starters [0*] +10
- FLAK: +5
- FALC: +5
- GRAV: -15
- ARTE: -20

### Classic block (CW): what Ember plays in CWT until built

### Classic D2D

> Troops show no mercy. Increased firepower when attacking a unit with less HP. Can delete units even after they have performed an action. (120/100 vs less HP, delete units at any time)

- (engine) +20% attack (owned units) — if {def:_HP} < {att:_HP} <!-- EMBE_d2d_lesshp_atk json -->
- (engine) add_tag "DELETE_ANYTIME" (O player) <!-- EMBE_d2d_delete_anytime json -->

### Classic COP — Rampage [3*]

> Offensive boost. Firepower is increased even further when attacking a unit with less HP. (120/100, 150/100 vs less HP)

- +20% attack (owned units) <!-- EMBE_cop_atk -->
- (engine) +10% attack (owned units) — if {def:_HP} < {att:_HP} <!-- EMBE_cop_lesshp_atk json -->

### Classic SCOP — Scorched Earth [7*]

> All enemies suffer one HP of damage. Firepower is greatly increased when attacking a unit with less HP. (1MD, 170/100 vs less HP)

- -1 HP damage (enemy units) <!-- EMBE_scop_mapdmg -->
- (engine) +50% attack (owned units) — if {def:_HP} < {att:_HP} <!-- EMBE_scop_lesshp_atk json -->

## ENIA — Eniac — Jade Sun [JS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Promotion
- Miss: Potato Peeling

### Day-to-Day (D2D)

> If Eniac attacks an enemy unit from a terrain that has less stars than the one he is attacking, the enemy loses half of their terrain defence.

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- JARE: Fire and Thunder [1*] +10
- KOSH: Hard Drive [1*] +10

### Classic block (CW): what Eniac Green plays in CWT until built

### Classic D2D

> If Eniac attacks an enemy unit from a terrain that has less stars than the one he is attacking, the enemy loses half of their terrain defence.

- (engine) +[0 - {tile:=DEF} * {_HP} / 20]% defense (enemy units) — if {att:owner} * ({att.tile:=DEF} < {tile:=DEF}) <!-- ENIA_d2d_half_terrain json -->

### Classic COP — Reverse Surge [2*]

> Eniac can pierce through terrain defence. Defense stars for enemy units are disabled.

- +[0 - {tile:=DEF} * {_HP} / 10 + ({att:owner} * ({att.tile:=DEF} < {tile:=DEF})) * {tile:=DEF} * {_HP} / 20]% defense (enemy units) <!-- ENIA_cop_no_terrain -->

### Classic SCOP — Server Crash [6*]

> The enemy's units lose 5% defense for each terrain star for the terrain around the unit (a tank surround by four forests would lose 40% defense). Also, the movement points on all terrain are doubled for the enemy on their turn.

- +[0 - 5 * ({sum:A:=DEF:near(tgt,1)} - {tile:=DEF})]% defense (enemy units) <!-- ENIA_scop_surround_def -->
- (engine) +[{_COST[*]}] movement cost (enemy units) — if {_COST[*]} > 0 <!-- ENIA_scop_double_movecost json -->

## EPOC — Epoch — Beige Quantum Army [BQ]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Tests
- Miss: Upgrades

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- FLAK: High Voltage [0*] +10
- LASH: +5
- ANDY: +5
- JUGG: -30
- KOAL: -10

### Classic block (CW): what Epoch plays in CWT until built

### Classic D2D

> Epoch is blessed with simple programming so it has only basic command abilities. Epoch's power gauge is the shortest among all COs. (Bland)

### Classic COP — Short Circuit [1*]

> Firepower and defense is increased and unit HP is hidden from opponents. (120/120, hidden HP)

- +20% attack (owned units) <!-- EPOC_cop_atk -->
- +20% defense (owned units) <!-- EPOC_cop_def -->
- (engine) set _SHOW_HP[S] "0" (E player) <!-- EPOC_cop_hide_hp json -->

### Classic SCOP — Shocker [5*]

> Direct combat units gain one movement and indirect combat units receive one extra range. Hides HP from opponents. Firepower and defense is increased. (130/110, +1M, +1R, hidden HP)

- +30% attack (owned units) <!-- EPOC_scop_atk -->
- +10% defense (owned units) <!-- EPOC_scop_def -->
- +1 movement (owned @DIR units) <!-- EPOC_scop_direct_move -->
- +1 range (owned @IND units) <!-- EPOC_scop_indirect_range -->
- (engine) set _SHOW_HP[S] "0" (E player) <!-- EPOC_scop_hide_hp json -->

## ERIC — Eric — Amber Blaze Mercenary [AB]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Muscles
- Miss: Pansies

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- YUKI: Criminal Intent [1*] +10
- MAXX: Old Rivals [1*] +10
- FLAK: Steroids [1*] +10
- MARY: Paths of the Underworld [1*] +10

### Classic block (CW): what Eric plays in CWT until built

### Classic D2D

> Skilled in seiges against chokepoints, all units receive an attack boost while within the range of an enemy indirect unit. (+10 atk per enemy in range indirect)

- +[10 * {count:E:#@IND:in_range(tgt)}]% attack (owned units) <!-- ERIC_d2d_siege -->

### Classic COP — Bombardment [3*]

> Launches one missile from headquarters. (Missile)

- 1 [0~2] range 3 HP damage missile (player targeted enemy units) <!-- ERIC_cop_missile -->

### Classic SCOP — Strategic Strike [7*]

> Strength increases when engaging enemies in groups. The more units near the target, the more damage he deals. (+30/+20 per enemy adjacent to target)

- +[30 * {count:E:*:near(def,1)}]% attack (owned units) <!-- ERIC_scop_atk -->
- +[20 * {count:E:*:near(att,1)}]% defense (owned units) <!-- ERIC_scop_def -->

## FALC — Falcone — Black Hole Army [BH]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Visions
- Miss: Failure

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- HAWK: Birds of Prey [1*] +10
- GRAV: Debilitate [1*] +10
- MELA: Omnivore [1*] +10
- DRAK: -10
- EAGL: -10

### Classic block (CW): what Falcone plays in CWT until built

### Classic D2D

> Those around Falcone become cursed with bad luck. Enemy units may suddenly deal less damage than expected. (-5% enemy L)

- +5 bad luck (enemy units) <!-- FALC_d2d_enemy_negluck -->

### Classic COP — Visionary Calamity [3*]

> Units deal more damage than expected. Enemy units may suddenly deal even less damage than expected. (Max luck, -35% enemy L)

- (engine) set _LUCK "{att:+POS_LUCK} - {att:-NEG_LUCK}" (O unit) — target {"center":"att","expansion":"circle","radius":0} <!-- FALC_cop_maxluck json -->
- +30 bad luck (enemy units) <!-- FALC_cop_enemy_negluck -->

### Classic SCOP — Disturbing Tumult [7*]

> All enemy units suffer two HP of damage. Enemy repair costs are tripled. (2MD, 3x enemy repair costs, -15% enemy L)

- -2 HP damage (enemy units) <!-- FALC_scop_mapdmg -->
- (engine) add %REPAIR_COST "200" (E unit) <!-- FALC_scop_enemy_repaircost json -->
- +10 bad luck (enemy units) <!-- FALC_scop_enemy_negluck -->

## FAUS — Faust — ? [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Anything Andy likes
- Miss: Ladybugs

### Day-to-Day (D2D)

> No daily abilities.

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Hyper Repair [3*]

> +10% firepower and +2 HP heal (owned units).

- heal 2 HP (owned units) <!-- FAUS_cop_heal -->
- +10% attack (owned units) <!-- FAUS_cop_all_atk -->

### SCOP — Hyper Downgrade [6*]

> +10% firepower (owned units). -2 HP damage (enemy units).

- -2 HP damage (enemy units) <!-- FAUS_scop_mapdmg -->
- +10% attack (owned units) <!-- FAUS_scop_all_atk -->

### Quotes

- Power: Hyper Repair! Just like Andy does it! / If Andy can fix things, I can break them! / Watch closely. I learned from the best! / Time for a downgrade! / I can fix anything! ...Well, almost anything! / What would Andy do? This!
- Victory: Did Andy see that?! / I fixed it! Wait... I mean I won it! / Just like Andy would have done!
- Defeat: Andy would've won that one... / Ugh... it's like being swarmed by ladybugs...
- Swap: Andy's not here, so I'll fix it! / Leave it to me! I've watched Andy do this a hundred times!

## FLAK — Flak — Black Hole [BH]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | FGTR |

### Statistics

- Hit: Meat
- Miss: Veggies

### Day-to-Day (D2D)

> +15% maximum luck, -10% minimum luck (owned units).

- +15 luck (owned units) <!-- FLAK_d2d_posluck -->
- +10 bad luck (owned units) <!-- FLAK_d2d_negluck -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Brute Force [3*]

> +25% maximum luck, -10% minimum luck (owned units).

- +25 luck (owned units) <!-- FLAK_cop_posluck -->
- +10 bad luck (owned units) <!-- FLAK_cop_negluck -->

### SCOP — Barbaric Blow [6*]

> +65% maximum luck, -20% minimum luck (owned units).

- +65 luck (owned units) <!-- FLAK_scop_posluck -->
- +20 bad luck (owned units) <!-- FLAK_scop_negluck -->

### Elite Leader — Spitfire (from FGTR)

> Seaplane ground and sea attack; ballistic range 1-2.

### Synergy

- LASH: Bruise Cruise [1*] +10
- EPOC: High Voltage [1*] +10
- NAPO: Brain and Brawn [1*] +10
- ERIC: Steroids [1*] +10

### Quotes

- Power: Stay outta my way! / Grrrrrraaaaaaa! I'm outta control! / You can't hide from me! I'll hunt you down like a dog! / Nnnggrr! Braaaawrr! Smaarrrrgh! / Grr! Now you've really made me angry! / You're gonna get pummeled!
- Victory: What was that? A waste of my time! / Graaa! Blaarrgggg! Smaaarrgggghhh!! / Enough pussyfooting around!
- Defeat: I-I don't believe it... They were... stronger than me? / Grrr... I wanna smash your face in!!!
- Swap: I'll crush you all! / Let me at 'em!
- Tag LASH: FLAK: I have the power! | LASH: And I have the brains. / FLAK: I envy you... Fight so many battles. | LASH: Stop your whining! Sheesh, what a wimp!

## FOLT — Folter — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Folter plays in CWT until built

### Classic D2D

> (+30%/+30%) (owned units) (-10%/-10%) (owned units while COP is selectable) (-20%/-20%) (owned units while SCOP is selectable)

- +30% attack (owned units) <!-- FOLT_d2d_atk -->
- +30% defense (owned units) <!-- FOLT_d2d_def -->
- (engine) -10% attack (owned units) — if {plr:_MORALE} >= 4 * {plr:_STAR_SIZE} <!-- FOLT_d2d_cop_ready_atk json -->
- (engine) -10% defense (owned units) — if {plr:_MORALE} >= 4 * {plr:_STAR_SIZE} <!-- FOLT_d2d_cop_ready_def json -->
- (engine) -20% attack (owned units) — if {plr:_MORALE} >= 8 * {plr:_STAR_SIZE} <!-- FOLT_d2d_scop_ready_atk json -->
- (engine) -20% defense (owned units) — if {plr:_MORALE} >= 8 * {plr:_STAR_SIZE} <!-- FOLT_d2d_scop_ready_def json -->

### Classic COP — Shock Therapy [4*]

> -1 HP damage (owned units) -50% remaining fuel (owned units)

- -1 HP damage (owned units) <!-- FOLT_cop_self_damage -->
- +[0 - {_FUEL} / 2] fuel (owned units) <!-- FOLT_cop_fuel -->

### Classic SCOP — Warning Shot [8*]

> -1 HP damage (owned units)

- -1 HP damage (owned units) <!-- FOLT_scop_self_damage -->

## FORS — Forsythe — Lazurian Army [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | MECH |

### Statistics

- Hit: Rules of War
- Miss: Tyrants

### Day-to-Day (D2D)

> { +10 / +10 }% (owned units). Veteran units counterattack at +100% against more expensive enemies. His CO unit's pocket zone doesn't grow.

- +10% attack (owned units) <!-- FORS_d2d_all_atk -->
- +10% defense (owned units) <!-- FORS_d2d_all_def -->
- (engine) +100% counterattack damage (owned units) — if (({att:_RANK} * {att:owner} + {def:_RANK} * {def:owner}) >= 3) * (({att:d_COST} * (1 - {att:owner}) + {def:d_COST} * (1 - {def:owner})) > ({att:d_COST} * {att:owner} + {def:d_COST} * {def:owner})) <!-- FORS_d2d_vet_counter json -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Badge of Honor [3*]

> +50% counterattacks (owned units vs. more expensive enemy units). First-strike counterattacks (owned units vs. higher ranked enemy units).

- (engine) +50% counterattack damage (owned units) — if ({att:d_COST} * (1 - {att:owner}) + {def:d_COST} * (1 - {def:owner})) > ({att:d_COST} * {att:owner} + {def:d_COST} * {def:owner}) <!-- FORS_cop_counter json -->
- (engine) counterattacks first (owned units) — if ({att:_RANK} * (1 - {att:owner}) + {def:_RANK} * (1 - {def:owner})) > ({att:_RANK} * {att:owner} + {def:_RANK} * {def:owner}) <!-- FORS_cop_first_strike json -->

### SCOP — Field Promotion [8*]

> +1 rank (owned units). +50% counterattacks (owned units vs. higher ranked enemy units). First-strike counterattacks (owned units vs. more expensive enemy units).

- (engine) set _RANK "({_RANK} + 1) __ 4" (O unit) <!-- FORS_scop_rank json -->
- (engine) +50% counterattack damage (owned units) — if ({att:_RANK} * (1 - {att:owner}) + {def:_RANK} * (1 - {def:owner})) > ({att:_RANK} * {att:owner} + {def:_RANK} * {def:owner}) <!-- FORS_scop_counter json -->
- (engine) counterattacks first (owned units) — if ({att:d_COST} * (1 - {att:owner}) + {def:d_COST} * (1 - {def:owner})) > ({att:d_COST} * {att:owner} + {def:d_COST} * {def:owner}) <!-- FORS_scop_first_strike json -->

### Elite Leader — Juggernaut (from MECH)

> No bazooka; Anti-Air secondary weapon; losing HP doesn't lower its firepower.

- (engine) set _FIRE_HP "{+HP}" (S unit) <!-- FORS_elite_full_power json -->

### Quotes

- Power: Hold the line, and remember the rules of war! / Honor before all else, soldiers! / I'll show you how an old soldier fights! / Stand fast! Every one of you has earned your stripes! / A tyrant's army falls to discipline. / For Lazuria! Advance with honor!
- Victory: Death before dishonor. / Victory is ours. / This old soldier still knows a few tricks.
- Defeat: We were beaten fairly. There is no dishonor in that. / I have grown too old for this...
- Swap: Step back. Let an old soldier handle this. / Discipline, everyone. I'm taking command.

## GAGE — Gage — Lazurian Army [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | SUBM |

### Statistics

- Hit: Results
- Miss: Mistakes

### Day-to-Day (D2D)

> { +15 / +10 }% (owned indirect or sea units). Vision can't be reduced (owned units).

- +15% attack (owned @IND or @WTR units) <!-- GAGE_d2d_ind_sea_atk -->
- +10% defense (owned @IND or @WTR units) <!-- GAGE_d2d_ind_sea_def -->
- (engine) set -VISION_OUT "{d_VISION_OUT}" (O unit) <!-- GAGE_d2d_vision_floor json -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Longshot [3*]

> { +10 / +10 }% (owned indirect or sea units). +1 indirect outer range. +1 movement (owned sea units). First-strike counterattacks (owned units vs. higher ranked enemy units).

- +10% attack (owned @IND or @WTR units) <!-- GAGE_cop_ind_sea_atk -->
- +10% defense (owned @IND or @WTR units) <!-- GAGE_cop_ind_sea_def -->
- +1 range (owned @IND units) <!-- GAGE_cop_range -->
- +1 movement (owned @WTR units) <!-- GAGE_cop_move_sea -->
- (engine) counterattacks first (owned units) — if ({att:_RANK} * (1 - {att:owner}) + {def:_RANK} * (1 - {def:owner})) > ({att:_RANK} * {att:owner} + {def:_RANK} * {def:owner}) <!-- GAGE_cop_first_strike json -->

### SCOP — Dead to Rights [7*]

> { +20 / +20 }% (owned indirect or sea units). +2 indirect outer range. +2 movement (owned sea units). Owned indirect units can act again at full strength after firing.

- +20% attack (owned @IND or @WTR units) <!-- GAGE_scop_ind_sea_atk -->
- +20% defense (owned @IND or @WTR units) <!-- GAGE_scop_ind_sea_def -->
- +2 range (owned @IND units) <!-- GAGE_scop_range -->
- +2 movement (owned @WTR units) <!-- GAGE_scop_move_sea -->
- (engine) can act again (owned units) — if {tgt:#@IND} * (1 - {IS_COUNTER}) * (1 - {tgt:#GAGE_REANIM}); target {"center":"att","expansion":"circle","radius":0}; bucket "postCombat" <!-- GAGE_scop_reanim_acted json -->
- (engine) can move again (owned units) — if {tgt:#@IND} * (1 - {IS_COUNTER}) * (1 - {tgt:#GAGE_REANIM}); target {"center":"att","expansion":"circle","radius":0}; bucket "postCombat" <!-- GAGE_scop_reanim_moved json -->
- (engine) add_tag "GAGE_REANIM" (O unit) — if {tgt:#@IND} * (1 - {IS_COUNTER}); target {"center":"att","expansion":"circle","radius":0} <!-- GAGE_scop_reanim_tag json -->

### Elite Leader — Missile Sub (from SUBM)

> Medium Tank ground and Submarine sea attack at ballistic range 3-6; surfaces when it fires.

- (engine) set _HIDDEN 0 (S unit) — if {count:S:*:near(att,0)} > 0 <!-- GAGE_elite_surface json -->

### Quotes

- Power: Fear, rage, hatred... They are distractions for true soldiers. / We should be within range... / No one escapes. / FIRE! / War is all business. Never let yourself get distracted. / Prepare to open fire!
- Victory: My duty's complete. / Time to prepare for the next battle. / A good soldier follows orders.
- Defeat: Mission failed. Regroup. / A mistake. It won't happen again.
- Swap: I'm taking over. Stay focused. / Target acquired. I'll handle this.

## GRAT — Grat — ? [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Dandelions
- Miss: Boring Afternoons

### Day-to-Day (D2D)

> No daily abilities.

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Flower Essence [3*]

> +1 outer range (owned direct and indirect units). +5% firepower and defense (owned units).

- (engine) +1 range (owned units) — if {tgt:#@DIR} + {tgt:#@IND} <!-- GRAT_cop_range json -->
- +5% attack (owned units) <!-- GRAT_cop_atk -->
- +5% defense (owned units) <!-- GRAT_cop_def -->

### SCOP — Desert Bloom [7*]

> +2 outer range (owned direct and indirect units). +10% firepower and defense (owned units).

- (engine) +2 range (owned units) — if {tgt:#@DIR} + {tgt:#@IND} <!-- GRAT_scop_range json -->
- +10% attack (owned units) <!-- GRAT_scop_atk -->
- +10% defense (owned units) <!-- GRAT_scop_def -->

### Quotes

- Power: Time to let things bloom! / Spread out like dandelion seeds on the wind! / Finally, something interesting to do! / Even the desert blooms if you wait long enough! / My little seeds reach further than you think! / Petals up! Let's make this fun!
- Victory: What a lovely day for a battle! / Everything's coming up dandelions! / Now that was anything but a boring afternoon!
- Defeat: Wilted... just like that. / Well, that was a boring way to lose...
- Swap: Let me plant a few ideas. / I was getting bored anyway. My turn!

## GRAV — Graves — Beige Quantum Army [BQ]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Mystery Novels
- Miss: Romance Novels

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- HAWK: Antagonistic Desire [1*] +10
- FALC: Debilitate [1*] +10
- THAN: Memento Mori [1*] +10

### Classic block (CW): what Graves plays in CWT until built

### Classic D2D

> Enemy units with two or less HP become paralyzed. (2 or less HP become paralyzed)

- (engine) stun (enemy units) — if {_HP} <= 20; bucket "postCombat" <!-- GRAV_d2d_stun json -->

### Classic COP — Plague [4*]

> Enemy units suffer one HP of damage. Enemy units with three or less HP become paralyzed. (1MD, 3 or less HP become paralyzed)

- -1 HP damage (enemy units) <!-- GRAV_cop_mapdmg -->
- (engine) stun (enemy units), 60 priority — if {_HP} <= 30 <!-- GRAV_cop_stun json -->

### Classic SCOP — Perdition [7*]

> Enemy units suffer two HP of damage. Enemy units with four or less HP become paralyzed. (2MD, 4 or less HP become paralyzed)

- -2 HP damage (enemy units) <!-- GRAV_scop_mapdmg -->
- (engine) stun (enemy units), 60 priority — if {_HP} <= 40 <!-- GRAV_scop_stun json -->

## GREY — Greyfield — New Rubinelle Army [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | BSHP |
| Boarding | 30 |

### Statistics

- Hit: Power
- Miss: Insubordinates

### Day-to-Day (D2D)

> { +10 / +25 }% (owned sea, low-air and mid-air units). +1 movement (owned transport units). CO unit boarding costs 20% less.

- +10% attack (owned @WTR or @ARL or @ARM units) <!-- GREY_d2d_sea_air_atk -->
- +25% defense (owned @WTR or @ARL or @ARM units) <!-- GREY_d2d_sea_air_def -->
- +1 movement (owned @TRN units) <!-- GREY_d2d_move_transport -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Supply Network [2*]

> { +10 / +10 }% (owned sea, air and transport units). Full resupply (owned units).

- +10% attack (owned @WTR or @SKY or @TRN units) <!-- GREY_cop_sea_air_atk -->
- +10% defense (owned @WTR or @SKY or @TRN units) <!-- GREY_cop_sea_air_def -->
- refill fuel (owned units) <!-- GREY_cop_resupply_fuel -->
- refill ammo (owned units) <!-- GREY_cop_resupply_ammo -->

### SCOP — High Command [6*]

> Primary weapon ammo cut to 2 (enemy units). { +20 / +20 }% (owned sea, air and transport units). Full resupply (owned units).

- (engine) set _AMMO[1] "{tgt:_AMMO[1]} __ 2" (E unit) — if {tgt:_AMMO[1]} > 2 <!-- GREY_scop_enemy_ammo json -->
- +20% attack (owned @WTR or @SKY or @TRN units) <!-- GREY_scop_sea_air_atk -->
- +20% defense (owned @WTR or @SKY or @TRN units) <!-- GREY_scop_sea_air_def -->
- refill fuel (owned units) <!-- GREY_scop_resupply_fuel -->
- refill ammo (owned units) <!-- GREY_scop_resupply_ammo -->

### Elite Leader — Dreadnaught (from BSHP)

> War Tank ground attack and defense; Anti-Air air attack; range 2-10.

- (engine) set _RANGE_OUT[1] 10 (S unit) <!-- GREY_elite_range json -->

### Quotes

- Power: Do you seek food and shelter? Then bow down to me! / Overwhelming power requires a mountain of supplies! / This army obeys no laws but mine! / I will brook no insubordination! The enemy will be eradicated. / An army must be ruled with obedience and fear. / My army needs supplies. I suppose I will allow them this small luxury.
- Victory: All who oppose me will hang! / Fear the fist of Rubinelle! / I demand loyalty or your life!
- Defeat: Impossible! Who dares defy Rubinelle?! / Insubordination! I'll have them all court-martialed!
- Swap: Stand aside! I will command this rabble! / Bow before your admiral!

## GRIM — Grimm — Yellow Comet Army [YC]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | BIKE |

### Statistics

- Hit: Doughnuts
- Miss: Planning

### Day-to-Day (D2D)

> All units +30% firepower, but -20% defense.

- +30% attack (owned units) <!-- GRIM_d2d_all_atk -->
- -20% defense (owned units) <!-- GRIM_d2d_all_def -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Knuckleduster [3*]

> All units +30% firepower.

- +30% attack (owned units) <!-- GRIM_cop_all_atk -->

### SCOP — Haymaker [6*]

> All units +60% firepower.

- +60% attack (owned units) <!-- GRIM_scop_all_atk -->

### Elite Leader — AT Cycle (from BIKE)

> Gains a Mech bazooka primary weapon with 5 ammo.

### Synergy

- SENS: Rolling Thunder [1*] +10
- EDGE: Daredevil Business [1*] +10
- RATT: Cleaning House [1*] +10

### Quotes

- Power: Things are lookin' Grimm for you! Harrrrr! / You're about to enter a world of pain!! / Outta the way! I got crushin' to do! / Oooh, yeah!! / Gwar har har!! Go cry like a little girl!! / What a pencil neck!!
- Victory: Wanna throw down again? Oooh yeah! / Gwar har har! Hit the road, slick! / Fear the lightning!
- Defeat: I'm tellin' you, this is awful! / I'll get you next time! Oooh yeah!
- Swap: Oooh yeah!! Now, I mean business!! / I'll deal with these losers!!
- Tag SENS: GRIM: Gwar har har! We smoked 'em!! | SENS: Ha ha! Our victory was guaranteed! / GRIM: Oooh yeah! You entered Grimm's World of Pain! | SENS: No need to involve me...

## GRIT — Grit — Blue Moon Army [BM]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | ARTY |

### Statistics

- Hit: Cats
- Miss: Rats

### Day-to-Day (D2D)

> Indirect units +20% firepower and +1 range. Non-soldier direct units -20% firepower and defense.

- +1 range (owned @IND units) <!-- GRIT_d2d_range -->
- +20% attack (owned @IND units) <!-- GRIT_d2d_indirect_atk -->
- -20% attack (owned @DIR non-@SLR units) <!-- GRIT_d2d_direct_atk -->
- -20% defense (owned @DIR non-@SLR units) <!-- GRIT_d2d_direct_def -->

### Medallion — [[unnamed]]

- +1 range (owned veteran+ @IND units) <!-- GRIT_medallion_range -->

### Commander Zone (COZ)

### COP — Snipe Attack [3*]

> Indirect units +30% firepower and +1 range.

- +1 range (owned @IND units) <!-- GRIT_cop_range -->
- +30% attack (owned @IND units) <!-- GRIT_cop_indirect_atk -->

### SCOP — Super Snipe [6*]

> Indirect units +30% firepower and +2 range.

- +2 range (owned @IND units) <!-- GRIT_scop_range -->
- +30% attack (owned @IND units) <!-- GRIT_scop_indirect_atk -->

### Elite Leader — Siege Cannon (from ARTY)

> 4 movement, 3 ammo; range 2-3, +3 outer range after waiting the turn before.

- set movement to 4 (this unit) <!-- GRIT_elite_move -->

### Synergy

- MAXX: Big Country [1*] +10
- OLAF: Snow Patrol [1*] +10

### Quotes

- Power: Once you're in my sights, there's no gettin' away! / Reckon it's time to take you down! / Where's the fool who wants to help me with target practice? / Y'all can run, but you can't hide! / Y'all gimme no choice... Time to bring in the big guns! / Aw, shucks. I was hopin' it wouldn't come to this.
- Victory: This ain't for show. / Maybe now I can get some shut-eye. / I hope this gets easier. That was harder'n college!
- Defeat: Shucks. Missed my mark. / Reckon I'll go take a nap after that one.
- Swap: What's the ruckus? / Keep your distance, or y'all might get hurt!
- Tag MAXX: GRIT: With my indrects attacks and your direct power... | MAXX: Odd couples make the best teams! / GRIT: That was harder'n whacking snakes with a bucket! | MAXX: ...A bucket???
- Tag OLAF: GRIT: Hey, if you want to fight this one, I'll just nap... | OLAF: Grit! You little...! / GRIT: If it snows, it's all you. | OLAF: Snow or rain or sun... I can handle anything!

## GUST — Gustav — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Gustav plays in CWT until built

### Classic D2D

> -5% deployment costs (owned units) +33% deployment costs (owned mech units) +1 vision (owned tank units) -30% attack (owned air and naval units)

- -5% unit cost (owned units) <!-- GUST_d2d_cost -->
- +33% unit cost (owned MECH units) <!-- GUST_d2d_mech_cost -->
- +1 vision (owned @TNK units) <!-- GUST_d2d_tank_vision -->
- -30% attack (owned @SKY or @WTR units) <!-- GUST_d2d_airsea -->

### Classic COP — Restructure [2*]

> Transform to INFT and +6 HP heal (owned MECH units with 4 HP or less) Transform to ARTY and +6 HP heal (owned RCKT units with 4 HP or less) Transform to TANK and +6 HP heal (owned MDTK units with 4 HP or less)

- (engine) add_tag "GUST_RESTRUCTURE" (O unit) — if ({_HP} <= 40) * ({tgt:#MECH} + {tgt:#RCKT} + {tgt:#MDTK} > 0) <!-- GUST_cop_mark json -->
- (engine) TRANSFORM "INFT" (O unit) — if {tgt:#GUST_RESTRUCTURE} * {tgt:#MECH} <!-- GUST_cop_mech_to_inft json -->
- (engine) TRANSFORM "ARTY" (O unit) — if {tgt:#GUST_RESTRUCTURE} * {tgt:#RCKT} <!-- GUST_cop_rckt_to_arty json -->
- (engine) TRANSFORM "TANK" (O unit) — if {tgt:#GUST_RESTRUCTURE} * {tgt:#MDTK} <!-- GUST_cop_mdtk_to_tank json -->
- heal 6 HP (owned GUST_RESTRUCTURE units), 30 priority <!-- GUST_cop_heal -->
- (engine) remove_tag "GUST_RESTRUCTURE" (O unit) — if {tgt:#GUST_RESTRUCTURE} <!-- GUST_cop_unmark json -->

### Classic SCOP — Field Promotion [9*]

> Transform to MECH (owned INFT units) Transform to RCKT (owned ARTY units) Transform to MDTK (owned TANK units)

- (engine) TRANSFORM "MECH" (O unit) — if {tgt:#INFT} <!-- GUST_scop_inft_to_mech json -->
- (engine) TRANSFORM "RCKT" (O unit) — if {tgt:#ARTY} <!-- GUST_scop_arty_to_rckt json -->
- (engine) TRANSFORM "MDTK" (O unit) — if {tgt:#TANK} <!-- GUST_scop_tank_to_mdtk json -->

## HACH — Hachi — Orange Star Army [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | RECN |

### Statistics

- Hit: Tea
- Miss: Medicine

### Day-to-Day (D2D)

> Deployment costs -10%.

- -10% unit cost (owned units) <!-- HACH_d2d_cost -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Barter [3*]

> Deployment costs -20%.

- -20% unit cost (owned units) <!-- HACH_cop_cost -->

### SCOP — Merchant Union [5*]

> Deployment costs -20%. Enemy deployment costs rise by her discount, and enemies can't repair.

- -20% unit cost (owned units) <!-- HACH_scop_cost -->
- +30% unit cost (enemy units) <!-- HACH_scop_enemy_cost -->
- (engine) set _REPAIR_PCT 0 (E unit) <!-- HACH_scop_no_repair json -->

### Elite Leader — Smuggler (from RECN)

> Gains the Capture ability at +100% capture rate.

### Synergy

- SENS: Grizzled Vets [1*] +10
- NANA: Loving Granddaddy [1*] +10
- SANJ: Risky Business [1*] +10

### Quotes

- Power: This brings back memories! / Runnin' away won't prove anything! Stand your ground, soldier! / No need to get all worked up! / Hey, I'm no retiree! / I may be old, but I can still rumble! / This is my best seller!
- Victory: Battles cost too much! / Rematches are free! / Thank you, come again!
- Defeat: I'm getting too old for this. / Shop's closing for today...
- Swap: I'm open for business! / Switch all you want--it's free!
- Tag SENS: HACH: Shop 'til you drop! Or until I drop you! | SENS: Ha ha ha! You're such the businessman. / HACH: We have to show up those kids. | SENS: Yep. You've got that right!

## HAWK — Hawke — Black Hole [BH]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | RCKT |

### Statistics

- Hit: Black Coffee
- Miss: Incompetence

### Day-to-Day (D2D)

> { +10 / +0 }% (owned units).

- +10% attack (owned units) <!-- HAWK_d2d_all_atk -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Black Wave [5*]

> +1 HP heal (owned units). -1 HP damage (enemy units).

- heal 1 HP (owned units) <!-- HAWK_cop_heal -->
- -1 HP damage (enemy units) <!-- HAWK_cop_mapdmg -->

### SCOP — Black Storm [9*]

> +2 HP heal (owned units). -2 HP damage (enemy units).

- heal 2 HP (owned units) <!-- HAWK_scop_heal -->
- -2 HP damage (enemy units) <!-- HAWK_scop_mapdmg -->

### Elite Leader — Dark Zeppelin (from RCKT)

> Transport Copter defense; mid-air movement 4; range 2-4.

- (engine) set _RANGE_IN[1] 2 (S unit) <!-- HAWK_elite_range_in json -->
- (engine) set _RANGE_OUT[1] 4 (S unit) <!-- HAWK_elite_range_out json -->

### Synergy

- ANDY: Shaky Alliance [1*] +10
- LASH: Rebel Yell [1*] +10
- FALC: Birds of Prey [1*] +10
- GRAV: Antagonistic Desire [1*] +10
- EAGL: -30
- DRAK: -10
- JESS: -10
- KIND: -20

### Quotes

- Power: This is the end. / Farewell. / I give you credit for pushing me this far. / You have inspired me to take action. / To be defeated is to lose everything. Are you prepared for that outcome? / You leave me no choice.
- Victory: Will you sacrifice all? Then perhaps you can win. / Sad...you were no match for me. / There is no chance.  My victory was assured.
- Defeat: That's it then. We shall withdraw. / ... This is one situation I never expected myself to be in.
- Swap: Playtime is over. / Your defeat is inevitable.
- Tag ANDY: HAWK: All too easy. | ANDY: You call that easy? / HAWK: Perhaps you should join Black Ho--no. Never mind. | ANDY: What? Come on, what? Now it's going to bug me.
- Tag LASH: HAWK: Only the strong survive. That is Hawke's Rule! | LASH: And only the weak lose? Wow, you're a genius. / HAWK: ...Tired. Must... rest. | LASH: Haaaaaawke! Lemme have some fun, too!

## IKB7 — IK-486-B7 — ? [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Fortresses
- Miss: Conquering

### Day-to-Day (D2D)

> +1 outer range (direct units that haven't moved). -1 outer range (indirect units).

- (engine) +1 range (owned units) — if {tgt:#@DIR} * ((1 - {tgt:_MOVED} + {tgt:_STATIONARY}) > 0) <!-- IKB7_d2d_direct_range json -->
- -1 range (owned @IND units) <!-- IKB7_d2d_indirect_range -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Blitz Tactics [3*]

> +1 outer range (direct units that haven't moved). +20% firepower (units that haven't moved).

- (engine) +1 range (owned units) — if {tgt:#@DIR} * ((1 - {tgt:_MOVED} + {tgt:_STATIONARY}) > 0) <!-- IKB7_cop_range json -->
- (engine) +20% attack (owned units) — if (1 - {tgt:_MOVED} + {tgt:_STATIONARY}) > 0 <!-- IKB7_cop_atk json -->

### SCOP — Lightspeed Disaster [7*]

> +1 outer range (direct units). +40% firepower (units that haven't moved).

- +1 range (owned @DIR units) <!-- IKB7_scop_range -->
- (engine) +40% attack (owned units) — if (1 - {tgt:_MOVED} + {tgt:_STATIONARY}) > 0 <!-- IKB7_scop_atk json -->

### Quotes

- Power: Direct attack! / Sub attacking not found. Using sub defending instead. / My fortress is unbeatable. / Make ready to attack! / You are too near to my defense position.
- Victory: Fools don't attack my fortress. / Robots rule the world. / Do sub "Be Happy"
- Defeat: You have destroyed my fortress? / Tilt! Tilt! Self-destruction...
- Swap: How can they attack us? / All troops to the first wall!

## ISAB — Isabella — 12th Battalion [IDS] [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | INFT |

### Statistics

- Hit: Knowledge
- Miss: Stupidity

### Day-to-Day (D2D)

> { +5 / +5 }% (owned units).

- +5% attack (owned units) <!-- ISAB_d2d_all_atk -->
- +5% defense (owned units) <!-- ISAB_d2d_all_def -->

### Medallion — [[unnamed]]

- +20% attack (owned veteran+ units) <!-- ISAB_medallion_atk -->
- +20% defense (owned veteran+ units) <!-- ISAB_medallion_def -->

### Commander Zone (COZ)

### COP — Deep Strike [5*]

> +1 movement (owned units). +1 indirect outer range (owned indirect units).

- +1 movement (owned units) <!-- ISAB_cop_move -->
- +1 range (owned @IND units) <!-- ISAB_cop_range -->

### SCOP — Utopia Strike [9*]

> +2 movement (owned units). +2 indirect outer range (owned indirect units).

- +2 movement (owned units) <!-- ISAB_scop_move -->
- +2 range (owned @IND units) <!-- ISAB_scop_range -->

### Elite Leader — Sniper (from INFT)

> Anti-Air attack (ground, low air); 2 movement; indirect range 1-2; first strike against soldiers.

- set movement to 2 (this unit) <!-- ISAB_elite_move -->

### Quotes

- Power: Commence Deep Strike! / This...reminds me of something... / This will diminish the number of casualties... / My fighting force can be even more efficient... I think. / I have to help with the fight... / I've forgotten so much...but I still remember how to fight.
- Victory: Was I...helpful? / Next, I'm going to remember how to cook! / Deep Strike complete.
- Defeat: I'm sorry... I couldn't remember what to do... / Did I... fail everyone?
- Swap: Um... I'll try my best! / I think... I can help with this.

## ITLO — Itlog — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Itlog plays in CWT until built

### Classic D2D

> Flip a coin each combat -> Heads: (+30/-10) (Owned units with 9 HP or more) -> Tails: (-10/+15) (Owned units with 9 HP or more)

- (engine) set _CHANCE "99 |?_" (O unit) <!-- ITLO_d2d_coin json -->
- (engine) +30% attack (owned units) — if ({_HP} > 80) * ({_CHANCE} < 50) <!-- ITLO_d2d_heads_atk json -->
- (engine) -10% defense (owned units) — if ({_HP} > 80) * ({_CHANCE} < 50) <!-- ITLO_d2d_heads_def json -->
- (engine) -10% attack (owned units) — if ({_HP} > 80) * ({_CHANCE} >= 50) <!-- ITLO_d2d_tails_atk json -->
- (engine) +15% defense (owned units) — if ({_HP} > 80) * ({_CHANCE} >= 50) <!-- ITLO_d2d_tails_def json -->

### Classic COP — Egg-streme [3*]

> Flip a coin each combat -> Heads: (+50/-10) (Owned units with 9 HP or more) -> Tails: (-10/+25) (Owned units with 9 HP or more)

- (engine) action (O unit) <!-- ITLO_cop_replace_d2d json -->
- (engine) set _CHANCE "99 |?_" (O unit) <!-- ITLO_cop_coin json -->
- (engine) +50% attack (owned units) — if ({_HP} > 80) * ({_CHANCE} < 50) <!-- ITLO_cop_heads_atk json -->
- (engine) -10% defense (owned units) — if ({_HP} > 80) * ({_CHANCE} < 50) <!-- ITLO_cop_heads_def json -->
- (engine) -10% attack (owned units) — if ({_HP} > 80) * ({_CHANCE} >= 50) <!-- ITLO_cop_tails_atk json -->
- (engine) +25% defense (owned units) — if ({_HP} > 80) * ({_CHANCE} >= 50) <!-- ITLO_cop_tails_def json -->

### Classic SCOP — Hard-boiled [7*]

> Units are set to 100 atk/100 def (owned units) 3x3 5HP meteor (targets most HP enemy units)

- force attack to 100% (owned units), 90 priority <!-- ITLO_scop_atk_100 -->
- force defense to 100% (owned units), 90 priority <!-- ITLO_scop_def_100 -->
- 1 3x3 5 HP damage missile (highest HP targeted enemy units) <!-- ITLO_scop_meteor -->

## IVAN — Ivan — ? [YC]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Marches
- Miss: Marathons

### Day-to-Day (D2D)

> +1 movement and -20% defence (owned units). Units take 1 HP of damage after attacking at full reach: directs after moving their full movement, indirects at their full range. Indirect units can fire up to 4 times a turn, losing 1 HP for each shot after the first.

- +1 movement (owned units) <!-- IVAN_d2d_move -->
- -20% defense (owned units) <!-- IVAN_d2d_def -->
- (engine) -1 HP damage (owned units) — if (({tgt:#@DIR} * ({tgt:_TILES_MOVED} >= {tgt:=MOVE})) + ({tgt:#@IND} * ({FIRE_DIST} >= {tgt:=RANGE_OUT[1]})) > 0); target {"center":"att","expansion":"circle","radius":0,"level":"perfect"}; bucket "postCombat" <!-- IVAN_d2d_full_reach json -->
- (engine) can act again (owned units) — if {tgt:#@IND} * ({tgt:_ATTACKS_MADE} < 4); target {"center":"att","expansion":"circle","radius":0,"level":"perfect"}; bucket "postCombat" <!-- IVAN_d2d_more_shots json -->
- (engine) -1 HP damage (owned units) — if {tgt:#@IND} * ({tgt:_ATTACKS_MADE} >= 2); target {"center":"att","expansion":"circle","radius":0,"level":"perfect"}; bucket "postCombat" <!-- IVAN_d2d_shot_cost json -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Rally [3*]

> +10% attack and defence (owned units). +1 range (owned indirect units).

- +10% attack (owned units) <!-- IVAN_cop_atk -->
- +10% defense (owned units) <!-- IVAN_cop_def -->
- +1 range (owned @IND units) <!-- IVAN_cop_range -->

### SCOP — Glorybound [8*]

> +20% attack and +10% defence (owned units). +1 movement (owned units).

- +20% attack (owned units) <!-- IVAN_scop_atk -->
- +10% defense (owned units) <!-- IVAN_scop_def -->
- +1 movement (owned units) <!-- IVAN_scop_move -->

### Synergy

- EAGL: Overkill [0*] +10
- JAVI: Shielded Slaughter [0*] +10
- JESS: +5
- PETE: -10

### Quotes

- Power: Y'all can run, but you can't hide! / I ain't gonna take your guff! / Y'all gimme no choice... Time to bring in the big guns! / Let's do us some target practice! / Well, shuck my corn! Yer history! / Aw, shucks. I was hopin' it wouldn't come to this.
- Victory: I wait like a snake in the grass... then I strike! / Ayup. That's just about what I figured. / I hope this gets easier. That was harder'n college!
- Defeat: Well, darn. Didn't see that comin'. / Y'all got me good this time.
- Swap: ...Hmm? Oh, sorry... I spaced out there. / Keep your distance, or y'all might get hurt!

## JAKE — Jake — Orange Star Army [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | MISS |

### Statistics

- Hit: Clubbin'
- Miss: Easy Listening

### Day-to-Day (D2D)

> Units on plains or wasteland +10% firepower.

- +10% attack (owned units on PLIN or WTLD) <!-- JAKE_d2d_plains_atk -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Beat Down [3*]

> Units on plains or wasteland +20% firepower. Vehicles +1 movement; indirect vehicles +1 range.

- +20% attack (owned units on PLIN or WTLD) <!-- JAKE_cop_plains_atk -->
- +1 movement (owned @VEH units) <!-- JAKE_cop_move -->
- +1 range (owned @VEH @IND units) <!-- JAKE_cop_range -->

### SCOP — Block Rock [6*]

> Units on plains or wasteland +40% firepower. Vehicles +2 movement; indirect vehicles +1 range.

- +40% attack (owned units on PLIN or WTLD) <!-- JAKE_scop_plains_atk -->
- +2 movement (owned @VEH units) <!-- JAKE_scop_move -->
- +1 range (owned @VEH @IND units) <!-- JAKE_scop_range -->

### Elite Leader — Hawkeye (from MISS)

> Range 1-6; Duster ground damage; counterattacks direct and indirect units.

- (engine) set _RANGE_IN[1] 1 (S unit) <!-- JAKE_elite_range json -->

### Synergy

- RACH: Orange Crush [1*] +10
- JESS: Heavy Metal [1*] +10
- NANA: Pretty Power [1*] +10

### Quotes

- Power: Give it up, fool! / Prepare to get served. / Prepare for a subpoena of pain! Yeah, that's lawyer style! / This is how I roll! / Wassup now?! / Here...have a taste!
- Victory: Get the plates, 'cause you just got served! / Owned! / You got dropped like a phat beat!
- Defeat: I got spanked out there! This combat is the real deal... / Dude, we so don't have time for this.
- Swap: Back on the front lines! / OK! It's game time!
- Tag RACH: JAKE: Dude, Sweet tactics, Rachel! | RACH: No, that was all you. / JAKE: Hey, Rachel, we rule! Let's hit the clubs! | RACH: You're a fast learner! I can barely keep up.
- Tag JESS: JAKE: We work pretty well together, eh, Jess? | JESS: It's a tank thing. / JAKE: We'll crush them next time, too! | JESS: Indeed, Jake. I'm looking forward to it.

## JARE — Jared — Jade Sun [JS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Blue Screens
- Miss: Black Bombs

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- EDGE: Forward Drive [1*] +10
- CARR: Security Hole [1*] +10
- ENIA: Fire and Thunder [1*] +10
- ADDE: -20

### Classic block (CW): what Jared plays in CWT until built

### Classic D2D

> Jared's pathfinding skills allow him to maneuver through woods and reefs easily, however doing so makes them more vulnerable. (-1 wood/reef M cost, 90/90 if M cost over 1)

- (engine) add _COST[FRST] -1 (O unit) <!-- JARE_d2d_cost_frst json -->
- (engine) add _COST[REEF] -1 (O unit) <!-- JARE_d2d_cost_reef json -->
- (engine) -10% attack (owned units) — if ({tile:#FRST} + {tile:#REEF}) * ({d_TILE_COST} > 1) <!-- JARE_d2d_rough_atk json -->
- (engine) -10% defense (owned units) — if ({tile:#FRST} + {tile:#REEF}) * ({d_TILE_COST} > 1) <!-- JARE_d2d_rough_def json -->

### Classic COP — Firewall [3*]

> Enemy movement costs are increased by one. (+1 enemy M cost)

- +1 movement cost (enemy units) <!-- JARE_cop_enemy_cost -->

### Classic SCOP — Firestorm [7*]

> Enemies within attack range of one of Jared's units suffer an extra attack using a fraction of their power. (25% dmg to enemies in range, 4HP dmg cap)

- (engine) add _HP "(0 - {THREAT_DMG} * 0.25) ^^ -40" (E unit) — if {THREAT_DMG} > 0 <!-- JARE_scop_firestorm json -->

## JAVI — Javier — Green Earth Army [GE]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | AAIR |

### Statistics

- Hit: Honor
- Miss: Retreating

### Day-to-Day (D2D)

> Units +20% defense against indirect attacks.

- +20% defense (owned units vs. enemy @IND units) <!-- JAVI_d2d_vs_ind_def -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Tower Shield [3*]

> Com tower effects doubled. +10% defense against indirect attacks, and +10% defense for units that haven't moved.

- +[5 * {count:O:#CMTR}]% attack (owned units) <!-- JAVI_cop_tower_atk -->
- +[5 * {count:O:#CMTR}]% defense (owned units) <!-- JAVI_cop_tower_def -->
- +10% defense (owned units vs. enemy @IND units) <!-- JAVI_cop_vs_ind_def -->
- (engine) +10% defense (owned units) — if {tgt:_STATIONARY} <!-- JAVI_cop_still_def json -->

### SCOP — Tower of Power [6*]

> Com tower effects tripled. +20% defense against indirect attacks, +20% defense for units that haven't moved, and +5% firepower per space moved.

- +[10 * {count:O:#CMTR}]% attack (owned units) <!-- JAVI_scop_tower_atk -->
- +[10 * {count:O:#CMTR}]% defense (owned units) <!-- JAVI_scop_tower_def -->
- +20% defense (owned units vs. enemy @IND units) <!-- JAVI_scop_vs_ind_def -->
- (engine) +20% defense (owned units) — if {tgt:_STATIONARY} <!-- JAVI_scop_still_def json -->
- +[5 * {tgt:_TILES_MOVED}]% attack (owned units) <!-- JAVI_scop_per_tile -->

### Elite Leader — Chaperon (from AAIR)

> 50% chance to be immune to enemy indirect fire.

### Synergy

- KANB: Code of Honor [1*] +10
- JESS: Green Flash [1*] +10
- SANJ: Knights Errant [1*] +10

### Quotes

- Power: Away put your weapons! You shall not be needing them where you are going! / Charge into the toothy maw! For now is the time for a glorious hindspanking! / Mighty spire of communication, imbue my blade with stabby might! / Your maidenfolk shall soon howl great lamentations! / This day shall be the greatest of days, unless tomorrow is even greater! / Foe, you are mad if you seek to pierce my steely hide!
- Victory: No sharpness can penetrate my steely hide! / Consider your hindquarters righteously spanked! / You still live, for Javier is masterful but merciful!
- Defeat: Well done! Your reputation is well deserved. / I am honored to have served with the noblest knights history has ever seen.
- Swap: Allow me to slap the foe with extreme prejudice! / My armor has the thickness of an iron dragon clad in a steel girdle!
- Tag JESS: JAVI: None can pierce my armor of justice! | JESS: Don't overreach! Confidence an kill... / JAVI: Your aid warms my soul, Dame Jess. | JESS: Just doin' my job.
- Tag KANB: JAVI: Are my tactics of the pleasing sort, Sir Kanbei? | KANB: Stunning! I am in awe! / JAVI: Chivalry is king! | KANB: And my sword is swift!

## JESS — Jess — Green Earth Army [GE]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | TANK |

### Statistics

- Hit: Dandelions
- Miss: Unfit Commanders

### Day-to-Day (D2D)

> Vehicles +20% firepower. Sea, air and soldier units -10% firepower.

- +20% attack (owned @VEH units) <!-- JESS_d2d_vehicle_atk -->
- -10% attack (owned @SKY or @WTR or @SLR units) <!-- JESS_d2d_other_atk -->

### Medallion — [[unnamed]]

- +1 movement (owned veteran+ @VEH units) <!-- JESS_medallion_move -->

### Commander Zone (COZ)

### COP — Turbo Charge [3*]

> Vehicles +20% firepower and +1 movement. All units are fully resupplied.

- +20% attack (owned @VEH units) <!-- JESS_cop_vehicle_atk -->
- +1 movement (owned @VEH units) <!-- JESS_cop_move -->
- refill fuel (owned units) <!-- JESS_cop_refuel -->
- refill ammo (owned units) <!-- JESS_cop_rearm -->

### SCOP — Overdrive [6*]

> Vehicles +40% firepower and +2 movement. All units are fully resupplied.

- +40% attack (owned @VEH units) <!-- JESS_scop_vehicle_atk -->
- +2 movement (owned @VEH units) <!-- JESS_scop_move -->
- refill fuel (owned units) <!-- JESS_scop_refuel -->
- refill ammo (owned units) <!-- JESS_scop_rearm -->

### Elite Leader — Tank Hunter (from TANK)

> Anti-Tank primary weapon (ground and low air); 50% Fuel Drain: halves the fuel of enemies it fights.

- (engine) +[0 - ({tgt:_FUEL} / 2 |_)] fuel (enemy units) — if {count:S:*:near(att,0)} * ({tgt:_ID} = {def:_ID}) + {count:S:*:near(def,0)} * ({tgt:_ID} = {att:_ID}); bucket "postCombat" <!-- JESS_elite_fuel_drain json -->

### Synergy

- JAKE: Heavy Metal [1*] +10
- JAVI: Green Flash [1*] +10
- JOEY: Endless Strike [1*] +10

### Quotes

- Power: Battle should never be taken lightly. I always give 100%! Always!!! / I won't let this chance pass me by! / Weakness has no place on the battlefield! / Here's my chance... / Time to turn the tables... / I've been waiting for this moment!
- Victory: This battle will advance my tactical research... / Looks like I survived another day. / We made it... I'm glad that's done.
- Defeat: This is looking grim... / It was inevitable under these conditions.
- Swap: Let's switch now. It's for the best. / Just another CO? Guess again!
- Tag JAKE: JESS: We're the best team ever for tank battles. | JAKE: It's true. No one can match us. / JESS: I see... Results improve depending on your partner... | JAKE: Yea, you're bomb, Jess.
- Tag JAVI: JESS: Our chemistry is pretty good, eh, 'Stache? | JAVI: She loves me! Ah... / JESS: The enemy is no more. Let us move on. | JAVI: How can one remain so cool in the heat of victory?

## JOEY — Joey — Green Earth Army [GE]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Contracts
- Miss: Strikes

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- SENS: Deliver Squad [1*] +10
- JESS: Endless Strike [1*] +10
- SASH: +5
- DRAK: -10

### Classic block (CW): what Joey plays in CWT until built

### Classic D2D

> Transport units have reduced prices. Infantries can also capture at a slower rate while still inside an APC. (90% transport costs, APC capture at 0.7x)

- -10% unit cost (owned @TRN units) <!-- JOEY_d2d_transport_cost -->
- (engine) add_tag "CAPTURE_FROM_INSIDE" (O unit) — if {tgt:#APCR} <!-- JOEY_d2d_apc_capture_tag json -->
- (engine) -30% capture (owned units) — if {tgt:#@SLR} * ({tgt:_LOAD} != -1) <!-- JOEY_d2d_apc_capture_rate json -->

### Classic COP — Risky Investments [3*]

> APCs appear on every city. Transport defense increase and APC capture rate is doubled. Empty spawned APCs are removed next day, but the rest have HP halved. (APC city spawn, 1.4x APC capt, 100/120 trans, remove new APCs)

- (engine) SPAWN (O property) — if {tgt:#CITY} * ({count:A:*:near(tgt,0)} == 0) <!-- JOEY_cop_spawn_apcs json -->
- (engine) set _HP "{_HP} / 2" (O unit) — if {tgt:#JOEY_APC} * ({tgt:_CARGO} > 0) <!-- JOEY_cop_halve_loaded_apcs json -->
- +20% defense (owned @TRN units) <!-- JOEY_cop_trans_def -->
- (engine) +70% capture (owned units) — if {tgt:#@SLR} * ({tgt:_LOAD} != -1) <!-- JOEY_cop_apc_capture_rate json -->

### Classic SCOP — Hermes's Spear [5*]

> 7 HP APCs appear on every allied city, ready to move. Supply and repair actions grant firepower boosts. Spawned APCs are removed the next day. (7HP APC city spawn until end of day, resupplies give +20 atk)

- (engine) SPAWN (T property) — if {tgt:#CITY} * ({count:A:*:near(tgt,0)} == 0) <!-- JOEY_scop_spawn_apcs json -->
- (engine) +20% attack (owned units) — if {tgt:_SUPPLIED} <!-- JOEY_scop_supply_atk json -->

## JOON — Joon — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Joon plays in CWT until built

### Classic D2D

> +15% attack (owned units) -5% attack per 5000G (owned units) +10% attack if funds are 0 (owned units)

- +15% attack (owned units) <!-- JOON_d2d_atk -->
- +[({plr:_FUNDS} / 5000 |_) * -5]% attack (owned units) <!-- JOON_d2d_per_funds -->
- (engine) +10% attack (owned units) — if {plr:_FUNDS} == 0 <!-- JOON_d2d_broke json -->

### Classic COP — Queen of Bubble [3*]

> +1% attack per 200G (owned units) Build units disabled (owned properties) Owned Funds set to 0G at end of turn

- +[({plr:_FUNDS} / 200 |_)]% attack (owned units) <!-- JOON_cop_per_funds -->
- (engine) action (O property) <!-- JOON_cop_no_build json -->
- set funds to 0 (this player at end of turn) <!-- JOON_cop_funds_zero -->

### Classic SCOP — Extortioner [6*]

> +15% attack per 50000G spent since start of game (owned units)

- +[({plr:_FUNDS_SPENT} / 50000 |_) * 15]% attack (owned units) <!-- JOON_scop_spent -->

## JUGG — Jugger — Bolt Guard [AV]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | TANK |

### Statistics

- Hit: Energy
- Miss: Static Electricity

### Day-to-Day (D2D)

> +20% maximum luck, -15% minimum luck (owned units).

- +20 luck (owned units) <!-- JUGG_d2d_posluck -->
- +15 bad luck (owned units) <!-- JUGG_d2d_negluck -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Overclock [3*]

> +25% maximum luck, -10% minimum luck (owned units).

- +25 luck (owned units) <!-- JUGG_cop_posluck -->
- +10 bad luck (owned units) <!-- JUGG_cop_negluck -->

### SCOP — System Crash [5*]

> +65% maximum luck, -30% minimum luck (owned units).

- +65 luck (owned units) <!-- JUGG_scop_posluck -->
- +30 bad luck (owned units) <!-- JUGG_scop_negluck -->

### Elite Leader — Auto Tank (from TANK)

> First-strike counterattacks; +1 HP at the start of your turn.

- counterattacks first (this unit) <!-- JUGG_elite_first_strike -->
- (engine) heal 1 HP (this unit at start of turn) — if {tgt:_OWNER} = {ACTIVE} <!-- JUGG_elite_heal json -->

### Synergy

- KOAL: Power Surge [1*] +10
- KIND: Fireworks [1*] +10

### Quotes

- Power: Enemy: Prepare for mega hurtz. / Memory: upgraded. Shell: shined. Ready to uh...roll. / Enemy system purge initiated... / Blue screen of death! / Crushware loaded... / Approaching system meltdown.
- Victory: Victory; downloading party hat. / Victory dance initiated. / Jugger; superior. Enemy; lame.
- Defeat: Critical Error: Does not compute. / Victory impossible! Units overwhelmed. Jugger must... Control-Alt-Delete.
- Swap: All systems, go. / Jugger rebooted. Ready to smash.
- Tag KOAL: JUGG: Preparing for battles... Processing... Processing... | KOAL: Very well. The next one can be yours, too. / JUGG: Shutting down... Zzzz... Zzzz... Mommy...? | KOAL: Are you OK, Jugger?
- Tag KIND: JUGG: Ready for... battle. Must go...all out. | KIND: Jugger, darling, relax. You're far too serious. / JUGG: Jugger...wins. Kindle...wins. Initiating flexing. | KIND: Aha ha ha! It was all thanks to me!

## JULI — Julia — Beige Quantum Army [BQ]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: The Morning Paper
- Miss: The Comics Section

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- TALY: Dystopia [0*] +10
- MINA: Carrot and Stick [0*] +5
- THAN: Thought Police [0*] +5
- ARTE: Doublethink [0*] +10
- HAWK: -10
- KIND: -10
- VONB: -20

### Classic block (CW): what Julia plays in CWT until built

### Classic D2D

> Firepower is unaffected by loss of HP. However, units have reduced offensive power and weak counterattacks. (80/100, 50/100 counters, atk unaffected by HP loss)

- -20% attack (owned units) <!-- JULI_d2d_atk -->
- -50% counterattack damage (owned units) <!-- JULI_d2d_counter -->
- (engine) set _FIRE_HP "{+HP}" (O unit) <!-- JULI_d2d_firehp json -->

### Classic COP — Rallying Cry [3*]

> Units that have been destroyed last turn are temporarily revived with one HP. Defense is reduced. (1HP temporary revival, 50/90 counters)

- (engine) SPAWN (O player) <!-- JULI_cop_revive json -->
- -10% defense (owned units) <!-- JULI_cop_def -->

### Classic SCOP — Media Mayhem [6*]

> Enemy units with Julia's units in range must immediately attack. These units skip their next turn. Defense is reduced. (Provoke, affected units skip next turn, 50/90 counters)

- (engine) set _FORCED "1" (E unit) — if {dist:O:*} <= {=RANGE_OUT[1]} <!-- JULI_scop_provoke json -->
- (engine) stun (enemy units) — if {tgt:_FORCED} > 0; bucket "postCombat" <!-- JULI_scop_skip_turn json -->
- -10% defense (owned units) <!-- JULI_scop_def -->

## KANB — Kanbei — Yellow Comet Commander [YC]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | MDTK |

### Statistics

- Hit: Sonja
- Miss: Computers

### Day-to-Day (D2D)

> All units +20% firepower and defense, but deployment costs +20%.

- +20% unit cost (owned units) <!-- KANB_d2d_cost -->
- +20% attack (owned units) <!-- KANB_d2d_all_atk -->
- +20% defense (owned units) <!-- KANB_d2d_all_def -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Morale Boost [4*]

> All units +20% firepower.

- +20% attack (owned units) <!-- KANB_cop_all_atk -->

### SCOP — Samurai Spirit [7*]

> All units +20% firepower and defense, and counterattacks are 50% stronger.

- +20% attack (owned units) <!-- KANB_scop_all_atk -->
- +20% defense (owned units) <!-- KANB_scop_all_def -->
- +50% counterattack damage (owned units) <!-- KANB_scop_counters -->

### Elite Leader — Royal Guard (from MDTK)

> Immune to weather effects.

- (engine) action (S unit) <!-- KANB_elite_weather_immune json -->

### Synergy

- SONJ: Battle Standard [1*] +10
- JAVI: Code of Honor [1*] +10
- RATT: Former Glory [1*] +10
- SOPH: Call of Duty [1*] +10
- SANJ: Samurai Steel [1*] +10

### Quotes

- Power: Who shall taste my wrath? / Observe the heart of a true Samurai. / Your numbers mean nothing!  Nothing can stop me! / My mind is honed for battle.  That is the essence of a samurai! / True Samurai don't know the meaning of retreat. / I hope you thoroughly enjoy the taste of my sword!
- Victory: Kanbei is victorious! We shall meet again! / Raise your voices in victory! / No enemy can stand before Kanbei!
- Defeat: Preposterous! So many of Kanbei's forces defeated in such a short time? Withdraw! / Regardless of the odds, Kanbei should never lose this many units! Withdraw!
- Swap: Prepare yourself! Kanbei is here! / Let us fight with honor!
- Tag SONJ: KANB: On to the next battle! Yellow Comet... away! | SONJ: Father, wait! You forgot your sword! / KANB: I love you, Sonja! Do you hear, world? I love her! | SONJ: Father, stop! You're embarrassing me!
- Tag JAVI: KANB: Javier, let's move on to the next battlefield! | JAVI: Please, Sir Kanbei! Let me strike! / KANB: I shall cleave you in twain, with a single blow! | JAVI: You are as good as your legend, Sir Kanbei!

## KIND — Kindle — Bolt Guard [AV]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | BCTR |

### Statistics

- Hit: Anything chic
- Miss: Anything passé

### Day-to-Day (D2D)

> { +40 / +0 }% (owned units on properties).

- +40% attack (owned units on @PROP) <!-- KIND_d2d_prop_atk -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Urban Blight [3*]

> { +40 / +0 }% (owned units on properties). -3 HP damage (enemy units on properties).

- +40% attack (owned units on @PROP) <!-- KIND_cop_prop_atk -->
- -3 HP damage (enemy units on @PROP) <!-- KIND_cop_mapdmg -->

### SCOP — High Society [6*]

> { +90 / +0 }% (owned units on properties). { +3 / +0 }% per owned property (owned units).

- +90% attack (owned units on @PROP) <!-- KIND_scop_prop_atk -->
- +[{count:O:#@PROP} * 3]% attack (owned units) <!-- KIND_scop_per_prop_atk -->

### Elite Leader — Onyx Copter (from BCTR)

> Piperunner attack (ground, sea, air); mid-air movement 5; enemies it attacks get no terrain stars.

- (engine) force _DEF 0 (A terrain) — if {count:S:*:near(att,0)} > 0; target {"center":"def","expansion":"circle","radius":0,"level":"perfect"} <!-- KIND_elite_no_stars json -->

### Synergy

- JUGG: Fireworks [1*] +10
- KOAL: Flashpoint [1*] +10
- EMBE: Fire Starters [1*] +10
- VONB: Eternal Flame [1*] +10

### Quotes

- Power: So, you want to see me get serious? Very well! You asked for it! / Even the prettiest rose has thorns! / I am Kindle, Gorgeous AND Clever! / Let us play a more dangerous game, shall we? I grow weary of this. / Aha ha ha! Beg for mercy, rat! / Still putting up a fight? Unbelievable!
- Victory: Winning is almost as wonderful as I am. Aha ha ha! / I won again? This is getting so boring. / Aha ha ha! Pathetic.
- Defeat: Losing to you corn-fed country folk is enough to give me frown lines. / That was a bit of a disappointment.
- Swap: Aha ha ha! It's showtime! / I suppose we should switch.
- Tag JUGG: KIND: Come on, Jugger. Give me some sugar. | JUGG: Kindle...beautiful. Kindle...brilliant. / KIND: We won! Aha ha ha! Jugger, bring me some cake! | JUGG: Kindle eats... too much. Kindle will be...fat...
- Tag KOAL: KIND: Done? But I haven't even put my makeup on... | KOAL: Your beauty and power have no equal. / KIND: Ah ha ha! I am perfection itself! | KOAL: So it would seem.

## KOAL — Koal — Bolt Guard [AV]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | RECN |

### Statistics

- Hit: Proverbs, Ramen
- Miss: Fondue

### Day-to-Day (D2D)

> { +20 / +0 }% (owned units on roads and bridges).

- +20% attack (owned units on ROAD or BRDG or SBRG) <!-- KOAL_d2d_road_atk -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Forced March [3*]

> { +20 / +0 }% (owned units on roads and bridges). +1 movement (owned units).

- +20% attack (owned units on ROAD or BRDG or SBRG) <!-- KOAL_cop_road_atk -->
- +1 movement (owned units) <!-- KOAL_cop_move -->

### SCOP — Trail of Woe [5*]

> { +40 / +0 }% (owned units on roads and bridges). +2 movement (owned units).

- +40% attack (owned units on ROAD or BRDG or SBRG) <!-- KOAL_scop_road_atk -->
- +2 movement (owned units) <!-- KOAL_scop_move -->

### Elite Leader — Hot Tank (from RECN)

> Anti-Air attack against non-soldier ground units; if it attacks without moving first, it may still move afterwards (then only Wait).

- (engine) can move again (this unit) — if ({tgt:_TILES_MOVED} == 0) * ({tgt:_ATTACKS_MADE} == 1); target {"center":"att","expansion":"circle","radius":0,"level":"perfect"}; bucket "postCombat" <!-- KOAL_elite_move_after_attack json -->
- (engine) can act again (this unit) — if ({tgt:_TILES_MOVED} == 0) * ({tgt:_ATTACKS_MADE} == 1); target {"center":"att","expansion":"circle","radius":0,"level":"perfect"}; bucket "postCombat" <!-- KOAL_elite_move_after_attack_acted json -->
- (engine) set _TRAPPED "1" (S unit) — if ({tgt:_TILES_MOVED} == 0) * ({tgt:_ATTACKS_MADE} == 1); target {"center":"att","expansion":"circle","radius":0,"level":"perfect"} <!-- KOAL_elite_wait_after_move json -->

### Synergy

- JUGG: Power Surge [1*] +10
- KIND: Flashpoint [1*] +10
- ADDE: Creepy Crawly [1*] +10
- EMBE: Road Rage [1*] +10
- MARY: Paths of Blood [1*] +10

### Quotes

- Power: I will crush your units, one by one! / I am a warrior and a scholar. My victory is all but certain. / Heh heh heh. I'll not surrender! Bend your knees and beg for mercy! / Heh heh heh... None shall escape. / My speed knows no equal! / Heh heh heh... Fate has smiled on me this day!
- Victory: I have no equal on the field of war! / Wallow in your shame, swine! Wallow, I say! / Victory is no accident.
- Defeat: How? How could I lose to a miserable band of misfits such as this? / The shame...it burns like a brand.
- Swap: This isn't over yet... / Inflict pain...
- Tag JUGG: KOAL: We are Kindle's men. Her loyal vassals. | JUGG: You and I equal salt and pepper... Bacon and eggs... / KOAL: Jugger, tell me. What's inside your shell? | JUGG: Uh... Um... Er... Secret.
- Tag ADDE: KOAL: Heh heh heh... Other COs are soft... | ADDE: Heh heh heh... Like cotton candy. / KOAL: Heh heh heh... Hold nothing back! | ADDE: Heh he... Hmm. Odd. That is my motto, too.
- Tag KIND: KOAL: Our team is unrivaled. | KIND: But I'm more talented. / KOAL: I cannot tell a lie. You are a true beauty. | KIND: Aha ha ha! Tell me more! Tell me I'm modest!

## KOSH — Koshi — Jade Sun [JS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Palm computers
- Miss: Notepad

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- OZZY: Ramble On [2*] +15
- CARR: Otaku Attack [2*] +15
- ENIA: Hard Drive [1*] +10
- Faction {JS} +5
- ADDE: -10

### Classic block (CW): what Koshi plays in CWT until built

### Classic D2D

> Koshi's experience with intel analysis and computer networking allows him to hide his status from his opponents. (Hides D2D bar)

- (engine) set _SHOW_MORALE[S] 0 (E player) <!-- KOSH_d2d_hide_morale json -->

### Classic COP — Quirky Berzerky [3*]

> Scrambles enemy readouts. Opponents cannot view damage estimations and misreads Koshi's unit types. Damage fluctuates and enemies cannot activate powers. (SFW swap, no powers, +30%/-15%L, +15%/-30% enemy L)

- (engine) set _SHOW_TYPE[S] 0 (E player) <!-- KOSH_cop_hide_type json -->
- (engine) set _SHOW_PREVIEW[S] 0 (E player) <!-- KOSH_cop_hide_preview json -->
- (engine) set _POWER_LOCK 1 (E player) <!-- KOSH_cop_power_lock json -->
- +30 luck (owned units) <!-- KOSH_cop_pos_luck -->
- +15 bad luck (owned units) <!-- KOSH_cop_neg_luck -->
- +15 luck (enemy units) <!-- KOSH_cop_enemy_pos_luck -->
- +30 bad luck (enemy units) <!-- KOSH_cop_enemy_neg_luck -->

### Classic SCOP — Chicken Kick [8*]

> Enemies are faced with Fog of War and their vision is reduced to one. In addition, their power gauge does not charge. (Enemy FOW, enemy V reduced to 1, no gauge charge)

- (engine) set _FOG "{FOG} ^^ 4" (E player) <!-- KOSH_scop_fog json -->
- set vision to 1 (enemy units) <!-- KOSH_scop_vision -->
- (engine) set _CHARGE_RATE 0 (E player) <!-- KOSH_scop_no_charge json -->

## LASH — Lash — Black Hole [BH]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | RECN |

### Statistics

- Hit: Getting her way
- Miss: Not getting it

### Day-to-Day (D2D)

> { +10 / +0 }% per terrain star (owned units).

- +[{tile:=DEF} * 10]% attack (owned units) <!-- LASH_d2d_terrain_atk -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Terrain Tactics [4*]

> Perfect movement outside snow (owned units). +1 terrain star (owned units).

- (engine) perfect movement (owned units) — if 1 - {WEATHER:#SNOW} <!-- LASH_cop_movecost json -->
- +[{_HP} / 10]% defense (owned non-@SKY units) <!-- LASH_cop_star -->

### SCOP — Prime Tactics [7*]

> Perfect movement outside snow (owned units). Doubles terrain stars (owned units).

- (engine) perfect movement (owned units) — if 1 - {WEATHER:#SNOW} <!-- LASH_scop_movecost json -->
- +[{tile:=DEF} * {_HP} / 10]% defense (owned units) <!-- LASH_scop_double_stars -->

### Elite Leader — Spider-tank (from RECN)

> Tank cannon (6 ammo, ground and sea); 5 Infantry movement.

### Synergy

- SONJ: Brainstorm [1*] +10
- FLAK: Bruise Cruise [1*] +10
- HAWK: Rebel Yell [1*] +10
- MELA: Earthly Delight [1*] +10

### Quotes

- Power: Ooh!  You're so annoying!  I'm gonna have to get rid of you now! / You're no fun... I don't like you at all! / I've had enough!  I'm bored now! / Oooo, you're driving me nuts! / You want to match wits with me? You're so silly! / Tee hee! C'mon! Let's play!
- Victory: Hee hee hee... Hm? Broken already? / Tee hee hee! You're a loser! / Huh? That's all you got? Wow, you're no fun!
- Defeat: Boo! Nothing's going right! That's enough. I'm going home! / Oh, well. I guess I'll have to find someplace new to play. Toodles!
- Swap: Smashin' you is gonna be fun! / Tee hee hee!
- Tag SONJ: LASH: Tee hee hee! I'm going to break everything! | SONJ: I don't understand why we work so well together... / LASH: Tee hee hee! Get to the junkyard, losers! | SONJ: ...Humble. I like that.
- Tag HAWK: LASH: Are we, like, too strong? | HAWK: Don't get cocky. We must live to fight another day. / LASH: Next time I'll fight with one hand behind my back! | HAWK: Lash! No more games!
- Tag FLAK: LASH: Tee hee! We win, Flak! | FLAK: Grrr! Yeah! That was great! / LASH: Well, I took care of that... Where've you been? | FLAK: L-leave me alone!

## LEVE — Levenworth — Noir Enigma [NE]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Levenworth plays in CWT until built

### Classic D2D

> Unit firepower rises as his power gauge fills up. The more stars charged, the stronger his units. (+2 atk per charged power star)

- +[({plr:_MORALE} / {plr:_STAR_SIZE} |_) * 2]% attack (owned units) <!-- LEVE_d2d_star_atk -->

### Classic COP — Dark Miracle [4*]

> Units that have not carried out orders fully restore all HP at the end of his turn. Those that have moved only restore five HP. (+5HP moved units, +10HP unmoved units)

- (engine) heal 10 HP (owned units at end of turn) — if ({_MOVED} == 0) * ({_ACTED} == 0) <!-- LEVE_cop_heal_unmoved json -->
- (engine) heal 5 HP (owned units at end of turn) — if {_MOVED} > 0 <!-- LEVE_cop_heal_moved json -->

### Classic SCOP — Malediction [10*]

> Enemies with seven or less HP become paralyzed. Those unaffected have their HP reduced to seven. (Paralyze 7HP or less, others reduced to 7HP)

- (engine) stun (enemy units), 40 priority — if {_HP} <= 70 <!-- LEVE_scop_stun json -->
- (engine) set HP to 7 (enemy units) — if {_HP} > 70 <!-- LEVE_scop_reduce_hp json -->

## LIBE — Liberty — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Liberty plays in CWT until built

### Classic D2D

> +10% attack (owned tank units) +2 terrain stars (owned units within 5 radius from owned tank unit)

- +10% attack (owned @TNK units) <!-- LIBE_d2d_tank_atk -->
- (engine) add _DEF 2 (A terrain) — if ({count:O:*:near(tgt,0)} > 0) * ({dist:O:#@TNK} <= 5) <!-- LIBE_d2d_tile_def json -->

### Classic COP — Fortify [2*]

> +3 HP heal (owned tank units) Fuel Resupply (owned tank units)

- heal 3 HP (owned @TNK units) <!-- LIBE_cop_tank_heal -->
- refill fuel (owned @TNK units) <!-- LIBE_cop_tank_fuel -->

### Classic SCOP — Valkyrie Charge [5*]

> +2 movement (owned tank units) +50% attack (owned tank units)

- +2 movement (owned @TNK units) <!-- LIBE_scop_tank_move -->
- +50% attack (owned @TNK units) <!-- LIBE_scop_tank_atk -->

## LILY — Lily — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Lily plays in CWT until built

### Classic D2D

> -> Launch allows units to unload and act (move, attack, capture, etc. immediately after) +1 movement (owned transport units) Unload is replaced by Launch (owned units in transports start of turn)

- +1 movement (owned @TRN units) <!-- LILY_d2d_trn_move -->
- (engine) add_tag "LAUNCH" (O unit) — if ({_LOAD} != -1) <!-- LILY_d2d_launch_on json -->
- (engine) remove_tag "LAUNCH" (O unit) <!-- LILY_d2d_launch_off json -->

### Classic COP — Rabbit Math [3*]

> +1 movement (owned transport units) Can build mechs within load slot for -66% deployment cost (owned ground transport units)

- +1 movement (owned @TRN units) <!-- LILY_cop_trn_move -->
- (engine) add_tag "BUILD_MECH_IN_CARGO" (O unit) — if {tgt:#@TRN} * {tgt:#@GRD} <!-- LILY_cop_cargo_build json -->
- -66% unit cost (owned MECH units) <!-- LILY_cop_mech_cost -->

### Classic SCOP — Royal Flash [8*]

> Teleport random units into transports (owned foot-soldier units) +150% capture rate (owned foot-soldier units) Unload is replaced by Launch (owned foot-soldier units in transports)

- (engine) MOVE_UNIT (O unit) — if {tgt:#@FOT} * ({_LOAD} == -1); target {"center":"global","select":{"mode":"random","percent":100}} <!-- LILY_scop_teleport json -->
- +150% capture (owned @FOT units) <!-- LILY_scop_capture -->
- (engine) add_tag "LAUNCH" (O unit) — if {tgt:#@FOT} * ({_LOAD} != -1) <!-- LILY_scop_launch json -->

## LINN — Lin — 12th Battalion [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | RECN |

### Statistics

- Hit: Teasing
- Miss: Flying

### Day-to-Day (D2D)

> { +15 / +15 }% (owned ground units). { +1 / +0 }% per vision range (owned units).

- +15% attack (owned @GRD units) <!-- LINN_d2d_ground_atk -->
- +15% defense (owned @GRD units) <!-- LINN_d2d_ground_def -->
- +[{tgt:=VISION_OUT} * 1]% attack (owned units) <!-- LINN_d2d_vision_atk -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Night Vision [4*]

> +1 piercing vision (owned units). { +10 / +10 }% (owned ground units). { +2 / +0 }% per vision range (owned units).

- +1 vision (owned units) <!-- LINN_cop_vision -->
- (engine) set _VISION_TYPE "{d_VISION_TYPE} ^^ 1" (O unit) <!-- LINN_cop_piercing json -->
- +10% attack (owned @GRD units) <!-- LINN_cop_ground_atk -->
- +10% defense (owned @GRD units) <!-- LINN_cop_ground_def -->
- +[{tgt:=VISION_OUT} * 2]% attack (owned units) <!-- LINN_cop_vision_atk -->

### SCOP — Espionage [7*]

> +2 piercing vision (owned units). { +10 / +10 }% (owned ground units). { +4 / +0 }% per vision range (owned units).

- +2 vision (owned units) <!-- LINN_scop_vision -->
- (engine) set _VISION_TYPE "{d_VISION_TYPE} ^^ 1" (O unit) <!-- LINN_scop_piercing json -->
- +10% attack (owned @GRD units) <!-- LINN_scop_ground_atk -->
- +10% defense (owned @GRD units) <!-- LINN_scop_ground_def -->
- +[{tgt:=VISION_OUT} * 4]% attack (owned units) <!-- LINN_scop_vision_atk -->

### Elite Leader — Scout Buggy (from RECN)

> Artillery primary weapon with 1 ammo; double vision.

- (engine) add %VISION_OUT 100 (S unit) <!-- LINN_elite_vision json -->

### Quotes

- Power: Scout out the area. Double time! / A good army needs discipline. / The enemy is out there. I know it. / It's time to take the fight to the enemy. / Move out! If the enemy's out there, I want to know about it! / A tactician is only as good as her intelligence.
- Victory: We're out of danger...for now. / That was a tactical success. / Exactly as I planned...
- Defeat: I misjudged the enemy... a fatal error. / My intelligence was incomplete. Fall back.
- Swap: I'll take command. Report the enemy's position. / Let me see the map.

## MANE — Manes — ? [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Challenges
- Miss: Backstabbing

### Day-to-Day (D2D)

> +20% defense and +10% counterattack damage (owned units).

- +20% defense (owned units) <!-- MANE_d2d_def -->
- +10% counterattack damage (owned units) <!-- MANE_d2d_counter -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Rabid Bite [4*]

> 1 HP of damage to enemy units (non-lethal). Owned units heal 2 HP.

- -1 HP damage (enemy units) <!-- MANE_cop_bite -->
- heal 2 HP (owned units) <!-- MANE_cop_heal -->

### SCOP — Feast of the Moon [7*]

> 1 HP of damage to enemy units (non-lethal), and they lose half their remaining fuel. Owned units heal 4 HP.

- -1 HP damage (enemy units) <!-- MANE_scop_bite -->
- (engine) set fuel to [{tgt:_FUEL} / 2 |_] (enemy units) — if {tgt:_FUEL} > 0 <!-- MANE_scop_fuel json -->
- heal 4 HP (owned units) <!-- MANE_scop_heal -->

### Quotes

- Power: The moon is full. Feel my bite! / You want a challenge? You've found one! / Face me head-on, if you dare! / The pack feeds tonight! / Come at me from the front, like a true warrior! / Howl, my wolves! The hunt is on!
- Victory: A worthy hunt. / The pack has feasted well. / You faced me openly. I respect that.
- Defeat: Grr... You fought with honor. I accept it. / Stabbed in the back... I should have smelled it coming.
- Swap: Let me sink my teeth into this! / Out of my way! This fight is mine!

## MARN — Marne — ? [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Skydiving
- Miss: Caves

### Day-to-Day (D2D)

> +40% attack (owned Mechs, Artillery and Bombers). +10% attack (owned tanks).

- +40% attack (owned MECH or ARTY or BMBR units) <!-- MARN_d2d_atk -->
- +10% attack (owned @TNK units) <!-- MARN_d2d_tank -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Missile Strike [2*]

> Fires a 2x2 silo missile that deals 3 HP damage where you aim it.

- 1 2x2 3 HP damage missile (player targeted) <!-- MARN_cop_missile -->

### SCOP — Unbridled Fury [7*]

> Fires a 2x2 silo missile that deals 1-2 HP damage where your last unit was destroyed.

- (engine) set _CHANCE "1 |?_" (O player) <!-- MARN_scop_roll json -->
- (engine) add _HP "0 - ({plr:_CHANCE} + 1) * 10" (A unit) — target {"center":"lost","expansion":"mask","mask":[[1,1],[1,1]],"maskCenter":[0,0],"level":"perfect"} <!-- MARN_scop_missile json -->

### Quotes

- Power: Missiles away! / Target's marked! Let it fly! / Nothing like a little free fall to get the blood pumping! / You hit one of mine? I'll hit back twice as hard! / I'm all fury now! / Clear the skies! I'm bringing the boom!
- Victory: What a rush! / Mission accomplished. Now, who's up for skydiving? / Direct hit!
- Defeat: Ugh... this feels like being stuck in a cave. / Pull the ripcord! We're done here!
- Swap: Strap in! I'm taking over! / Let me drop in on this fight!

## MARY — Mary — Amber Blaze Mercenary [AB]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Cocktails
- Miss: Excuses

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- KOAL: Paths of Blood [1*] +10
- ERIC: Hands of the Underworld [1*] +10

### Classic block (CW): what Mary plays in CWT until built

### Classic D2D

> Units attacked by Mary cannot be repaired. She also captures properties faster after destroying a enemy on that property. (No repairs, +5 capture on said properties)

- (engine) add_tag "MARY_MARK" (E unit) — target {"center":"def","expansion":"circle","radius":0} <!-- MARY_d2d_mark json -->
- (engine) set _REPAIR_PCT 0 (E unit) — if {tgt:#MARY_MARK} <!-- MARY_d2d_no_repair json -->
- (engine) remove_tag "MARY_MARK" (E unit) — if {tgt:#MARY_MARK} <!-- MARY_d2d_unmark json -->
- (engine) add_tag "MARY_KILL" (A property) — if {def:_HP} <= 0; target {"center":"def","expansion":"circle","radius":0} <!-- MARY_d2d_kill_prop json -->
- (engine) add _CAPTURE_RATE 5 (O unit) — if {tile:#MARY_KILL} <!-- MARY_d2d_capture json -->

### Classic COP — Highway of Pain [4*]

> Units negates enemy terrain effects and cannot deploy or repair units. Her offensive tactics increase her offensive, however her defense is reduced. (110/90, enemy cannot deploy)

- +10% attack (owned units) <!-- MARY_cop_atk -->
- -10% defense (owned units) <!-- MARY_cop_def -->
- (engine) set _DEF 0 (A terrain) — if {count:E:*:near(tgt,0)} > 0 <!-- MARY_cop_no_terrain json -->
- (engine) set _REPAIR_PCT 0 (E unit) <!-- MARY_cop_no_repair json -->
- (engine) add 0 (E property) <!-- MARY_cop_no_build json -->

### Classic SCOP — Bloody Mary [7*]

> Enemy terrain effects decrease defense instead of increasing. Firepower rises, but defense is reduced. (Def star effect reversed 1.5x capturing. +10 D2D capture, 130/90)

- +30% attack (owned units) <!-- MARY_scop_atk -->
- -10% defense (owned units) <!-- MARY_scop_def -->
- (engine) set _DEF "0 - {d_DEF}" (A terrain) — if {count:E:*:near(tgt,0)} > 0 <!-- MARY_scop_reverse_terrain json -->
- +50% capture (owned units) <!-- MARY_scop_capture_mult -->
- (engine) add _CAPTURE_RATE 5 (O unit) — if {tile:#MARY_KILL} <!-- MARY_scop_capture_extra json -->

## MAXX — Max — Orange Star Army [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | BCTR |

### Statistics

- Hit: Weight Training
- Miss: Studying

### Day-to-Day (D2D)

> Non-soldier direct units +20% firepower. Indirect units -10% firepower and -1 range.

- +20% attack (owned @DIR non-@SLR units) <!-- MAXX_d2d_direct_atk -->
- -10% attack (owned @IND units) <!-- MAXX_d2d_indirect_atk -->
- -1 range (owned @IND units) <!-- MAXX_d2d_range -->

### Medallion — [[unnamed]]

- +30% attack (owned veteran+ @DIR non-@SLR units) <!-- MAXX_medallion_atk -->

### Commander Zone (COZ)

### COP — Max Force [3*]

> Non-soldier direct units +30% firepower and +1 movement.

- +30% attack (owned @DIR non-@SLR units) <!-- MAXX_cop_direct_atk -->
- +1 movement (owned @DIR non-@SLR units) <!-- MAXX_cop_move -->

### SCOP — Max Blast [6*]

> Non-soldier direct units +60% firepower and +2 movement.

- +60% attack (owned @DIR non-@SLR units) <!-- MAXX_scop_direct_atk -->
- +2 movement (owned @DIR non-@SLR units) <!-- MAXX_scop_move -->

### Elite Leader — Victory Copter (from BCTR)

> Mid-air movement (5), Fighter defense, can fire on dived subs.

### Synergy

- ANDY: Power Wrench [1*] +10
- GRIT: Big Country [1*] +10
- ERIC: Old Rivals [1*] +10
- SOPH: Show of Strength [1*] +10

### Quotes

- Power: Roll, tanks, roll! / Now you're gonna get hurt! / Hey!  Give up while you still can! / Wanna test might?  I won't lose! / That's enough!  Get outta the road! / Alright, the gloves are comin' off.
- Victory: That was a piece of cake! / Ha! It'll take more than that to beat me! / I'm on a roll!
- Defeat: Ouch... I let my guard down. / Oh, man! Not good! What are we supposed to do now!?
- Swap: I'll crush you like a paper cup! / Bring it on!
- Tag ANDY: MAXX: Who's next? Come on! I'm ready! | ANDY: Me, too! Whooo! / MAXX: I'll crush all enemies! | ANDY: And I'll fix all allies!
- Tag GRIT: MAXX: I'll win next time, too! | GRIT: You've got the big guns. Might as well use 'em. / MAXX: Grr! No one can stop me! | GRIT: Fulla beans today, aren't you, Max?

## MEIY — Meiyo — Yellow Comet Army [YC]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Meiyo plays in CWT until built

### Classic D2D

> The Imperial Guard centers on foot soldiers' superior defense, however damage dealt to them do not increase her power gauge. (100/120 no-charge foot)

- +20% defense (owned @FOT units) <!-- MEIY_d2d_foot_def -->
- (engine) set _CHARGE_RATE "0" (O unit) — if {tgt:#@FOT} <!-- MEIY_d2d_foot_no_charge json -->

### Classic COP — Teikou [2*]

> Increases range of indirect units by one space. (+1R indirects)

- +1 range (owned @IND units) <!-- MEIY_cop_ind_range -->

### Classic SCOP — Supreme Blockade [6*]

> Enemies can no longer move into spaces in range of her indirect units. (Enemies cannot enter indirect range)

- (engine) add_tag "BLOCKADE" (A terrain) — if {count:O:#@IND:in_range(tgt)} > 0 <!-- MEIY_scop_blockade json -->

## MELA — Melanthe — Black Hole Army [BH]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Botany
- Miss: Bovines

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- LASH: Earthly Delight [0*] +20
- FALC: Omnivore [1*] +10

### Classic block (CW): what Melanthe plays in CWT until built

### Classic D2D

> Effects of natural terrain are increased by one star. However, repairs on properties are halved. (+1 def star on plain/wood/reef/mountain, -1 repair)

- +[{_HP} / 10]% defense (owned units on PLIN or FRST or REEF or MNTN) <!-- MELA_d2d_natural_def -->
- -1 HP repair heal (owned properties) <!-- MELA_d2d_repair -->

### Classic COP — Synthetic Seedlings [3*]

> Effects of natural terrain are increased by two stars. Units on natural terrain restore three HP of health at the end of her turn. (+3HP +1 def star on P/W/R/M end of turn)

- +[{_HP} / 10]% defense (owned units on PLIN or FRST or REEF or MNTN) <!-- MELA_cop_natural_def -->
- heal 3 HP (owned units on PLIN or FRST or REEF or MNTN at end of turn) <!-- MELA_cop_natural_heal -->

### Classic SCOP — Agent Dreadroot [7*]

> Enemies on natural terrain suffer two HP of damage. In addition, allied units on natural terrain restore one HP of health. Enemy movement costs are increased by two. (2HP dmg enemies +1HP on P/W/R/M, +2 M cost)

- -2 HP damage (enemy units on PLIN or FRST or REEF or MNTN) <!-- MELA_scop_mapdmg -->
- heal 1 HP (allied units on PLIN or FRST or REEF or MNTN) <!-- MELA_scop_heal -->
- +2 movement cost (enemy units) <!-- MELA_scop_enemy_movecost -->

## MILE — Miles — ? [UW]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Quantum dimensions
- Miss: Dark rooms

### Day-to-Day (D2D)

> Units can place a decoy of themselves on a free tile next to them for 10% of their cost, using their action. Decoys can only move and wait, last 2 days, and are destroyed as soon as they are attacked.

- (engine) set _DECOY 10 (O player) <!-- MILE_d2d_decoy json -->
- (engine) set _DECOY_DAYS 2 (O player) <!-- MILE_d2d_decoy_days json -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Hologram Tactics [2*]

> Pick two of your units: they swap places.

- (engine) SWAP_UNITS (O player) <!-- MILE_cop_swap json -->

### SCOP — Amped Up [6*]

> +30 attack (owned non-foot units). Max HP rises to 130 and units heal +3 HP.

- +30% attack (owned non-@FOT units) <!-- MILE_scop_atk -->
- (engine) add +HP 30 (O unit) <!-- MILE_scop_max_hp json -->
- heal 3 HP (owned units), 60 priority <!-- MILE_scop_heal -->

### Quotes

- Power: Now you see them... now you don't! / Which one's the real one? Take a guess! / Quantum entanglement in action! / Every position is possible until you look. / Amplifying the field! Brace yourselves! / Reality is more flexible than you think.
- Victory: The probability of your victory has collapsed to zero. / You were fighting a hologram the whole time! / Fascinating results. Let's run it again!
- Defeat: That's not the outcome I calculated... / Somebody turn on the lights... I hate the dark.
- Swap: Swapping in! / Let me shift a few dimensions.

## MILO — Motorlord — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Milord plays in CWT until built

### Classic D2D

> TIRE A Movement (owned tread units) +2 movement (owned tires and tread units) +10% attack (owned tires and tread units)

- (engine) add_tag "@TIR" (O unit) — if {tgt:#@THR} <!-- MILO_d2d_tire_a_add json -->
- (engine) remove_tag "@THR" (O unit) — if {tgt:#@THR} <!-- MILO_d2d_tread_remove json -->
- +2 movement (owned @TIR or @BIK or @THR units) <!-- MILO_d2d_tt_move -->
- +10% attack (owned @TIR or @BIK or @THR units) <!-- MILO_d2d_tt_atk -->

### Classic COP — Mud Riders [3*]

> +1 movement (owned units) +0.2 HP per movement (owned attacking units)

- +1 movement (owned units) <!-- MILO_cop_move -->
- (engine) add _HP "{_TILES_MOVED} * 2" (O unit) — target {"center":"att","expansion":"circle","radius":0} <!-- MILO_cop_move_heal json -->

### Classic SCOP — Mud Kings [7*]

> +1 movement (owned units) +30% attack (owned units) +0.4 HP per movement (owned attacking units)

- +1 movement (owned units) <!-- MILO_scop_move -->
- (engine) add _HP "{_TILES_MOVED} * 4" (O unit) — target {"center":"att","expansion":"circle","radius":0} <!-- MILO_scop_move_heal json -->
- +30% attack (owned units) <!-- MILO_scop_atk -->

## MINA — Mina — Silver Climate [SC]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Victory
- Miss: Uncertainty

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- ARTE: Kinship's Bond [1*] +10
- JULI: Carrot and Stick [1*] +10
- XAVI: Kaleidoscope [1*] +10

### Classic block (CW): what Mina plays in CWT until built

### Classic D2D

> Mina's unstable emotional state resulted in no strengths or weaknesses for all types of unit. (Bland)

### Classic COP — Portent of Misfortune [3*]

> Unit's defenses may unexpectedly rise. (-50% enemy L)

- +50 bad luck (enemy units) <!-- MINA_cop_enemy_negluck -->

### Classic SCOP — Dark Lightning [6*]

> More expensive enemy units suffer five HP of damage. (5MD to 20% most expensive enemies)

- -5 HP damage (enemy units) <!-- MINA_scop_mapdmg -->

## MINM — Minamoto — Yellow Comet Army [YC]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Ricecakes
- Miss: Mackerel

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- KANB: Rising Sun [0*] +20
- SENS: Eastern Gale [0*] +15
- SANJ: Motherlode [0*] +10
- JAVI: Sword and Shield [0*] +10
- SABA: Dual Strike [0*] -20
- Faction {AB} -10

### Classic block (CW): what Minamoto plays in CWT until built

### Classic D2D

> Adept in mountainous regions, Minimoto's troops have increased firepower when nearby mountains. (+15 atk if within 2 spaces of a mountain)

- (engine) +15% attack (owned units) — if {dist:A:#MNTN} <= 2 <!-- MINM_d2d_mountain_atk json -->

### Classic COP — Wind Blade [2*]

> Units that inflict heavy damage the forces the enemy two spaces away and suffer any additional damage from collisions. (Knockback 2 if >40% dmg, 1HP dmg collisions)

- (engine) MOVE_UNIT "2" (E unit) — if {DMG_DEALT} > 40; target {"center":"def","expansion":"circle","radius":0,"level":"perfect"} <!-- MINM_cop_knockback json -->

### Classic SCOP — Storm Blades [6*]

> Units that inflict heavy damage the forces the enemy four spaces away and suffer any additional damage from collisions. Movement is increased by two. (Knockback 4 if >35% dmg, 1HP dmg collisions, +2M)

- (engine) MOVE_UNIT "4" (E unit) — if {DMG_DEALT} > 35; target {"center":"def","expansion":"circle","radius":0,"level":"perfect"} <!-- MINM_scop_knockback json -->
- +2 movement (owned units) <!-- MINM_scop_move -->

## MIRV — Mirvana — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Mirvana plays in CWT until built

### Classic D2D

> 120/100 vs. 10HP units

- (engine) +20% attack (owned units) — if {def:_HP} > 90 <!-- MIRV_d2d_full_hp json -->

### Classic COP — Utopia Strike [1*]

> Randomly strike a single enemy unit for 9HP damage

- -9 HP damage (enemy units) <!-- MIRV_cop_strike -->

### Classic SCOP — Dead Perfect [5*]

> +40% firepower vs. 10HP enemy units 2HP damage (enemy units less than 10HP)

- (engine) +40% attack (owned units) — if {def:_HP} > 90 <!-- MIRV_scop_full_hp json -->
- (engine) -2 HP damage (enemy units) — if {_HP} <= 90 <!-- MIRV_scop_damage json -->

## MISA — Misairu — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Misairu plays in CWT until built

### Classic D2D

> (+10/+25) (owned AAIR, MISS and CRUS units) +1 outer range (owned MISS units) -1 movement (owned air units)

- +10% attack (owned AAIR or MISS or CRUS units) <!-- MISA_d2d_amc_atk -->
- +25% defense (owned AAIR or MISS or CRUS units) <!-- MISA_d2d_amc_def -->
- +1 range (owned MISS units) <!-- MISA_d2d_miss_range -->
- -1 movement (owned @SKY units) <!-- MISA_d2d_air_move -->

### Classic COP — Geo Defense [3*]

> +50% defense (owned indirect units) +2 movement (owned MISS units)

- +50% defense (owned @IND units) <!-- MISA_cop_ind_def -->
- +2 movement (owned MISS units) <!-- MISA_cop_miss_move -->

### Classic SCOP — Inverse Geometry [5*]

> +40% defense (owned units within 2x2 range of owned indirect unit)

- (engine) +40% defense (owned units) — if {dist:O:#@IND} <= 2 <!-- MISA_scop_near_ind_def json -->

## NANA — Nana — Orange Star Army [OS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Artemis
- Miss: Ozzy

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- HACH: Loving Granddaddy [1*] +10
- JAKE: Pretty Power [1*] +10
- ARTE: [1*] +10

### Classic block (CW): what Nana plays in CWT until built

### Classic D2D

> Strong indirect attacks deal one HP of collateral damage to all nearby units.

- (engine) -1 HP damage (all units) — if {att:#@IND} * {att:owner} * ({att:_DMG_DEALT} >= 80); target {"center":"def","expansion":"mask","maskCenter":[1,1],"mask":[[0,1,0],[1,0,1],[0,1,0]],"level":"perfect"}; bucket "postCombat" <!-- NANA_d2d_splash json -->

### Classic COP — Chain Reaction [3*]

> Strong direct attacks deal two HP of damage to the nearest enemy unit. Indirect collateral damage is doubled and no longer damages Nana's units.

- (engine) -2 HP damage (enemy units) — if {att:#@DIR} * {att:owner} * ({tgt:_DIST_DEF} > 0) * ({att:_DMG_DEALT} >= 80); target {"center":"auto","expansion":"circle","radius":0,"level":"perfect","score":"1000 - {tgt:_DIST_DEF}","weights":{"E":1}}; bucket "postCombat" <!-- NANA_cop_chain json -->
- (engine) -2 HP damage (enemy units), 40 priority — if {att:#@IND} * {att:owner} * ({att:_DMG_DEALT} >= 80); target {"center":"def","expansion":"mask","maskCenter":[1,1],"mask":[[0,1,0],[1,0,1],[0,1,0]],"level":"perfect"}; bucket "postCombat"; disable {"ids":["NANA_d2d_splash"]} <!-- NANA_cop_splash json -->

### Classic SCOP — Explosive Tantrum [6*]

> Strong direct attacks deal two HP of damage to all units within a large blast radius. Nana's units remain unharmed by any collateral damage.

- (engine) -2 HP damage (enemy units) — if {att:#@DIR} * {att:owner} * ({att:_DMG_DEALT} >= 80); target {"center":"def","expansion":"mask","maskCenter":[2,2],"mask":[[0,0,1,0,0],[0,1,1,1,0],[1,1,0,1,1],[0,1,1,1,0],[0,0,1,0,0]],"level":"perfect"}; bucket "postCombat" <!-- NANA_scop_blast json -->
- (engine) -1 HP damage (enemy units), 40 priority — if {att:#@IND} * {att:owner} * ({att:_DMG_DEALT} >= 80); target {"center":"def","expansion":"mask","maskCenter":[1,1],"mask":[[0,1,0],[1,0,1],[0,1,0]],"level":"perfect"}; bucket "postCombat"; disable {"ids":["NANA_d2d_splash"]} <!-- NANA_scop_splash json -->

## NAPO — Napoleon — Black Hole Commander [BH]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Sudoku
- Miss: Horror movies

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- FLAK: Brain and Brawn [1*] +10
- ADDE: Snakes in the Grass [1*] +10
- LASH: +5
- GRAV: +5
- KIND: -20

### Classic block (CW): what Napoleon plays in CWT until built

### Classic D2D

> Unit defensive capabilities are unaffected by loss of HP. (HP loss doesn't affect def)

- (engine) set _DEF_HP "{+HP}" (O unit) <!-- NAPO_d2d_defhp json -->

### Classic COP — Survival Tactics [3*]

> Ground units restore 1.5 HP of health for each star inherent to their terrain. Air and naval units restore 3 HP of health. (+1.5HP land per def star, +3HP air/sea)

- (engine) add _HP "{tile:=DEF} * 15" (O unit) — if {tgt:#@GRD} <!-- NAPO_cop_heal_ground json -->
- heal 3 HP (owned @SKY or @WTR units) <!-- NAPO_cop_heal_airsea -->

### Classic SCOP — Last Stand [8*]

> Units fight as though they were four HP stronger and inflict extra damage relative to their terrain cover. (atk/def as +4HP, 0.5HP dmg per def star when atk)

- (engine) add +HP "40" (O unit) <!-- NAPO_scop_max_hp json -->
- heal 4 HP (owned units), 60 priority <!-- NAPO_scop_overheal -->
- (engine) add _DMG "{tile:=DEF} * 5" (O unit) <!-- NAPO_scop_terrain_dmg json -->

## NATA — Natalie — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Natalie plays in CWT until built

### Classic D2D

> (+15/+15) (owned air and sea units) -10% attack (owned units in non-Clear weather) -20% deployment costs (owned sea units)

- +15% attack (owned @SKY or @WTR units) <!-- NATA_d2d_airsea_atk -->
- +15% defense (owned @SKY or @WTR units) <!-- NATA_d2d_airsea_def -->
- (engine) -10% attack (owned units) — if 1 - {WEATHER:#CLEAR} <!-- NATA_d2d_weather json -->
- -20% unit cost (owned @WTR units) <!-- NATA_d2d_sea_cost -->

### Classic COP — Quickstrike [2*]

> Reanimate (owned naval and air units) -2 movement (owned units which waited this turn) -100% attack (owned units which waited this turn)

- reanimate (owned @SKY or @WTR units) <!-- NATA_cop_reanimate_acted+NATA_cop_reanimate_moved -->
- (engine) -2 movement (owned units) — if {_WAITED_NOW} <!-- NATA_cop_waited_move json -->
- (engine) -100% attack (owned units) — if {_WAITED_NOW} <!-- NATA_cop_waited_atk json -->

### Classic SCOP — Alpha Strike [6*]

> +20% attack (owned units) +1 movement (owned units) +1 movement (owned sea and air units) +40% defense (owned sea and air units)

- +20% attack (owned units) <!-- NATA_scop_atk -->
- +1 movement (owned units) <!-- NATA_scop_move -->
- +1 movement (owned @SKY or @WTR units) <!-- NATA_scop_airsea_move -->
- +40% defense (owned @SKY or @WTR units) <!-- NATA_scop_airsea_def -->

## NELL — Nell — Orange Star Commander [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | TANK |

### Statistics

- Hit: Willful Students
- Miss: Downtime

### Day-to-Day (D2D)

> Born under a lucky star: +10% maximum luck for all units.

- +10 luck (owned units) <!-- NELL_d2d_luck -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Lucky Star [3*]

> +40% maximum luck for all units.

- +40 luck (owned units) <!-- NELL_cop_luck -->

### SCOP — Lady Luck [6*]

> +80% maximum luck for all units.

- +80 luck (owned units) <!-- NELL_scop_luck -->

### Elite Leader — Jinx Tank (from TANK)

> Jinx: an enemy unit hitting this unit gets negative luck equal to this unit's positive luck.

- (engine) +[{sum:S:+POS_LUCK:near(def,0)}] bad luck (enemy units) — if {count:S:*:near(def,0)} > 0; target {"center":"att","expansion":"circle","radius":0,"level":"perfect"}; bucket "preCombat" <!-- NELL_elite_jinx json -->

### Synergy

- RACH: Windfall [1*] +10

### Quotes

- Power: Luck IS a skill! / Hmm... Time to get serious! / I'm just getting started! / Don't hate me just because I'm lucky! / Everything will work out! / I'm feelin' lucky!
- Victory: Did I go too far? / Lady luck was with me! / ...And that's how it's done.
- Defeat: Seems like I just wasn't lucky enough... / Congratulations! You've beaten me!
- Swap: I hope I get lucky... / Let's get down to business!
- Tag RACH: NELL: Huh. We won. Lucky us. | RACH: Don't be such a downer, Nell. Smiling won't kill you! / NELL: Nice battle, Rachel. You earn a passing grade. | RACH: I had a good teacher!

## OLAF — Olaf — Blue Moon Commander [BM]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | MDTK |

### Statistics

- Hit: Warm Boots
- Miss: Rain Clouds

### Day-to-Day (D2D)

> Immune to snow, but rain hits his units like snow.

- (engine) add_tag "IMMUNE_SNOW" (O unit) <!-- OLAF_d2d_snow_immune json -->
- (engine) add %FUEL 100 (O unit) — if {WEATHER:#RAIN} <!-- OLAF_d2d_rain_fuel json -->
- -1 movement (owned units in Rain weather) <!-- OLAF_d2d_rain_move -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Blizzard [3*]

> Causes heavy snow for 1 day.

- set weather to heavy Snow (all terrain) <!-- OLAF_cop_weather -->

### SCOP — Winter Fury [7*]

> Causes heavy snow for 1 day and deals 2 HP damage to all enemy units.

- set weather to heavy Snow (all terrain) <!-- OLAF_scop_weather -->
- -2 HP damage (enemy units) <!-- OLAF_scop_damage -->

### Elite Leader — Tundra Tank (from MDTK)

> Own pocket CO zone of range 0-1; +7% Light Snow chance; hidden in snow on forest or reef.

- (engine) set _OUTER_POCKET 0 (S unit) <!-- OLAF_elite_pocket json -->
- (engine) add _OUTER_POCKET 1 (S unit) <!-- OLAF_elite_pocket_plus json -->

### Synergy

- GRIT: Snow Patrol [1*] +10
- TEMP: Snowball Effect [1*] +10
- AIRA: Endless Storm [1*] +10
- WALT: Hoarfrost [1*] +10
- ALEX: Iron Fist [1*] +10

### Quotes

- Power: Oho ho ho.  Do you think your pitiful troops can stand the cold? / Neither man nor machine can withstand the fury of nature! / You're going to regret challenging me! / Let the winds of war bring snow! / I'll bury you! / Your weapons are powerless before the might of nature!
- Victory: Olaf's troops know no match! / I won! ...That is...we won! / In the end, Olaf stands victorious!
- Defeat: Unbelievable! We've been forced to withdraw? What's going on? / Next time, I will give them a display of true might! Mark my words!
- Swap: I'll teach you the meaning of power! / Finally, my turn!
- Tag GRIT: OLAF: Come on, Grit! Put your heart in it! | GRIT: Yessir, I'll try that, O Bearded One. / OLAF: Oh, Bluuuuue Moooooon... My home and native land! | GRIT: ...Does he have to sing every time we win? / GRIT: Hey, if you want to fight this one, I'll just nap... | OLAF: Grit! You little...! / GRIT: If it snows, it's all you. | OLAF: Snow or rain or sun... I can handle anything!

## ORWE — Orwell — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Orwell plays in CWT until built

### Classic D2D

> -1 vision (enemy units) -10% income (enemy players)

- -1 vision (enemy units) <!-- ORWE_d2d_vision -->
- -10% income (enemy properties) <!-- ORWE_d2d_income -->

### Classic COP — Surveillance [3*]

> Piercing Vision (owned units) +10 defense (owned units) -1 vision (enemy units)

- (engine) add_tag "PIERCE_VISION" (O unit) <!-- ORWE_cop_pierce json -->
- +10% defense (owned units) <!-- ORWE_cop_defense -->
- -1 vision (enemy units) <!-- ORWE_cop_vision -->

### Classic SCOP — Interception [6*]

> Piercing Vision (owned units) +20 defense (owned units) Vision is reduced to 1 (enemy units)

- (engine) add_tag "PIERCE_VISION" (O unit) <!-- ORWE_scop_pierce json -->
- +20% defense (owned units) <!-- ORWE_scop_defense -->
- force vision to 1 (enemy units), 90 priority <!-- ORWE_scop_vision -->

## OZZY — Ozzy — Amber Blaze Idealist [AB]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Mind games
- Miss: Waiting

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- ALXS: Whole Lotta Love [2*] +10
- RACH: Eruption [1*] +5
- KOSH: Ramble On [1*] +10
- SOPH: +10
- FLAK: -10
- EPOC: -20

### Classic block (CW): what Ozzy plays in CWT until built

### Classic D2D

> Ozzy's defensive tactics lowers the amount of damage his units take. (+10 def when atking until end of turn)

- (engine) add_tag "OZZY_ATKD" (O unit) — target {"center":"att","expansion":"circle","radius":0} <!-- OZZY_d2d_atk_tag json -->
- +10% defense (owned OZZY_ATKD units) <!-- OZZY_d2d_def -->
- (engine) remove_tag "OZZY_ATKD" (O unit) — if {tgt:#OZZY_ATKD} <!-- OZZY_d2d_clear json -->

### Classic COP — Hammer On [3*]

> Units gain a modest defense boost. Enemy counterattacks are less effective. (100/120, -40 enemy counter)

- +20% defense (owned units) <!-- OZZY_cop_def -->
- -40% counterattack damage (enemy units) <!-- OZZY_cop_enemy_counter -->

### Classic SCOP — Grand Finale [6*]

> Defense rises dramatically. Counterattack strength is doubled. (100/120, +40 def 2x counter when atking)

- +20% defense (owned units) <!-- OZZY_scop_def -->
- +40% defense (owned OZZY_ATKD units) <!-- OZZY_scop_atk_def -->
- +100% counterattack damage (owned units) <!-- OZZY_scop_counter -->

## PENY — Penny — Intelligent Defense Systems [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | RCKT |

### Statistics

- Hit: Mr. Bear
- Miss: Broken Toys

### Day-to-Day (D2D)

> Immune to weather effects (owned units). { +5 / +5 }% (owned units).

- (engine) add_tag "IMMUNE_WEATHER" (O unit) <!-- PENY_d2d_weather_immune json -->
- +5% attack (owned units) <!-- PENY_d2d_all_atk -->
- +5% defense (owned units) <!-- PENY_d2d_all_def -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Stormfront [4*]

> Random weather for 1 day.

- (engine) set _CHANCE "99 |?_" (O player) <!-- PENY_cop_weather_roll json -->
- (engine) set weather to heavy Snow (all terrain) — if ({plr:_CHANCE} >= 0) * ({plr:_CHANCE} < 25) <!-- PENY_cop_weather_S json -->
- (engine) set weather to heavy Rain (all terrain) — if ({plr:_CHANCE} >= 25) * ({plr:_CHANCE} < 50) <!-- PENY_cop_weather_R json -->
- (engine) set weather to heavy Sandstorm (all terrain) — if ({plr:_CHANCE} >= 50) * ({plr:_CHANCE} < 75) <!-- PENY_cop_weather_D json -->
- (engine) set weather to heavy Heatwave (all terrain) — if ({plr:_CHANCE} >= 75) * ({plr:_CHANCE} < 100) <!-- PENY_cop_weather_H json -->

### SCOP — Enigma [8*]

> Random weather for 3 days.

- (engine) set _CHANCE "99 |?_" (O player) <!-- PENY_scop_weather_roll json -->
- (engine) set weather to heavy Snow (all terrain) — if ({plr:_CHANCE} >= 0) * ({plr:_CHANCE} < 25) <!-- PENY_scop_weather_S json -->
- (engine) set weather to heavy Rain (all terrain) — if ({plr:_CHANCE} >= 25) * ({plr:_CHANCE} < 50) <!-- PENY_scop_weather_R json -->
- (engine) set weather to heavy Sandstorm (all terrain) — if ({plr:_CHANCE} >= 50) * ({plr:_CHANCE} < 75) <!-- PENY_scop_weather_D json -->
- (engine) set weather to heavy Heatwave (all terrain) — if ({plr:_CHANCE} >= 75) * ({plr:_CHANCE} < 100) <!-- PENY_scop_weather_H json -->
- (engine) add _WEATHER_DAYS 2 (S player) <!-- PENY_scop_weather_days json -->

### Elite Leader — Missile Battery (from RCKT)

> Missiles anti-air attack; destroyed enemies explode for 2 HP in range 0-2.

### Quotes

- Power: Tee hee hee! / Dimensional index rising, nonlinear oscillator producing fluid bifur ...BOOM! / Go boom now! BOOOOOOM! / Do you like Mr. Bear? He HATES you! / Stormfront! STORMFRONT! / Penny doesn't understand. But Mr. Bear does. Yay!
- Victory: Hey, Mr. Bear. We won! / BOOOOOOOOOOOM! Tee hee hee! / Daddy will be happy!
- Defeat: Mr. Bear is sad now... / Waaah! Penny's toys broke!
- Swap: Penny's turn! Tee hee hee! / Mr. Bear wants to play!

## PETE — Peter — Green Earth Commander [GE]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Loyal soldiers
- Miss: Electric razors

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- SENS: Senior Strike [1*] +10
- EAGL: Sky Tactics [1*] +10
- JESS: +5
- ADDE: -10

### Classic block (CW): what Peter plays in CWT until built

### Classic D2D

> Peter's units plow through enemy direct-combat units with ease. However, thicker terrain weakens his attacks. (115/100 vs directs, -5 atk per enemy def star)

- +15% attack (owned units vs. enemy @DIR units) <!-- PETE_d2d_atk_vs_dir -->
- (engine) +[-5 * {tile:=DEF}]% attack (owned units) — if {tile:=DEF} > 0 <!-- PETE_d2d_terrain_penalty json -->

### Classic COP — General Offensive [2*]

> Firepower increases against enemy direct-combat units. (135/100 vs directs)

- +20% attack (owned units vs. enemy @DIR units) <!-- PETE_cop_atk_vs_dir -->

### Classic SCOP — Bombing Run [5*]

> Land and naval units not on a property suffer 2 HP of damage. (2 dmg to non-air units not on properties)

- -2 HP damage (enemy non-@SKY units on non-@PROP) <!-- PETE_scop_bombing_run -->

## PYRE — Pyre — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Pyre plays in CWT until built

### Classic D2D

> -10% defense (owned units) Spend 10 fuel to gain +30% attack (owned attacking ground and air units)

- -10% defense (owned units) <!-- PYRE_d2d_def -->
- (engine) add_tag "PYRE_BURN" (O unit) — if ({tgt:#@GRD} + {tgt:#@SKY} > 0) * (1 - {IS_COUNTER}) * ({_FUEL} >= 10); target {"center":"att","expansion":"circle","radius":0} <!-- PYRE_d2d_burn_mark json -->
- -10 fuel (owned PYRE_BURN units) <!-- PYRE_d2d_burn_fuel -->
- +30% attack (owned PYRE_BURN units) <!-- PYRE_d2d_burn_atk -->
- (engine) remove_tag "PYRE_BURN" (O unit) — if {tgt:#PYRE_BURN} <!-- PYRE_d2d_burn_unmark json -->

### Classic COP — Termite [3*]

> +10% attack per enemy defense star (owned units) Spend 20 fuel to gain +30% attack (owned attacking ground and air units)

- (engine) action (O unit) <!-- PYRE_cop_replace_burn json -->
- +[{tile:=DEF} * 10]% attack (owned units) <!-- PYRE_cop_def_stars -->
- (engine) add_tag "PYRE_BURN" (O unit) — if ({tgt:#@GRD} + {tgt:#@SKY} > 0) * (1 - {IS_COUNTER}) * ({_FUEL} >= 20); target {"center":"att","expansion":"circle","radius":0} <!-- PYRE_cop_burn_mark json -->
- -20 fuel (owned PYRE_BURN units) <!-- PYRE_cop_burn_fuel -->
- +30% attack (owned PYRE_BURN units) <!-- PYRE_cop_burn_atk -->
- (engine) remove_tag "PYRE_BURN" (O unit) — if {tgt:#PYRE_BURN} <!-- PYRE_cop_burn_unmark json -->

### Classic SCOP — Prometheus [7*]

> -2 HP damage (enemy units) Spend 30 fuel to gain +30% attack (owned attacking ground and air units)

- (engine) action (O unit) <!-- PYRE_scop_replace_burn json -->
- -2 HP damage (enemy units) <!-- PYRE_scop_damage -->
- (engine) add_tag "PYRE_BURN" (O unit) — if ({tgt:#@GRD} + {tgt:#@SKY} > 0) * (1 - {IS_COUNTER}) * ({_FUEL} >= 30); target {"center":"att","expansion":"circle","radius":0} <!-- PYRE_scop_burn_mark json -->
- -30 fuel (owned PYRE_BURN units) <!-- PYRE_scop_burn_fuel -->
- +30% attack (owned PYRE_BURN units) <!-- PYRE_scop_burn_atk -->
- (engine) remove_tag "PYRE_BURN" (O unit) — if {tgt:#PYRE_BURN} <!-- PYRE_scop_burn_unmark json -->

## RACH — Rachel — Orange Star Army [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | FTNK |

### Statistics

- Hit: Hard Work
- Miss: Excuses

### Day-to-Day (D2D)

> Units repair +1 HP more on her properties.

- +1 HP repair heal (owned properties) <!-- RACH_d2d_repair -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Lucky Lass [3*]

> +20% maximum luck. Launches a missile that deals 3 HP damage in a 2-space radius.

- +20 luck (owned units) <!-- RACH_cop_luck -->
- 1 [0~2] range 3 HP damage missile (highest HP targeted enemy units) <!-- RACH_cop_missile1 -->

### SCOP — Covering Fire [6*]

> Launches three missiles, each dealing 3 HP damage in a 2-space radius: at the most HP, the most value and the most soldiers.

- 1 [0~2] range 3 HP damage missile (highest HP targeted enemy units) <!-- RACH_scop_missile1 -->
- 1 [0~2] range 3 HP damage missile (highest cost targeted enemy units) <!-- RACH_scop_missile2 -->
- 1 [0~2] range 3 HP damage missile (highest @SLR targeted enemy units) <!-- RACH_scop_missile3 -->

### Elite Leader — Medic Tank (from FTNK)

> Recon machine gun instead of the Flame Tank's; First Aid: a 2 HP healing shot at range 0-2 instead of the Flare.

### Synergy

- NELL: Windfall [1*] +10
- JAKE: Orange Crush [1*] +10
- ARTE: Ray of Hope [1*] +10
- OZZY: Eruption [1*] +10

### Quotes

- Power: I will protect this land to the end! / This time, I'm serious! / You don't have a chance! / I'm going to send you packing! / Don't pick a fight with me! / Finally, some real competition!
- Victory: Another one down... Who's next? / I never give up. / Don't take me lightly just because I'm cute!
- Defeat: You beat me! Hmmm... Not bad! / You've got to be kidding me!
- Swap: Get on the ready line! / Where are you looking? You're fighting ME!
- Tag JAKE: RACH: Perfect! Keep it up, Jake! | JAKE: That was sweet! / RACH: Don't underestimate Orange Star tactics! | JAKE: And don't underestimate our COs, either!
- Tag NELL: RACH: Not bad, huh, Sis? Whooo! Yeah! We rule! Yeah! | NELL: Exciteable, aren't you? / RACH: Don't like facing sisters? You're just unlucky! | NELL: Weird... I feel a little guilty.

## RATT — Rattigan — Yellow Comet Army [YC]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Yellow Comet
- Miss: Infestations

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- GRIM: Cleaning House [1*] +10
- KANB: Former Glory [1*] +10

### Classic block (CW): what Rattigan plays in CWT until built

### Classic D2D

> Rattigan's ground troops are trained to be extremely capable at dealing with large regiments of units at a time, but are taken off guard by lone units. (110/100 vs units 2 spaces of apart, 90/100 vs lone ground)

- (engine) +10% attack (owned units) — if {count:E:*:near(def,2)} > 1 <!-- RATT_d2d_atk_vs_group json -->
- (engine) -10% attack (owned units) — if {def:#@GRD} * ({count:E:*:near(def,2)} <= 1) <!-- RATT_d2d_atk_vs_lone_ground json -->

### Classic COP — Raid [3*]

> Receives a small offensive boost when attacking enemies in groups. Movement is increased by one space. (115/100 atking groups, +1M)

- (engine) +5% attack (owned units) — if {count:E:*:near(def,2)} > 1 <!-- RATT_cop_atk_vs_group json -->
- +1 movement (owned units) <!-- RATT_cop_move -->

### Classic SCOP — The Sweep [7*]

> Receives a firepower and defense boost for engaging enemies in groups. Enemy units suffer one HP of damage. (140/120 atking groups, 1MD +0.5 dmg per unit in 2 spaces)

- (engine) +30% attack (owned units) — if {count:E:*:near(def,2)} > 1 <!-- RATT_scop_atk_vs_group json -->
- (engine) +20% defense (owned units) — if {count:E:*:near(att,2)} > 1 <!-- RATT_scop_def_vs_group json -->
- (engine) add _HP "-10 - 5 * ({count:E:*:near(tgt,2)} - 1)" (E unit) <!-- RATT_scop_sweep json -->

## RICA — Ricard — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Ricard plays in CWT until built

### Classic D2D

> -10% attack (owned units) +5% attck per fuel spent (owned units)

- -10% attack (owned units) <!-- RICA_d2d_atk -->
- +[{_FUEL_SPENT} * 5]% attack (owned units) <!-- RICA_d2d_fuel_atk -->

### Classic COP — Honour Charge [3*]

> +1 movement (owned units) Perfect movement (owned units in clear weather)

- +1 movement (owned units) <!-- RICA_cop_move -->
- perfect movement (owned units in Clear weather) <!-- RICA_cop_perfect -->

### Classic SCOP — Calvary Charge [7*]

> Reanimate (owned spawned vehicle units) +2 movement (owned units) Perfect movement (owned units in clear weather)

- +2 movement (owned units) <!-- RICA_scop_move -->
- perfect movement (owned units in Clear weather) <!-- RICA_scop_perfect -->
- reanimate (owned @VEH units) <!-- RICA_scop_reanimate_acted+RICA_scop_reanimate_moved -->

## ROBO — Robo-Andy — Orange Star Reserves [OS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Puppet Shows
- Miss: Housework

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- LASH: +15
- ANDY: +10

### Classic block (CW): what Robo-Andy plays in CWT until built

### Classic D2D

> Superior AI allows for more efficient command of troops, but has difficulty controlling his powers.

- (engine) +10% attack (owned units) — if {plr:_MORALE} < 2 * {plr:_STAR_SIZE} <!-- ROBO_d2d_atk json -->
- (engine) +10% defense (owned units) — if {plr:_MORALE} < 2 * {plr:_STAR_SIZE} <!-- ROBO_d2d_def json -->
- (engine) -20% attack (owned units) — if {plr:_MORALE} >= 2 * {plr:_STAR_SIZE} <!-- ROBO_d2d_charged json -->

### Classic COP — Cooldown [2*]

> Restores two HP to all units. Firepower and defense increases. This power cannot be activated if he has 3 or more stars charged.

- heal 2 HP (owned units) <!-- ROBO_cop_heal -->

### Classic SCOP — Critical Mass [6*]

> Restores one HP to a unit every time they engage an enemy. If Robo-Andy suffers a loss, two HP of damage is inflicted to the offending enemy unit.

- heal 1 HP (owned units) <!-- ROBO_scop_heal_att -->
- heal 1 HP (owned units) <!-- ROBO_scop_heal_def -->
- -2 HP damage (enemy units) <!-- ROBO_scop_revenge -->

## ROBS — Robosturm — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Robosturm plays in CWT until built

### Classic D2D

> (-20%/+20%). Perfect movement in clear weather.

- -20% attack (owned units) <!-- ROBS_d2d_atk -->
- +20% defense (owned units) <!-- ROBS_d2d_def -->
- (engine) perfect movement (owned units) — if {WEATHER:#CLEAR} * ({_COST[*]} > 0) <!-- ROBS_d2d_clear_movecost json -->

### Classic COP — Meteor Crash [6*]

> 4 HP damage 3x3 meteor targeting the enemy's most valuable units. (+10%/+10%)

- 1 3x3 4 HP damage missile (highest funds targeted enemy units) <!-- ROBS_cop_meteor -->
- +10% attack (owned units) <!-- ROBS_cop_atk -->
- +10% defense (owned units) <!-- ROBS_cop_def -->

### Classic SCOP — Asteroid Crash [10*]

> 8 HP damage 3x3 meteor targeting the enemy's most valuable units. (+20%/+20%)

- 1 3x3 8 HP damage missile (highest funds targeted enemy units) <!-- ROBS_scop_meteor -->
- +20% attack (owned units) <!-- ROBS_scop_atk -->
- +20% defense (owned units) <!-- ROBS_scop_def -->

## SABA — Sabaki — Amber Blaze Idealist [AB]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Spare Parts
- Miss: Poverty

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- SONJ: Perception Patch [1*] +10
- AINN: Visionary [2*] +10
- KANB: -10

### Classic block (CW): what Sabaki plays in CWT until built

### Classic D2D

> Highly skilled at salvaging parts, Sabaki's units can steal HP from enemies. (+0.1HP per HP dmg, +0.2HP per kill, heal before counter)

- (engine) add _HP "(0 - ((0 - ({DMG})) ^^ (0 - ({def:_HP})))) / 10 + ({DMG} >= {def:_HP}) * 2" (O unit) — target {"center":"att","expansion":"circle","radius":0} <!-- SABA_d2d_heal json -->

### Classic COP — Speed Salvage [3*]

> Units can steal even more HP, and their defense rises the more damage they inflict. (Heal after counter, +5 def per HP healed)

- (engine) add 0 (O unit) <!-- SABA_cop_disable_d2d json -->
- (engine) add _HP "{DMG_DEALT} / 10 + ({def:_HP} <= 0) * 2" (O unit) — target {"center":"att","expansion":"circle","radius":0} <!-- SABA_cop_heal json -->
- (engine) add _SALVAGE "{DMG_DEALT} / 10 + ({def:_HP} <= 0) * 2" (O unit) — target {"center":"att","expansion":"circle","radius":0} <!-- SABA_cop_salvage json -->
- +[{_SALVAGE} / 2]% defense (owned units) <!-- SABA_cop_def -->

### Classic SCOP — Rejuvenation Raid [6*]

> Units heal HP equal to the amount of damage they inflict. (130/100, +1HP per HP dmg, heal after counter)

- (engine) add 0 (O unit) <!-- SABA_scop_disable_d2d json -->
- +30% attack (owned units) <!-- SABA_scop_atk -->
- (engine) add _HP "{DMG_DEALT} + ({def:_HP} <= 0) * 2" (O unit) — target {"center":"att","expansion":"circle","radius":0} <!-- SABA_scop_heal json -->

## SALL — Sally — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Sally plays in CWT until built

### Classic D2D

> Tire units have perfect movement and +20% defense. Units next to tire units are fully resupplied.

- (engine) perfect movement (owned units) — if {tgt:#@TIR} * ({_COST[*]} > 0) <!-- SALL_d2d_tire_movecost json -->
- +20% defense (owned @TIR units) <!-- SALL_d2d_tire_def -->
- (engine) refill fuel (owned units at start of turn) — if ({count:O:#@TIR:near(tgt,1)} - {tgt:#@TIR}) > 0 <!-- SALL_d2d_refuel json -->
- (engine) refill ammo (owned units at start of turn) — if ({count:O:#@TIR:near(tgt,1)} - {tgt:#@TIR}) > 0 <!-- SALL_d2d_rearm json -->

### Classic COP — Fixer-Upper [2*]

> Repaired units heal 2 HP. +1 move for tire units. Repaired and tire units gain +20% attack.

- (engine) heal 2 HP (owned units) — if {_REPAIRED} <!-- SALL_cop_heal json -->
- +1 movement (owned @TIR units) <!-- SALL_cop_move -->
- (engine) +20% attack (owned units) — if ({_REPAIRED} + {tgt:#@TIR}) > 0 <!-- SALL_cop_atk json -->

### Classic SCOP — Roadside Assistance [8*]

> Repaired units can move again and heal 4 HP. +2 move for tire units. Repaired and tire units gain +40% attack.

- (engine) can act again (owned units) — if {_REPAIRED} <!-- SALL_scop_reanimate_acted json -->
- (engine) can move again (owned units) — if {_REPAIRED} <!-- SALL_scop_reanimate_moved json -->
- (engine) heal 4 HP (owned units) — if {_REPAIRED} <!-- SALL_scop_heal json -->
- +2 movement (owned @TIR units) <!-- SALL_scop_move -->
- (engine) +40% attack (owned units) — if ({_REPAIRED} + {tgt:#@TIR}) > 0 <!-- SALL_scop_atk json -->

## SAMI — Sami — Orange Star Army [OS]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | MECH |

### Statistics

- Hit: Chocolate
- Miss: Cowards

### Day-to-Day (D2D)

> Foot soldiers +20% firepower. Soldiers +50% capture rate. Other direct units -10% firepower. Transports +1 movement.

- +50% capture (owned @SLR units) <!-- SAMI_d2d_capture -->
- +20% attack (owned @FOT units) <!-- SAMI_d2d_foot_atk -->
- -10% attack (owned @DIR non-@FOT units) <!-- SAMI_d2d_direct_atk -->
- +1 movement (owned @TRN units) <!-- SAMI_d2d_transport_move -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Double Time [3*]

> Foot soldiers +20% firepower and +1 movement. Soldiers +50% capture rate.

- +50% capture (owned @SLR units) <!-- SAMI_cop_capture -->
- +20% attack (owned @FOT units) <!-- SAMI_cop_foot_atk -->
- +1 movement (owned @FOT units) <!-- SAMI_cop_move -->

### SCOP — Victory March [8*]

> Foot soldiers +50% firepower and +2 movement. Soldiers capture in one turn (+2000% capture rate).

- +2000% capture (owned @SLR units) <!-- SAMI_scop_capture -->
- +50% attack (owned @FOT units) <!-- SAMI_scop_foot_atk -->
- +2 movement (owned @FOT units) <!-- SAMI_scop_move -->

### Elite Leader — Commando (from MECH)

> 4 movement.

- set movement to 4 (this unit) <!-- SAMI_elite_move -->

### Synergy

- EAGL: Earth and Sky [1*] +10
- SONJ: Girl Power [1*] +10

### Quotes

- Power: You're not bad!  Now it's my turn! / All right!  Time to end this! / Infantry... Assault! / Ready or not, here I come! / All right, it's make-or-break time! / Move out, grunts!
- Victory: Mission accomplished! Awaiting orders! / Commandos always complete their mission. / Score one for the grunts!
- Defeat: Things would be easier if we had more infantry units... / Next time's for real. I won't lose focus.
- Swap: Roger! Advance to the front lines! / Ready for duty!
- Tag SONJ: SAMI: Thanks for the support, Sonja! | SONJ: Let's do this again sometime. / SAMI: Don't ignore us because we're girls! | SONJ: Our team is second to none.
- Tag EAGL: SAMI: See, Eagle? I can totally help! | EAGL: It's true. Let's team up next time, too. / SAMI: Success! Let's move out, Eagle. | EAGL: Don't worry. I've got your back.

## SANJ — Sanjuro — Yellow Comet Army [YC]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Honest Work
- Miss: Shady Business

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- HACH: Risky Business [1*] +10
- SASH: Break the Bank [1*] +10
- KANB: Samurai Steel [1*] +10
- JAVI: Knights Errant [1*] +10

### Classic block (CW): what Sanjuro plays in CWT until built

### Classic D2D

> A keen mind for his finances, he spends more for better equipment when there's a surplus and focuses on getting the best deal when he's pressed for money. (+2atk +1%costs 10%G>income, -1atk -2%costs 10%G<income)

- (engine) +[2 * (({plr:_FUNDS} - {plr:_TOTAL_INCOME}) * 10 / {plr:_TOTAL_INCOME} |_)]% attack (owned units) — if ({plr:_TOTAL_INCOME} > 0) * ({plr:_FUNDS} > {plr:_TOTAL_INCOME}) <!-- SANJ_d2d_surplus_atk json -->
- (engine) +[1 * (({plr:_FUNDS} - {plr:_TOTAL_INCOME}) * 10 / {plr:_TOTAL_INCOME} |_)]% unit cost (owned units) — if ({plr:_TOTAL_INCOME} > 0) * ({plr:_FUNDS} > {plr:_TOTAL_INCOME}) <!-- SANJ_d2d_surplus_cost json -->
- (engine) +[-1 * (({plr:_TOTAL_INCOME} - {plr:_FUNDS}) * 10 / {plr:_TOTAL_INCOME} |_)]% attack (owned units) — if ({plr:_TOTAL_INCOME} > 0) * ({plr:_FUNDS} < {plr:_TOTAL_INCOME}) <!-- SANJ_d2d_deficit_atk json -->
- (engine) +[-2 * (({plr:_TOTAL_INCOME} - {plr:_FUNDS}) * 10 / {plr:_TOTAL_INCOME} |_)]% unit cost (owned units) — if ({plr:_TOTAL_INCOME} > 0) * ({plr:_FUNDS} < {plr:_TOTAL_INCOME}) <!-- SANJ_d2d_deficit_cost json -->

### Classic COP — Heart of Gold [2*]

> When his units take combat damage, he recieves a portion of the value of the damage in funds. (40% damage costs refund)

- (engine) +[{def:_COST} * ({DMG} - (({DMG} - {def:_HP}) ^^ 0)) / 100 * 0.4] funds (this player) — if {def:_OWNED}; bucket "applyDamage" <!-- SANJ_cop_refund json -->

### Classic SCOP — Buying Power [6*]

> When a unit is built, units of the same type recieve a firepower and defense boost, unhindered by terrain, and production costs reduced by half. (+40/+20 0 M cost 50% costs same-type production)

- -50% unit cost (owned units) <!-- SANJ_scop_half_cost -->
- (engine) +40% attack (owned units) — if {tgt:_BUILT_TYPE} <!-- SANJ_scop_type_atk json -->
- (engine) +20% defense (owned units) — if {tgt:_BUILT_TYPE} <!-- SANJ_scop_type_def json -->
- (engine) perfect movement (owned units) — if {tgt:_BUILT_TYPE} <!-- SANJ_scop_type_terrain json -->

## SASH — Sasha — Blue Moon Army [BM]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | ATNK |

### Statistics

- Hit: Truffles
- Miss: Pork Rinds

### Day-to-Day (D2D)

> Income +10% from her properties.

- +10% income (owned properties) <!-- SASH_d2d_income -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Market Crash [2*]

> Drains the enemy's power meter by (funds / 50000G) x 100%. Enemies can't use powers while it lasts.

- (engine) add _MORALE "0 - {tgt:_MORALE} * ({plr:_FUNDS} / 50000 __ 1)" (E player) <!-- SASH_cop_drain json -->
- (engine) set _POWER_LOCK 1 (E player) <!-- SASH_cop_lock json -->

### SCOP — War Bonds [6*]

> Earns funds equal to 25% of the value of damage she deals. Enemies can't use powers while it lasts.

- +[{DMG_DEALT} * {def:d_COST} / 100 * 0.25] funds (owned players) <!-- SASH_scop_bonds -->
- (engine) set _POWER_LOCK 1 (E player) <!-- SASH_scop_lock json -->

### Elite Leader — Snapper (from ATNK)

> +5% attack per filled star of your power meter; the enemy loses as much power meter as its attacks charge yours.

- (engine) set _MORALE_DRAIN "100" (S unit) <!-- SASH_elite_morale_drain json -->
- +[5 * ({plr:_MORALE} / {plr:_STAR_SIZE} |_)]% attack (this unit) <!-- SASH_elite_atk -->

### Synergy

- COLI: Trust Fund [1*] +10
- EDGE: Confident Abilities [1*] +10
- ALEX: Perestroika [1*] +10
- SANJ: Break the Bank [1*] +10

### Quotes

- Power: Wealth is power. / I won't go easy on you. / I'll keep fighting until peace is restored. / I will not back down. / I'll show you my true strength. / You've made me very, very...upset.
- Victory: Even kittens have claws. / Money is power. / Bravo!
- Defeat: This is like some horrible dream. / This is such a nightmare.
- Swap: You won't like...what I'm about to do. / I won't back down!
- Tag COLI: SASH: Say something clever, Colin. | COLI: Um... Don't mess with the best! Oh, that was lame. / SASH: Our sibling bond can never be broken! | COLI: Yep! That's why we're the best.

## SENS — Sensei — Yellow Comet Army [YC]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | TCTR |

### Statistics

- Hit: Lazy, Rainy Days
- Miss: Busy Malls

### Day-to-Day (D2D)

> Copters +25% firepower, soldiers +20% firepower, other non-air units -10% firepower. Transports +1 movement.

- +25% attack (owned @CTR units) <!-- SENS_d2d_copter_atk -->
- +20% attack (owned @SLR units) <!-- SENS_d2d_foot_atk -->
- -10% attack (owned non-@SLR non-@SKY units) <!-- SENS_d2d_other_atk -->
- +1 movement (owned @TRN units) <!-- SENS_d2d_transport_move -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Copter Command [2*]

> Copters +25% firepower. 7 HP infantry appear on every empty city he owns; they can't act this turn.

- (engine) SPAWN (O property) — if {tgt:#CITY} * ({count:A:*:near(tgt,0)} == 0) <!-- SENS_cop_spawn_inf json -->
- +25% attack (owned @CTR units) <!-- SENS_cop_copter_atk -->

### SCOP — Airborne Assault [6*]

> Copters +25% firepower. 7 HP mechs appear on every empty city he owns; they can't act this turn.

- (engine) SPAWN (O property) — if {tgt:#CITY} * ({count:A:*:near(tgt,0)} == 0) <!-- SENS_scop_spawn_mech json -->
- +25% attack (owned @CTR units) <!-- SENS_scop_copter_atk -->

### Elite Leader — Chinook (from TCTR)

> A Transport Copter with 5 mid-air movement.

- set movement to 5 (this unit) <!-- SENS_elite_move -->
- (engine) add_tag "@ARM" (S unit) <!-- SENS_elite_mid_air json -->

### Synergy

- HACH: Grizzled Vets [1*] +10
- GRIM: Rolling Thunder [1*] +10
- PETE: Senior Strike [1*] +10
- JOEY: Deliver Squad [1*] +10

### Quotes

- Power: Nothing good ever comes from war... when this is done, let's go home. / I've still got what it takes to defeat you youngsters! / Paratroopers! Prepare to jump! / Ha ha hah!  This will be a crushing victory! / See what experience can do for you!? / Ha ha! I didn't get old for nothing!
- Victory: Hm hm hmmm... I've still got what it takes! / Ah, time for a nap. / Now we can take things nice and slow again...
- Defeat: Hah ha! We were defeated fair and square. Score one for the young 'uns. / Eh? The battle's over? When did that happen?
- Swap: The old soldier in me wants to fight! / Oh, time to switch, eh? Boy, that was quick.
- Tag HACH: SENS: Well, that settles that. | HACH: Nice win, Sensei! There was never any doubt! / SENS: The next one is yours, Hachi. | HACH: I'll make a good showing, you old coot!
- Tag GRIM: SENS: This is what happens when you show me up! | GRIM: Bad mood! Oooh, yeah! / SENS: You've gotten much better at fighting, Grimm. | GRIM: Gwar har har! I'm no greenhorn!

## SISU — Sisu — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Sisu plays in CWT until built

### Classic D2D

> Snow immunity +30% attack (owned indirect units) +20% attack (owned units on FRST tiles) -20% defense (owned direct units)

- (engine) add_tag "IMMUNE_SNOW" (O unit) <!-- SISU_d2d_snow_immune json -->
- +30% attack (owned @IND units) <!-- SISU_d2d_ind_atk -->
- +20% attack (owned units on FRST) <!-- SISU_d2d_forest_atk -->
- -20% defense (owned @DIR units) <!-- SISU_d2d_dir_def -->

### Classic COP — Take Cover [3*]

> Snow weather (1 day) +2 movement (owned indirect units) +10% defense (owned units on FRST tiles) -1 FRST movement cost (owned units) MNTN movement cost 1 (owned ground units)

- set weather to heavy Snow (all terrain) <!-- SISU_cop_weather -->
- +2 movement (owned @IND units) <!-- SISU_cop_ind_move -->
- +10% defense (owned units on FRST) <!-- SISU_cop_forest_def -->
- (engine) add _COST[FRST] -1 (O unit) <!-- SISU_cop_forest_cost json -->
- (engine) set _COST[MNTN] 1 (O unit) — if {tgt:#@GRD} <!-- SISU_cop_mntn_cost json -->

### Classic SCOP — White Death [6*]

> Snow weather (1 day) +40% attack (owned units on FRST tiles) +1 outer range (owned MECH and indirect units)

- set weather to heavy Snow (all terrain) <!-- SISU_scop_weather -->
- +40% attack (owned units on FRST) <!-- SISU_scop_forest_atk -->
- +1 range (owned MECH or @IND units) <!-- SISU_scop_range -->

## SKYE — Skye — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Skye plays in CWT until built

### Classic D2D

> Rain immunity (owned units) +20% attack (owned units in rainy weather)

- (engine) add_tag "IMMUNE_RAIN" (O unit) <!-- SKYE_d2d_rain_immune json -->
- +20% attack (owned units in Rain weather) <!-- SKYE_d2d_rain_atk -->

### Classic COP — Monsoon [2*]

> Rain weather 1 day

- set weather to heavy Rain (all terrain) <!-- SKYE_cop_weather -->

### Classic SCOP — Supercell [5*]

> Rain weather 1 day +2 movement (owned units)

- set weather to heavy Rain (all terrain) <!-- SKYE_scop_weather -->
- +2 movement (owned units) <!-- SKYE_scop_move -->

## SMIT — Smitan — Green Earth Army [GE]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Yelling
- Miss: Libraries

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- EAGL: Overkill [0*] +10
- GRIM: +5
- FLAK: +5
- PETE: -10

### Classic block (CW): what Smitan plays in CWT until built

### Classic D2D

> Smitan's directs gain firepower boosts for every allied indirect unit that has the target in range. (+10 direct atk per in-range indirect)

- +[10 * ({count:O:#@IND:in_range(def)} + {count:F:#@IND:in_range(def)})]% attack (owned @DIR units) <!-- SMIT_d2d_support_fire -->

### Classic COP — Scramble Tactics [3*]

> Increases the range of indirect units by one space, and allows movement after firing. (+1R indirects, move after fire)

- +1 range (owned @IND units) <!-- SMIT_cop_ind_range -->
- can move again (owned @IND units after attacking) <!-- SMIT_cop_move_after_fire -->

### Classic SCOP — Flare Drive [8*]

> Increases the range of indirect units by two spaces, and allows movement after firing. Additionally, they may fire twice. (+2R indirects, move after fire, fire x2)

- +2 range (owned @IND units) <!-- SMIT_scop_ind_range -->
- can move again (owned @IND units after attacking) <!-- SMIT_scop_move_after_fire -->
- (engine) can act again (owned units) — if {tgt:#@IND} * ({tgt:_ATTACKS_MADE} < 2); target {"center":"att","expansion":"circle","radius":0,"level":"perfect"}; bucket "postCombat" <!-- SMIT_scop_fire_twice json -->

## SONJ — Sonja — Yellow Comet Army [YC]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | BMBR |

### Statistics

- Hit: Computers
- Miss: Bugs

### Day-to-Day (D2D)

> Units +1 vision, and enemies can't see her units' HP. Luck can go 5% below zero.

- +1 vision (owned units) <!-- SONJ_d2d_vision -->
- (engine) set _SHOW_HP[S] "0" (E player) <!-- SONJ_d2d_hidden_hp json -->
- (engine) add -POS_LUCK -5 (O unit) <!-- SONJ_d2d_min_luck json -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Enhanced Vision [2*]

> Units +1 vision and can see into hiding places. Enemy units lose 1 terrain star.

- +1 vision (owned units) <!-- SONJ_cop_vision -->
- (engine) add_tag "PIERCE_VISION" (O unit) <!-- SONJ_cop_piercing_vision json -->
- (engine) add _DEF -1 (A terrain) — if {count:E:*:near(tgt,0)} > 0 <!-- SONJ_cop_terrain_stars json -->

### SCOP — Counter Break [5*]

> Units +2 vision and can see into hiding places. Enemy units lose 2 terrain stars. Her units strike first when attacked.

- +2 vision (owned units) <!-- SONJ_scop_vision -->
- (engine) add_tag "PIERCE_VISION" (O unit) <!-- SONJ_scop_piercing_vision json -->
- (engine) add _DEF -2 (A terrain) — if {count:E:*:near(tgt,0)} > 0 <!-- SONJ_scop_terrain_stars json -->
- counterattacks first (owned units) <!-- SONJ_scop_first_strike -->

### Elite Leader — Spyplane (from BMBR)

> No weapons; 5 vision that sees dived and hidden units.

- set vision to 5 (this unit) <!-- SONJ_elite_vision -->
- (engine) set _VISION_TYPE 2 (S unit) <!-- SONJ_elite_sight json -->

### Synergy

- SAMI: Girl Power [1*] +10
- KANB: Battle Standard [1*] +10
- LASH: Brainstorm [1*] +10
- CONR: Master Plan [1*] +10
- SABA: Perception Patch [1*] +10

### Quotes

- Power: I see right through your plans! / I'll show you there's more to combat than power alone! / Number of enemy troops...location... Got it! This is so easy! / Get me some fresh intel, stat! / You can't hide from me! / Just like I planned...
- Victory: My strategy was merely better... That is all. / I must review my strategy. / Perfect planning wins the day!
- Defeat: ... I'm sorry, Father... I've broken my promise... / I have learned much from this...
- Swap: I'll show you how this is done. / Cover me!
- Tag SAMI: SONJ: Our chemistry is fantastic. | SAMI: Well, we go back a long way, I'm sure that helps. / SONJ: War isn't enough. You need to do well in school, too. | SAMI: What? Boooring!
- Tag KANB: SONJ: I knew we would win. Didn't you, Father? | KANB: Indeed! Victory was a certainty. / SONJ: I can't keep relying on you. I must pull my weight. | KANB: My little girl... All grown up... Sniff...
- Tag LASH: SONJ: We did it, Lash! | LASH: I didn't do squat! Boo! / SONJ: Plan ahead, Lash. Slow and steady... | LASH: Stow it, professor!

## SOPH — Sophie — Orange Star Army [OS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Mail Call
- Miss: Mess Hall

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- MAXX: Show of Strength [0*] +10
- KANB: Call of Duty [0*] +10
- SAMI: +5
- ARTE: +5
- COLI: -10
- ADDE: -20

### Classic block (CW): what Sophie plays in CWT until built

### Classic D2D

> Enemy counterattacks deal less damage to Sophie’s units.

- (engine) +20% defense (owned units) — if {IS_COUNTER} <!-- SOPH_d2d_def json -->

### Classic COP — Sudden Strike [3*]

> Enemy counterattacks deal no damage to Sophie’s units.

- (engine) set _DMG 0 (O unit) — if {IS_COUNTER}; target {"center":"def","expansion":"circle","radius":0} <!-- SOPH_cop_invincible json -->

### Classic SCOP — Total War [6*]

> Sophie's units strike twice when ordered to attack. However, firepower is reduced.

- (engine) set _STRIKES 2 (O unit) <!-- SOPH_scop_strikes json -->
- -15% attack (owned @DIR units) <!-- SOPH_scop_direct -->
- -25% attack (owned @IND units) <!-- SOPH_scop_indirect -->

## SPEC — Spec — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Spec plays in CWT until built

### Classic D2D

> -30% attack (owned units) First-strike counterattacks (owned units) -50% counterattacks (owned units)

- -30% attack (owned units) <!-- SPEC_d2d_atk -->
- counterattacks first (owned units) <!-- SPEC_d2d_first_strike -->
- -50% counterattack damage (owned units) <!-- SPEC_d2d_counter -->

### Classic COP — Team Assualt [3*]

> +50% attack (owned units with less than 10 HP)

- (engine) +50% attack (owned units) — if {_HP} <= 90 <!-- SPEC_cop_damaged json -->

### Classic SCOP — Night Operation [9*]

> Hidden (owned units)

- (engine) add_tag "HIDDEN" (O unit) <!-- SPEC_scop_hidden json -->

## STUR — Sturm — Black Hole [BH]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | APCR |

### Statistics

- Hit: Invasions
- Miss: Peace

### Day-to-Day (D2D)

> { +20 / -20 }% (owned units). Perfect movement outside snow, and immune to snow movement penalties (owned units).

- +20% attack (owned units) <!-- STUR_d2d_all_atk -->
- -20% defense (owned units) <!-- STUR_d2d_all_def -->
- (engine) perfect movement (owned units) — if 1 - {WEATHER:#SNOW} <!-- STUR_d2d_movecost json -->
- (engine) add_tag "IMMUNE_SNOW" (O unit) <!-- STUR_d2d_snow_immune json -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### SCOP — Meteor Strike [10*]

> A [0~3] range meteor deals 8 HP damage to enemy units, aimed at the highest combined HP, unit value, or double indirect value. { +20 / +0 }% (owned units).

- 1 [0~3] range 8 HP damage missile (highest funds targeted enemy units with 2x multiplier @IND) <!-- STUR_scop_meteor -->
- +20% attack (owned units) <!-- STUR_scop_all_atk -->

### Elite Leader — Nuclea-Rig (from APCR)

> Explodes when destroyed: 3 HP in range 0-2 (4 HP carrying Infantry, 5 HP carrying a Mech).

### Quotes

- Power: Prepare to embrace darkness! / You will tremble before my power! / Fear is all you have left... / You shall not survive! / Burning earth!!! / Such power... I regret crushing it.
- Victory: Who would have thought you could oppose me? / My name is Sturm. Hear it and tremble. / This is but a taste of my power!
- Defeat: Gwaaaaaaaaaahhhh! I underestimated the strength of these worms! / NOOOOOOOOOOOOOOOOOOO!!!
- Swap: You will learn to fear my power! / ....

## TABB — Tabby — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Tabby plays in CWT until built

### Classic D2D

> -> Lone units: Units with no unit next to them in any direction --> Square map: N,S,E,W --> Hex map: NE,NW,SE,SW,E,W +25% attack vs. lone enemy units (owned units) -20% attack (owned units on non-urban water and beach tiles)

- (engine) +25% attack (owned units) — if {count:A:*:near(def,1)} <= 1 <!-- TABB_d2d_lone json -->
- -20% attack (owned units on SEAS or RSEA or REEF or SHOA or RIVR or MIST) <!-- TABB_d2d_water -->

### Classic COP — Prowl [2*]

> +1 movement (owned units) +1 vision (owned units)

- +1 movement (owned units) <!-- TABB_cop_move -->
- +1 vision (owned units) <!-- TABB_cop_vision -->

### Classic SCOP — Fancy Feast [8*]

> Reanimate (owned ground units) +3 HP (owned units which waited this turn) Full Resupply (owned units)

- reanimate (owned @GRD units) <!-- TABB_scop_reanimate_acted+TABB_scop_reanimate_moved -->
- (engine) heal 3 HP (owned units) — if {_WAITED_NOW} <!-- TABB_scop_waited_heal json -->
- refill fuel (owned units) <!-- TABB_scop_fuel -->
- refill ammo (owned units) <!-- TABB_scop_ammo -->

## TABI — Tabitha — Intelligent Defense Systems [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | DSYR |

### Statistics

- Hit: Breakfast in Bed
- Miss: Weak People

### Day-to-Day (D2D)

> No daily abilities.

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Firestorm [5*]

> A [0~2] range bomb deals 2 HP damage to enemy units, aimed at the highest combined HP, unit value, or double indirect value.

- 1 [0~2] range 2 HP damage missile (highest funds targeted enemy units with 2x multiplier @IND) <!-- TABI_cop_bomb -->

### SCOP — Apocalypse [9*]

> A [0~3] range bomb deals 4 HP damage to enemy units, aimed at the highest combined HP, unit value, or double indirect value.

- 1 [0~3] range 4 HP damage missile (highest funds targeted enemy units with 2x multiplier @IND) <!-- TABI_scop_bomb -->

### Elite Leader — Pulsatrix Ship (from DSYR)

> Battleship primary weapon (6 ammo, sea and ground).

### Quotes

- Power: Isn't this fun? / This will make Father happy! / Enemy coordinates entered... Now let's enjoy the show! / Don't die too quickly. I'm having so much fun! / Come on, at least fight back! Don't you want to play? / You're so weak this isn't fair. But who cares?!
- Victory: The weak disgust me. / It's over already? / That wasn't even worth the trouble.
- Defeat: Father will be furious... This isn't fair! / You broke my game! I hate you!
- Swap: My turn to play! / Let's see how long they last!

## TAKA — Taka — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Taka plays in CWT until built

### Classic D2D

> -30% attack (owned non-moved offensive attacking direct units) +40% attack (owned moved offensive attacking direct units) -10% attack per movement (owned offensive attacking direct units)

- (engine) -30% attack (owned units) — if {tgt:#@DIR} * (1 - {IS_COUNTER}) * (1 - {_MOVED}) <!-- TAKA_d2d_still json -->
- (engine) +40% attack (owned units) — if {tgt:#@DIR} * (1 - {IS_COUNTER}) * {_MOVED} <!-- TAKA_d2d_moved json -->
- (engine) +[{_TILES_MOVED} * -10]% attack (owned units) — if {tgt:#@DIR} * (1 - {IS_COUNTER}) <!-- TAKA_d2d_per_tile json -->

### Classic COP — Swift Strikes [2*]

> Units are set to 100 atk/100 def (owned units) +5% attack per owned unit attack this turn (owned units)

- (engine) action (O unit) <!-- TAKA_cop_reset_d2d json -->
- force attack to [100 + {plr:_ATTACKS_MADE} * 5]% (owned units), 90 priority <!-- TAKA_cop_atk -->
- force defense to 100% (owned units), 90 priority <!-- TAKA_cop_def -->

### Classic SCOP — Killing Blow [7*]

> +50% attack (owned units) +15% attack (owned non-moved offensive attacking direct units) +5% attack per movement (owned offensive attacking direct units)

- +50% attack (owned units) <!-- TAKA_scop_atk -->
- (engine) +15% attack (owned units) — if {tgt:#@DIR} * (1 - {IS_COUNTER}) * (1 - {_MOVED}) <!-- TAKA_scop_still json -->
- (engine) +[{_TILES_MOVED} * 5]% attack (owned units) — if {tgt:#@DIR} * (1 - {IS_COUNTER}) <!-- TAKA_scop_per_tile json -->

## TALY — Talyx — Beige Quantum Commander [BQ]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Geology
- Miss: The Sky

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- ALXS: Earthen Fusion [2*] +20
- JULI: Dystopia [1*] +10
- THAN: Mindquake [1*] +10
- EAGL: -10

### Classic block (CW): what Talyx plays in CWT until built

### Classic D2D

> Units with anti-aerial capabilities have superior firepower and defense. (120/120 AA units)

- +20% attack (owned AAIR or MISS or FGTR or CRUS units) <!-- TALY_d2d_aa_atk -->
- +20% defense (owned AAIR or MISS or FGTR or CRUS units) <!-- TALY_d2d_aa_def -->

### Classic COP — Terraform [3*]

> Spaces nearby any property have their movement costs increased to 3 for enemies. (3 M cost 2 space radius from props)

- (engine) set movement cost to 3 (enemy units) — if {dist(step):A:#@PROP} <= 2 <!-- TALY_cop_movecost json -->

### Classic SCOP — Magnitude Nine [7*]

> Enemies nearby allied units suffer damage. The closer to the source, the more damage they take. (3dmg 3 space near allied units, -1dmg per distance)

- (engine) add _HP "-10 * ((({count:O:*:near(tgt,3)} + {count:F:*:near(tgt,3)}) > 0) + (({count:O:*:near(tgt,2)} + {count:F:*:near(tgt,2)}) > 0) + (({count:O:*:near(tgt,1)} + {count:F:*:near(tgt,1)}) > 0))" (E unit) — if (({count:O:*:near(tgt,3)} + {count:F:*:near(tgt,3)}) > 0) <!-- TALY_scop_mapdmg json -->

## TASH — Tasha — Lazurian Army [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | BMBR |

### Statistics

- Hit: Revenge
- Miss: Sympathy

### Day-to-Day (D2D)

> { +25 / +15 }% (owned air units). { +10 / +0 }% (owned units vs. enemy units that can't counterattack).

- +25% attack (owned @SKY units) <!-- TASH_d2d_air_atk -->
- +15% defense (owned @SKY units) <!-- TASH_d2d_air_def -->
- (engine) +10% attack (owned units) — if {att:owner} * (({def:#@IND} + ({def:=CAN_COUNTER} <= 0)) > 0) <!-- TASH_d2d_nonret_atk json -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Sonic Boom [3*]

> -50% counterattacks (enemy units). { +20 / +0 }% (owned units vs. non-retaliating enemy units). +1 movement (owned air units).

- -50% counterattack damage (enemy units) <!-- TASH_cop_enemy_counter -->
- (engine) +20% attack (owned units) — if {att:owner} * (({def:#@IND} + ({def:=CAN_COUNTER} <= 0)) > 0) <!-- TASH_cop_nonret_atk json -->
- +1 movement (owned @SKY units) <!-- TASH_cop_move_air -->

### SCOP — Hypersonic [6*]

> First-strike counterattacks (owned air units). -50% counterattacks (enemy units). { +20 / +0 }% (owned units vs. non-retaliating enemy units). +2 movement (owned air units).

- counterattacks first (owned @SKY units) <!-- TASH_scop_first_strike -->
- -50% counterattack damage (enemy units) <!-- TASH_scop_enemy_counter -->
- (engine) +20% attack (owned units) — if {att:owner} * (({def:#@IND} + ({def:=CAN_COUNTER} <= 0)) > 0) <!-- TASH_scop_nonret_atk json -->
- +2 movement (owned @SKY units) <!-- TASH_scop_move_air -->

### Elite Leader — Albatross (from BMBR)

> Shadow: passes through enemy air units.

### Quotes

- Power: Hold on to your pain. Never forget where it came from. / I will fight on, even if it costs me my life! / All units, follow me! / I can almost taste revenge! / Retreat is not an option! / Sonic Boom!!!
- Victory: Stop thinking and start fighting! / REVENGE! / Of course we won!
- Defeat: This isn't over! I'll have my revenge! / Not yet... I can't fall yet...
- Swap: Get out of my way. This is my fight! / I'll take it from here. Don't hold me back!

## TEMP — Tempest — Blue Moon Army [BM]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Clouds
- Miss: Sunshine

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- OLAF: Snowball Effect [1*] +10
- DRAK: Hailstorm [1*] +10
- LASH: -20

### Classic block (CW): what Tempest plays in CWT until built

### Classic D2D

> Trained to fight in extreme weather, Tempest's troops are immune to weather effects.

- (engine) add_tag "IMMUNE_WEATHER" (O unit) <!-- TEMP_d2d_weather_immune json -->

### Classic COP — Harmattan [3*]

> Causes a sandstorm for two days. Indirect range is increased by one.

- Heavy Sandstorm weather (2 days) <!-- TEMP_cop_weather+TEMP_cop_weather_days -->
- +1 range (owned @IND units) <!-- TEMP_cop_range -->

### Classic SCOP — Katabatic Storm [7*]

> Causes a blizzard to fall for two days, causing enemy movement on rough terrain to be reduced. All units replenish their fuel. Unit firepower rises and defense boosts apply.

- Heavy Snow weather (2 days) <!-- TEMP_scop_weather+TEMP_scop_weather_days -->
- +10% attack (owned units) <!-- TEMP_scop_atk -->
- +30% defense (owned units) <!-- TEMP_scop_def -->
- (engine) +[0 - {tile:_DEF}] movement (enemy units) — if {tile:_DEF} > 0 <!-- TEMP_scop_rough json -->
- set fuel to [{tgt:+FUEL}] (owned units) <!-- TEMP_scop_refuel -->

## THAN — Thanatos — Beige Quantum Army [BQ]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Obedience
- Miss: Incompetence

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- GRAV: Memento Mori [1*] +10
- TALY: Mindquake [1*] +10
- JULI: Thought Police [1*] +10
- CASS: Decisive Ambush [1*] +10
- SONJ: -10
- AINN: check Ain's bio [0*] -10

### Classic block (CW): what Thanatos plays in CWT until built

### Classic D2D

> The larger the vision a unit has, the more defense it receives. However, terrain effects are halved. (3-4V = 100/110, 5+V = 100/120)

- (engine) +10% defense (owned units) — if ({=VISION_OUT} >= 3) * ({=VISION_OUT} <= 4) <!-- THAN_d2d_def_v34 json -->
- (engine) +20% defense (owned units) — if {=VISION_OUT} >= 5 <!-- THAN_d2d_def_v5 json -->
- +[0 - {tile:=DEF} * {_HP} / 20]% defense (owned units) <!-- THAN_d2d_half_terrain -->

### Classic COP — Lightning Scythe [4*]

> Receives attack boosts from vision. Enemies cannot attack unless the unit is within vision range. (1-2=110/100, 3-4=120/110, 5+=130/120)

- (engine) +10% attack (owned units) — if {=VISION_OUT} <= 2 <!-- THAN_cop_atk_v12 json -->
- (engine) +20% attack (owned units) — if ({=VISION_OUT} >= 3) * ({=VISION_OUT} <= 4) <!-- THAN_cop_atk_v34 json -->
- (engine) +30% attack (owned units) — if {=VISION_OUT} >= 5 <!-- THAN_cop_atk_v5 json -->
- (engine) add_tag "VISION_GUARD" (O unit) <!-- THAN_cop_vision_guard json -->

### Classic SCOP — Counterintelligence [8*]

> All enemy units suffer two to three HP of damage. (3-4V = 3MD, all others 2MD)

- (engine) -3 HP damage (enemy units) — if ({=VISION_OUT} >= 3) * ({=VISION_OUT} <= 4) <!-- THAN_scop_mapdmg_v34 json -->
- (engine) -2 HP damage (enemy units) — if 1 - (({=VISION_OUT} >= 3) * ({=VISION_OUT} <= 4)) <!-- THAN_scop_mapdmg_other json -->

## TOND — Tondra — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Tondra plays in CWT until built

### Classic D2D

> Plane Units (FGTR, STLH, BMBR, SEAP, DUST) +30 defense (owned plane units) Fighters (FGTR) can attack enemy non-foot soldiers Fighters can counter Anti-airs (enemy fighter units)

- +30% defense (owned FGTR or STLH or BMBR or SEAP or DUST units) <!-- TOND_d2d_plane_def -->
- (engine) add_tag "HITS_GROUND_NONSLR" (O unit) — if {tgt:#FGTR} <!-- TOND_d2d_fgtr_ground json -->
- (engine) add_tag "COUNTERS_AAIR" (O unit) — if {tgt:#FGTR} <!-- TOND_d2d_fgtr_counter_aa json -->

### Classic COP — Countermeasures [4*]

> Hidden (owned plane units)

- (engine) add_tag "HIDDEN" (O unit) — if ({tgt:#FGTR} + {tgt:#STLH} + {tgt:#BMBR} + {tgt:#SEAP} + {tgt:#DUST} > 0) <!-- TOND_cop_hidden json -->

### Classic SCOP — Rolling Thunder [7*]

> Hidden (owned plane units) +40% attack (owned plane units) +20% attack (owned copter units)

- (engine) add_tag "HIDDEN" (O unit) — if ({tgt:#FGTR} + {tgt:#STLH} + {tgt:#BMBR} + {tgt:#SEAP} + {tgt:#DUST} > 0) <!-- TOND_scop_hidden json -->
- +40% attack (owned FGTR or STLH or BMBR or SEAP or DUST units) <!-- TOND_scop_plane_atk -->
- +20% attack (owned @CTR units) <!-- TOND_scop_copter_atk -->

## VARL — Varlot — Noir Enigma [NE]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Caviar
- Miss: Ethics

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- LEVE: Budget Concerns [1*] +10

### Classic block (CW): what Varlot plays in CWT until built

### Classic D2D

> Varlot's influence allows his units to lower enemy's income by while capturing a property. His units can also be resupplied on properties he does not own. (Reduces income from prop=CP, global resupply)

- (engine) +[0 - ({+CAPTURE} - {_CAPTURE}) * 100 / {+CAPTURE}]% income (enemy properties) — if {_CAPTURE} < {+CAPTURE} <!-- VARL_d2d_income_cut json -->
- (engine) set _INCOME_TAKEN "{d=INCOME} * ({+CAPTURE} - {_CAPTURE}) / {+CAPTURE}" (E property) <!-- VARL_d2d_income_taken json -->
- refill ammo (owned units on @PROP at start of turn) <!-- VARL_d2d_resupply_ammo -->
- refill fuel (owned units on @PROP at start of turn) <!-- VARL_d2d_resupply_fuel -->

### Classic COP — Acquisition [3*]

> All enemy properties lose five capture points. Receives funds from lost income of enemies. (-5CP enemy props, steals lost income)

- (engine) add _CAPTURE "-5" (E property) <!-- VARL_cop_cp_loss json -->
- +[{sum:E:=INCOME_TAKEN}] funds (owned players) <!-- VARL_cop_steal_income -->

### Classic SCOP — Hostile Takeover [7*]

> Steals enemy funds to restore four HP and replenish thier supplies. For each HP in excess of ten are healed, firepower rises. Enemies cannot repair. (+4HP, +10 atk per excess heal, steals 50% cost of heal, no resupplies)

- (engine) set _OVERHEAL "({_HP} + 40 - {+HP}) ^^ 0" (O unit) <!-- VARL_scop_overheal json -->
- heal 4 HP (owned units) <!-- VARL_scop_heal -->
- +[{_OVERHEAL}]% attack (owned units) <!-- VARL_scop_overheal_atk -->
- (engine) refill ammo (owned units) — if {_AMMO} >= 0 <!-- VARL_scop_resupply_ammo json -->
- refill fuel (owned units) <!-- VARL_scop_resupply_fuel -->
- (engine) set _HEAL_COST "0" (O unit) <!-- VARL_scop_heal_cost_reset json -->
- +[0 - {sum:O:_HEAL_COST} / 2] funds (owned players), 60 priority <!-- VARL_scop_pay_half -->
- +[0 - {sum:O:_HEAL_COST} / 2 / {ENEMIES}] funds (enemy players), 60 priority <!-- VARL_scop_enemies_pay_half -->
- set HP repair heal to 0 (enemy properties) <!-- VARL_scop_enemy_no_repair -->
- (engine) add %RESUPPLY "-100" (E unit) <!-- VARL_scop_enemy_no_resupply json -->

## VELI — Velia — Green Earth [GE]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Chameleons
- Miss: Snakes

### Day-to-Day (D2D)

> { +20 / +0 }% (owned units while hidden). -2 daily fuel for hidden units. Stealths and Subs deploy hidden. -1 vision (owned units).

- +20% attack (owned units on hidden tiles) <!-- VELI_d2d_hidden_atk -->
- (engine) add _FUEL_DAILY -2 (O unit) — if {tgt:_HIDDEN} <!-- VELI_d2d_hidden_fuel json -->
- (engine) set _HIDDEN 1 (O unit) — if ({tgt:#STLH} + {tgt:#SUBM} > 0) <!-- VELI_d2d_deploy_hidden json -->
- -1 vision (owned units) <!-- VELI_d2d_vision -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Night Sky [4*]

> Owned units outside enemy vision are hidden. First-strike counterattacks (owned direct units vs. trapped enemy units).

- (engine) counterattacks first (owned units) — if {tgt:#@DIR} * ({att:_TRAPPED} * (1 - {att:owner}) + {def:_TRAPPED} * (1 - {def:owner})) <!-- VELI_cop_first_strike json -->

### SCOP — Midnight Hour [8*]

> Owned units are hidden. First-strike counterattacks (owned direct units vs. trapped enemy units).

- (engine) counterattacks first (owned units) — if {tgt:#@DIR} * ({att:_TRAPPED} * (1 - {att:owner}) + {def:_TRAPPED} * (1 - {def:owner})) <!-- VELI_scop_first_strike json -->

### Synergy

- EAGL: Hidden Sky [1*] +10
- JAVI: Flying Fortress [2*] +20
- LASH: -10

### Quotes

- Power: It's time to disappear. / The sun is setting. / Father, give my units strength. / You can't hit what you can't see. / My research will not go in vain. / Units, move to the shadows.
- Victory: Whew, I pulled through. / Victory is only for those who believe. / The fate of those who attack blindly is defeat.
- Defeat: How... could they have seen my flaws? / Why didn't I have the tactical strength?
- Swap: Ok, I've got a plan. / Let's see what I can do.
- Tag EAGL: EAGL: That was too easy... | VELI: Whew, we survived the struggle... / EAGL: They were no match for my speed... | VELI: You must be more careful, Eagle... / VELI: Thanks, without your help, I don't think... | EAGL: Ha... It was nothing... / VELI: Speed and hidden troops cause less casualties... | EAGL: Do you have to analyze every battle?
- Tag JAVI: JAVI: No enemy force can withstand my mighty blade. | VELI: You are really a true knight... / JAVI: My fortress subdues the mightiest of beasts. | VELI: Supplying strong tactics to a strong foundation ensures victory. / VELI: Do you mind showing me your castle... | JAVI: Be focused, madam, on the movements of thine enemies... / VELI: Your support gives me confidence... | JAVI: Fear not, a virtuous knight always protects his people...

## VONB — Von Bolt — Bolt Guard [AV]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | MDTK |

### Statistics

- Hit: Long Life
- Miss: Young 'Uns

### Day-to-Day (D2D)

> { +10 / +10 }% (owned units).

- +10% attack (owned units) <!-- VONB_d2d_all_atk -->
- +10% defense (owned units) <!-- VONB_d2d_all_def -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### SCOP — Ex Machina [10*]

> A [0~3] range bolt deals 3 HP damage and stuns enemy units, aimed at the highest combined HP or funds value.

- 1 [0~3] range 3 HP damage missile (highest funds targeted enemy units) <!-- VONB_scop_bolt -->
- 1 [0~3] range stun bolt (highest funds targeted enemy units), 60 priority <!-- VONB_scop_stun -->

### Elite Leader — Prism Tank (from MDTK)

> No machine gun; heals the exact HP damage it deals.

- (engine) add _HP "{att:_DMG_DEALT}" (S unit) — if {count:S:*:near(att,0)} > 0 <!-- VONB_elite_absorb json -->

### Synergy

- KIND: Eternal Flame [1*] +10

### Quotes

- Power: No matter how powerful...hhh...you are, you're...hhh...still a worm on a hook... / Well...hhh...let me have a taste...hhh...of your soul. / Hheh heh heh... Stop panicking... it's...hhh...almost over... / Hheh heh heh. The darkness rises... / The sweet scent of destruction...hhh...it makes me...hhh...feel young! / Hold still...hhh...I'm going to...hhhhh...suck the marrow from your bones.
- Victory: Predator...prey...hhh... I hunt them all... / Hehh hhh hhh... Pathetic. / Even death...hhh...fears me...
- Defeat: Bah! Enough...hhh... Leave me...hhh... I grow...hhh...tired. I must...hhh...rest. / No...hhhh... No...! Hhhhhh... Must...hhhh...live...hhhh...
- Swap: You're useless... / Heh heh hehh... I'll chew 'em up...hhh...and spit 'em out!

## WALT — Walter — Jade Sun [JS]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Tongue Twisters
- Miss: Colloquialisms

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- OLAF: Hoarfrost [1*] +10
- AMYY: Lord and Lady [1*] +10

### Classic block (CW): what Walter plays in CWT until built

### Classic D2D

> Utilizing Jade Sun' intelligence division, Walter can view units' HP more accurately than other COs. (Can see HP/100)

- (engine) set _SHOW_HP[*] 2 (S player) <!-- WALT_d2d_show_hp json -->

### Classic COP — Memento [3*]

> Strength of counterattacks are increased. (20% of damage recieved is dealt back)

- (engine) add _HP "0 - {DMG_DEALT} * 0.2" (E unit) — target {"center":"att","expansion":"circle","radius":0} <!-- WALT_cop_reflect json -->

### Classic SCOP — Magnum Opus [6*]

> Instantly depletes all enemy ammunition. Enemies cannot view any unit's HP and suffers minor damage. (Deplete ammo, HP rounded down, 2 day enemy cannot see HP)

- set ammo to 0 (enemy units) <!-- WALT_scop_ammo -->
- (engine) set _HP "(({_HP} / 10 |_) * 10) ^^ 1" (E unit) <!-- WALT_scop_hp_round json -->
- (engine) set _SHOW_HP[S] 0 (E player) <!-- WALT_scop_hide_hp json -->

## WLTH — Walther — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Walther plays in CWT until built

### Classic D2D

> Owned foot-soldier units movement cost 1 on all water tiles All Owned naval units movement cost 1 on SHOA tiles +30% attack (owned units on beach tiles) -30% attack (owned units on MNTN tiles)

- (engine) set _COST[SEAS] 1 (O unit) — if {tgt:#@FOT} <!-- WLTH_d2d_slr_seas json -->
- (engine) set _COST[RSEA] 1 (O unit) — if {tgt:#@FOT} <!-- WLTH_d2d_slr_rsea json -->
- (engine) set _COST[REEF] 1 (O unit) — if {tgt:#@FOT} <!-- WLTH_d2d_slr_reef json -->
- (engine) set _COST[SHOA] 1 (O unit) — if {tgt:#@FOT} <!-- WLTH_d2d_slr_shoa json -->
- (engine) set _COST[RIVR] 1 (O unit) — if {tgt:#@FOT} <!-- WLTH_d2d_slr_rivr json -->
- (engine) set _COST[MIST] 1 (O unit) — if {tgt:#@FOT} <!-- WLTH_d2d_slr_mist json -->
- (engine) set _COST[SHOA] 1 (O unit) — if {tgt:#@WTR} <!-- WLTH_d2d_naval_shoa json -->
- +30% attack (owned units on SHOA) <!-- WLTH_d2d_beach -->
- -30% attack (owned units on MNTN) <!-- WLTH_d2d_mountain -->

### Classic COP — Covering Mist [3*]

> -1 outer range (enemy indirect units) -10% attack (enemy units) +1 movement (owned soldier and SUBM units) +20% attack (owned soldier and SUBM units)

- -1 range (enemy @IND units) <!-- WLTH_cop_enemy_range -->
- -10% attack (enemy units) <!-- WLTH_cop_enemy_atk -->
- +1 movement (owned @SLR or SUBM units) <!-- WLTH_cop_move -->
- +20% attack (owned @SLR or SUBM units) <!-- WLTH_cop_atk -->

### Classic SCOP — Great Flood [6*]

> -2 outer range (enemy indirect units) -20% attack (enemy units) +2 movement (owned soldier and SUBM units) +40% attack (owned soldier and SUBM units)

- -2 range (enemy @IND units) <!-- WLTH_scop_enemy_range -->
- -20% attack (enemy units) <!-- WLTH_scop_enemy_atk -->
- +2 movement (owned @SLR or SUBM units) <!-- WLTH_scop_move -->
- +40% attack (owned @SLR or SUBM units) <!-- WLTH_scop_atk -->

## WAYL — Waylon — New Rubinelle Army [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | STLH |

### Statistics

- Hit: Living it up
- Miss: Responsibility

### Day-to-Day (D2D)

> { +15 / +20 }% (owned air units). +1 movement (owned transport units).

- +15% attack (owned @SKY units) <!-- WAYL_d2d_air_atk -->
- +20% defense (owned @SKY units) <!-- WAYL_d2d_air_def -->
- +1 movement (owned @TRN units) <!-- WAYL_d2d_move_transport -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Tactical Retreat [3*]

> { +10 / +30 }% (owned air units). Owned units can move again.

- +10% attack (owned @SKY units) <!-- WAYL_cop_air_atk -->
- +30% defense (owned @SKY units) <!-- WAYL_cop_air_def -->
- can move again (owned units) <!-- WAYL_cop_move_again -->
- (engine) add_tag "MOVE_ONLY" (O unit) <!-- WAYL_cop_move_only json -->

### SCOP — Bad Company [8*]

> { +20 / +60 }% (owned air units). +2 movement (owned units). Owned units can move again.

- +20% attack (owned @SKY units) <!-- WAYL_scop_air_atk -->
- +60% defense (owned @SKY units) <!-- WAYL_scop_air_def -->
- +2 movement (owned units) <!-- WAYL_scop_move -->
- can move again (owned units) <!-- WAYL_scop_move_again -->
- (engine) add_tag "MOVE_ONLY" (O unit) <!-- WAYL_scop_move_only json -->

### Elite Leader — Gremlin (from STLH)

> First-strike counterattacks against ground units.

### Quotes

- Power: It's time for Waylon to start WHALIN'! That one never gets old. / I'm over here! C'mon, give me your best shot! / Did you think you were a match for me? Now THAT'S funny! / The skies belong to me, brother man! / Oh, yeah! Hit me!! / You ain't got a chance! Pack it in while you still can!
- Victory: The end of the world ain't so bad! / Woooooooo yeah! / I'm gonna whup up on you, brother!
- Defeat: Aw, man! What a drag! / Whatever, brother. I'm gonna go party.
- Swap: Waylon's in the house! / Step aside, brother. Let me show you how it's done!

## WILL — Will — 12th Battalion [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Elite Leader base | BIKE |

### Statistics

- Hit: Hope
- Miss: Giving Up

### Day-to-Day (D2D)

> { +15 / +5 }% (owned direct ground units).

- +15% attack (owned @DIR @GRD units) <!-- WILL_d2d_dirgrd_atk -->
- +5% defense (owned @DIR @GRD units) <!-- WILL_d2d_dirgrd_def -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Rally Cry [3*]

> -25% firepower (enemy ranked or elite leader units). { +10 / +5 }% and +1 movement (owned direct ground units).

- (engine) -25% attack (enemy units) — if {tgt:_RANK} + {tgt:#ELITE} > 0 <!-- WILL_cop_ranked_atk json -->
- +10% attack (owned @DIR @GRD units) <!-- WILL_cop_dirgrd_atk -->
- +5% defense (owned @DIR @GRD units) <!-- WILL_cop_dirgrd_def -->
- +1 movement (owned @DIR @GRD units) <!-- WILL_cop_move -->

### SCOP — Last Stand [7*]

> -50% firepower (enemy ranked or elite leader units). { +20 / +10 }% and +2 movement (owned direct ground units).

- (engine) -50% attack (enemy units) — if {tgt:_RANK} + {tgt:#ELITE} > 0 <!-- WILL_scop_ranked_atk json -->
- +20% attack (owned @DIR @GRD units) <!-- WILL_scop_dirgrd_atk -->
- +10% defense (owned @DIR @GRD units) <!-- WILL_scop_dirgrd_def -->
- +2 movement (owned @DIR @GRD units) <!-- WILL_scop_move -->

### Elite Leader — Scavenger (from BIKE)

> Duster anti-air attack; resupplied and +100% capture rate on neutral properties.

### Quotes

- Power: I will never give up! / The captain saved my life. I can't waste it... / This is our chance! All units, move out! / All units, attack speed! / It's now or never! / We have to win! We have to survive!
- Victory: Is everyone OK? / Never give up! / I...I won.
- Defeat: I... I won't give up! Not ever! / I'm sorry, Captain...
- Swap: I'll do my best! / Leave it to me!

## WURM — Wurm — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Wurm plays in CWT until built

### Classic D2D

> -1 vision (owned units) +30% defense (owned units vs. enemy indirect units)

- -1 vision (owned units) <!-- WURM_d2d_vision -->
- +30% defense (owned units vs. enemy @IND units) <!-- WURM_d2d_vs_ind -->

### Classic COP — Tunnel Trouble [2*]

> +2 movement (owned ground units)

- +2 movement (owned @GRD units) <!-- WURM_cop_grd_move -->

### Classic SCOP — Down to Earth [7*]

> -2 HP damage (enemy units) Perfect movement (owned units in clear weather)

- -2 HP damage (enemy units) <!-- WURM_scop_damage -->
- perfect movement (owned units in Clear weather) <!-- WURM_scop_perfect -->

## XAVI — Xavier — Beige Quantum Army [BQ]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Uncertainty
- Miss: Definitives

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- MINA: Kaleidoscope [1*] +5
- CASS: Hidden Agendas [1*] +10
- GRAV: -15

### Classic block (CW): what Xavier plays in CWT until built

### Classic D2D

> Xavier is a master of holographic technology, using various energy sources to generate illusions and cloaking fields. Terrain effects reduce enemy firepower. (-0.25HP dmg per def star)

- (engine) add _DMG "0 - {tile:=DEF} * 2.5" (O unit) <!-- XAVI_d2d_terrain_dmg json -->

### Classic COP — Phasing Charge [3*]

> Attacks inflict more damage than expected. (+20% guaranteed luck)

- (engine) add -POS_LUCK "20" (O unit) <!-- XAVI_cop_minluck json -->
- +20 luck (owned units) <!-- XAVI_cop_maxluck -->

### Classic SCOP — Reality Minus [7*]

> When moved, units leave copies of themselves, able to take orders. These copies vanish the next day. (80/70 after image after unit moves)

- (engine) SPAWN _HP "{_HP}" (O unit) — if 1 - {tgt:#XAVI_IMAGE}; target {"center":"src","expansion":"circle","radius":0} <!-- XAVI_scop_afterimage json -->
- -20% attack (owned XAVI_IMAGE units) <!-- XAVI_scop_image_atk -->
- -30% defense (owned XAVI_IMAGE units) <!-- XAVI_scop_image_def -->

## YUKI — Yukio — Amber Blaze Mercenary [AB]

> Not built for CWT yet: in CWT it plays the classic block at the end. Above it, the design waiting for CWT (meta.design.CWT).

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |

### Statistics

- Hit: Money
- Miss: Traitors

### Day-to-Day (D2D)

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### Synergy

- ERIC: Criminal Intent [1*] +10
- EDWA: Black Merchants [1*] +10
- CARM: Perceivable Opaque [1*] +10
- SONJ: -10
- KANB: -10

### Classic block (CW): what Yukio plays in CWT until built

### Classic D2D

> Can always view opponent's funds and income, while keeping his own hidden. However, a fraction of his daily income is diverted to his "associates". (Hides G, see enemy G, +5% atk, -5% income)

- (engine) set _SHOW_FUNDS[S] 0 (E player) <!-- YUKI_d2d_hide_funds json -->
- (engine) set _SHOW_FUNDS[E] 2 (S player) <!-- YUKI_d2d_see_funds json -->
- +5% attack (owned units) <!-- YUKI_d2d_atk -->
- -5% income (owned properties) <!-- YUKI_d2d_income -->

### Classic COP — Criminal Connections [2*]

> Enemy units are deployed at 8 HP, and they lose their funds at the end of the day. (-2HP enemy deployment, deplete enemy funds end of day)

- -2 HP (enemy units) <!-- YUKI_cop_deploy_hp -->
- set funds to 0 (enemy players at end of turn) <!-- YUKI_cop_drain_funds -->

### Classic SCOP — Underworld Assault [6*]

> Turns enemy terrain effects into firepower bonuses. (+30 atk per enemy def star)

- +[30 * {tile:=DEF}]% attack (owned units) <!-- YUKI_scop_star_atk -->

## ZAND — Zandra — Amber Blaze Idealist [AB]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what Zandra plays in CWT until built

### Classic D2D

> Zandra's troops are trained to withstand sandstorms. Knows how to take advantage of her surroundings. Units recieve increased terrain bonuses. (+2 def per def star, sand immunity)

- +[2 * {tile:=DEF}]% defense (owned non-@SKY units) <!-- ZAND_d2d_star_def -->
- (engine) add_tag "IMMUNE_SAND" (O unit) <!-- ZAND_d2d_sand_immune json -->

### Classic COP — Sand Shift [4*]

> Winds stir up an intense sandstorm for two days. During this period, Zandra's units will always have a terrain advantage. (2 day sand, swap def stars, +1 def star if equal)

- set weather to heavy Sandstorm (all terrain) <!-- ZAND_cop_sand -->
- (engine) add _WEATHER_DAYS 1 (S player) <!-- ZAND_cop_weather_days json -->
- (engine) set _DEF "({d_DEF} ^^ {att.tile:=DEF}) + ({d_DEF} == {att.tile:=DEF})" (A terrain) — if {count:O:*:near(tgt,0)} > 0 <!-- ZAND_cop_star_swap json -->

### Classic SCOP — Desert Gale [7*]

> Winds stir up a deadly sandstorm. Enemy units can only either move or attack, but not both, and thier indirect power is reduced. (Sand, -20% enemy indirect atk, indirect syndrome)

- set weather to heavy Sandstorm (all terrain) <!-- ZAND_scop_sand -->
- -20% attack (enemy @IND units) <!-- ZAND_scop_enemy_ind -->
- (engine) add_tag "NO_MOVE_AND_FIRE" (E unit) <!-- ZAND_scop_syndrome json -->

## ZEKE — ZekeKaina — ? [GD]

> Not built for CWT yet: in CWT it plays the classic block below. Its lines are shown, not imported.

### Classic block (CW): what ZekeKaina plays in CWT until built

### Classic D2D

> +10% defense (owned units on odd numbered days) +10% attack (owned units on even numbered days)

- (engine) +10% defense (owned units) — if {DAY} % 2 == 1 <!-- ZEKE_d2d_odd_def json -->
- (engine) +10% attack (owned units) — if {DAY} % 2 == 0 <!-- ZEKE_d2d_even_atk json -->

### Classic COP — Rock and Roll [2*]

> Swaps attack and defense bonus (owned units) (+20%/+20%) (owned units)

- (engine) action (O unit) <!-- ZEKE_cop_swap_off json -->
- (engine) +10% attack (owned units) — if {DAY} % 2 == 1 <!-- ZEKE_cop_odd_atk json -->
- (engine) +10% defense (owned units) — if {DAY} % 2 == 0 <!-- ZEKE_cop_even_def json -->
- +20% attack (owned units) <!-- ZEKE_cop_atk -->
- +20% defense (owned units) <!-- ZEKE_cop_def -->

### Classic SCOP — Dual Strike [7*]

> (+40%/+40%) (owned units) +2 movement (owned units adjacent to owned unit) +4 HP heal (owned waited units)

- +40% attack (owned units) <!-- ZEKE_scop_atk -->
- +40% defense (owned units) <!-- ZEKE_scop_def -->
- (engine) +2 movement (owned units) — if {count:O:*:near(tgt,1)} >= 2 <!-- ZEKE_scop_adjacent_move json -->
- (engine) heal 4 HP (owned units) — if {_WAITED_NOW} <!-- ZEKE_scop_waited_heal json -->

## ZHAO — Zhoatiantong — ? [GD]

| Field | Value |
|---|---|
| CO Zone | [0~2] (default) |
| Boarding | 0 |

### Statistics

- Hit: Reading
- Miss: Sleeping

### Day-to-Day (D2D)

> His CO Unit costs nothing to load, and loading it pays 90% of that unit's deployment cost into funds.

- +[{src:d_COST} * 90 / 100 |_] funds (owned players) <!-- ZHAO_d2d_board_refund -->
- (engine) remove_tag "BUILD_GRD" (O property) — if {tgt:#BUILD_GRD} <!-- ZHAO_d2d_build_clear_grd json -->
- (engine) remove_tag "BUILD_SKY" (O property) — if {tgt:#BUILD_SKY} <!-- ZHAO_d2d_build_clear_sky json -->
- (engine) remove_tag "BUILD_WTR" (O property) — if {tgt:#BUILD_WTR} <!-- ZHAO_d2d_build_clear_wtr json -->

### Medallion — [[unnamed]]

### Commander Zone (COZ)

### COP — Frontal Strike [5*]

> Gain funds equal to 25% of the deployment cost of each owned unit in the pocket CO zone. Owned properties in the zone can build: Cities ground units, Temporary Airports air units, Temporary Seaports naval units.

- +[{sum:O:d_COST:in_zone} * 25 / 100 |_] funds (owned players) <!-- ZHAO_cop_funds -->
- (engine) add_tag "BUILD_GRD" (O property) — if {tgt:#CITY}; target {"center":"zone"} <!-- ZHAO_cop_build_city json -->
- (engine) add_tag "BUILD_SKY" (O property) — if {tgt:#TAPT}; target {"center":"zone"} <!-- ZHAO_cop_build_airport json -->
- (engine) add_tag "BUILD_WTR" (O property) — if {tgt:#TSPT}; target {"center":"zone"} <!-- ZHAO_cop_build_seaport json -->

### SCOP — Frontal Assault [9*]

> Gain funds equal to 50% of the deployment cost of each owned unit in the pocket CO zone. Owned properties in the zone can build: Cities ground units, Temporary Airports air units, Temporary Seaports naval units.

- +[{sum:O:d_COST:in_zone} * 50 / 100 |_] funds (owned players) <!-- ZHAO_scop_funds -->
- (engine) add_tag "BUILD_GRD" (O property) — if {tgt:#CITY}; target {"center":"zone"} <!-- ZHAO_scop_build_city json -->
- (engine) add_tag "BUILD_SKY" (O property) — if {tgt:#TAPT}; target {"center":"zone"} <!-- ZHAO_scop_build_airport json -->
- (engine) add_tag "BUILD_WTR" (O property) — if {tgt:#TSPT}; target {"center":"zone"} <!-- ZHAO_scop_build_seaport json -->

### Quotes

- Power: The front line is where battles are won. / As the old texts say: know the field, and the field will serve you. / Every soldier at the front is an investment. / Bring the supply lines forward! / A general who stays at the rear learns nothing. / Now, the frontal assault!
- Victory: Exactly as written. / Another chapter for the history books. / A well-read general never sleeps through a battle.
- Defeat: I should have read further ahead... / Hmm... a lesson I must study.
- Swap: Let me turn the page. / I'll take the front.

