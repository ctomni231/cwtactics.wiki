### EngineOptions

```
namespace: string
gameDivId: string
stateMachines: array<string> 
callback: function
actionBufferSize: int
inputBufferSize: int
networkBufferSize: int
disableImageSmooth: boolean
screenSize: [width: int, height: int]
onIncomingNetworkMessage: function<messgage: string>: ActionData
onItemLoaded: function<item, leftItems: int, category: AssetCategory>
onTryToCacheItem: function<item, category: AssetCategory>: boolean
```

### Engine

```
initialize(options: EngineOptions)
getBean(className: string): object
getBeansOfType(class: function): array<object>
```

### Event

```
subscribe(signal, fn)
unsubscribe(signal, fn)
unsubscribeAll(signal)
emit(signal, object...)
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
MAPS
IMAGES
AUDIO
MODIFICATION
```

### Assets

```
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
scale: int (-> with setter)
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
getIndex(): int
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
hideLayer(index: int)
showLayer(index: int)
```

### InputData

```
key
x
y
```

### InputType (Enum)

```
KEYBOARD
GAMEPAD
TOUCH
MOUSE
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
grabMessage(): ActionData
hasMessages(): boolean
```

#Logger


