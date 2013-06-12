## Attributes

|Attribute|Bottom Limit|Top Limit|Description|
|--------:|:----------:|:-------:|:----------|
|minrange| 1 | 14 | minimum range of fire of an indirect unit. |
|maxrange| minrange+1 | 15 | maximum range of fire of an indirect unit. |
|moverange| 1 | 15 | range in tiles that an object can move. |
|movecost| 1 | 14 | move costs to move onto a tile. |
|vision| 1 | 10 | vision of an object in tiles. |
|att| 50 | 400 | attack rate in percent. |
|counteratt| 50 | 400 | counter attack rate in percent. |
|def| 50 | 400 | defenser rate in percent. |
|luck| -50 | 50 | **UNDER REVIEW** |
|+captureRate| 1 | 50 | capture rate in absolute. |
|*captureRate| 50 | 200 | capture rate in percent. |
|neutralizeWeather| 0 | 1 | if 1 then the weather will be neutralized for a player. |
|firstcounter| 0 | 1 | if 1 then the defender attacks first and then the attacker (swappes attacker and defender ). |
|funds| 1 | 99999 | funds given by properties at turn start (default is 1000).  |
|+fuelDrain| 1 | 1 | **UNDER REVIEW** |
|*fuelDrain| 50 | 200 | **UNDER REVIEW** |
|comtowerbonus| 1 | 100 | bonus in percent given by communication towers. **UNDER REVIEW** |
|+terraindefense| 0 | 12 | terrain defense in stars |
|*terraindefense| 10 | 300 | Changes the terrain defense by a percentual value (default is 100). |


## Object Tags

|Tag|Meaning|When it adds to the tags|
|--------:|:----------:|:----------|
|DIRECT|Direct attacking unit|when a unit attacks directly with it's main weapon|
|INDIRECT|Indirect attacking unit|when a unit attacks indirectly with it's main weapon|