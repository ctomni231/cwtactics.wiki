### Engine

```
initialize(namespaces: array<string>, cb)
```

### Localization

```
selectLanguage(language?:string)
solveKey(key): string|key
```

### Audio

```
CHANNEL_SFX : The sound effects channel (int)
CHANNEL_BG : The background music channel (int)
CHANNEL_MASTER : The channel controlling both the music and sound effects (int)
playSFX(key) : Plays the sound effect - key(int): effect number : returns null
playBG(key) : plays background music - key (int): music number : returns null
stopBG() : Stops Background music from playing : returns null
setVolume(channel, volume) : Controls the volume of the entire channel 
getVolume(channel) : Gets the volume of the entire channel
```

### Renderer 

```
renderScreen()
shiftScreen(direction, amount)
```

### Storage

```
registerHandler(impl)
setItem(key, value, cb)
getItem(key, cb)
removeItem(key, cb)
keys(cb, regex?)
clear(cb)
``` 

### Assets

```
CATEGORY_MAPS
CATEGORY_IMAGES
CATEGORY_AUDIO
CATEGORY_MODIFICATION
onFinishedStep(cb(item, leftItems: int, category))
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
getCurrentScale()
```

### Map

```
set/get width: int
set/get height: int
getTile(x,y)
getTileBase(): int
```

### Tile (extends LayerObject)

### Layer

```
numberOfAnimationSteps(): int
getContext(n): Canvas2dContext
renderScreen(screen)
renderScreenShift(direction, amount) _(maybe internal to prevent logic)_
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
height
width
offsetX
offsetY
isOverlaySprite(): boolean
drawIntoLayer(layer, x, y, scale): void
drawStepIntoLayer(layer, x, y, scale, step): void
```

### Input

```
InputData(key,x,y): class
INPUT_KEYBOARD
INPUT_GAMEPAD
INPUT_TOUCH
INPUT_MOUSE
enableInputType(type)
disableInputType(type)
grabCommand(): InputData
hasCommands(): boolean
```

### StateMachine

```
setState(id: string)
activeState()
startGameloop()
stopGameloop()
```

### ActionInvoker

```
ActionData(id,p1,p2,p3,p4,p5,pStr): class
grabAction(): ActionData
hasActions(): boolean
```

### Network

```
setImplementation(impl)
parseMessage(msg)
grabMessage()
hasMessages()
```
