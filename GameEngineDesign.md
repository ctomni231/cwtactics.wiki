### EngineOptions

```
namespace: string
gameDivId: string
stateMachines: array<string> 
callback: function
actionBufferSize: int
inputBufferSize: int
networkBufferSize: int
```

### Engine

```
initialize(options: EngineOptions)
```

### Localization

```
selectLanguage(language?:string)
solveKey(key): string|key
```

### AudioChannel

```
CHANNEL_SFX - The sound effects channel
CHANNEL_BG - The background music channel
CHANNEL_MASTER - The channel controlling both the music and sound effects
```

### Audio

```
playSFX(key: string) - Plays the sound effect 
playBG(key: string) - plays background music
stopBG() - Stops Background music from playing
setVolume(channel: AudioChannel, volume) - Controls the volume of the entire channel 
getVolume(channel: AudioChannel) - Gets the volume of the entire channel
```

### Renderer 

```
renderScreen()
shiftScreen(direction, amount)
```

### Storage

```
setItem(key, value, cb<>)
getItem(key, cb<key, value>)
removeItem(key, cb<>)
keys(cb<array<string>>, regex?)
clear(cb<>)
``` 

### AssetCategory (Enum)

```
CATEGORY_MAPS
CATEGORY_IMAGES
CATEGORY_AUDIO
CATEGORY_MODIFICATION
```

### Assets

```
onItemLoaded(cb<item, leftItems: int, category: AssetCategory>)
onCacheItem(cb<item, category: AssetCategory>: boolean)
load()
```

### Screen

```
height: int
width: int
shiftX: int
shiftY: int
setPosition(x,y)
shiftScreen(direction, amount)
setScale(factor: int)
getCurrentScale(): int
```

### Map

```
set/get width: int
set/get height: int
getTile(x,y)
getTileBase(): int
```

### Tile extends LayerObject

```
```

### Layer

```
numberOfAnimationSteps(): int
getContext(n: int): Canvas2dContext
renderScreen(screen: Screen)
// renderScreenShift(direction, amount) 
```

### LayerObject

```
type
```

### ObjectType

```
sprite
```

### Sprite

```
graphic: Image|Canvas
getNumberFrames(): int
spriteHeight: int
spriteWidth: int
offsetX: int
offsetY: int
height: int
width: int
isOverlaySprite(): boolean
drawIntoLayer(layer, x, y, scale): void
drawStepIntoLayer(layer, x, y, scale, step): void
```

### InputData

```
key
x
y
```

### InputType (Enum)

```
INPUT_KEYBOARD
INPUT_GAMEPAD
INPUT_TOUCH
INPUT_MOUSE
```

### Input

```
enableInputType(type: InputType)
disableInputType(type: InputType)
hasCommands(): boolean
grabCommand(): InputData
dropBufferedCommands()
```

### StateMachine

```
setState(id: string)
activeState()
startGameloop()
stopGameloop()
```

### ActionData

```
id
p1
p2
p3
p4
p5
pStr?
```

### Action

```
invoke(data: ActionData)
```

### ActionInvoker

```
grabAction(): ActionData
hasActions(): boolean
```

### Network

```
connect(server: string)
disconnect()
isConnected(): boolean
isGameHost(): boolean
parseMessage(msg)
grabMessage(): ActionData
hasMessages(): boolean
```
