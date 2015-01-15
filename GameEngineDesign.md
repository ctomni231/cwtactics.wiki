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
width: int
maxWidth: int
height: int
maxHeight: int
getTile(x,y)
```

### Tile (extends LayerObject)

### Layer

```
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
isOverlay(): boolean
```

### Input

```
INPUT_KEYBOARD
INPUT_GAMEPAD
INPUT_TOUCH
INPUT_MOUSE
enableInputType(type)
disableInputType(type)
grabCommand()
hasCommands()
```

### StateMachine

```
setState(id: string)
activeState()
```

### ActionInvoker

```
grabAction()
hasActions()
```

### Network

```
setImplementation(impl)
parseMessage(msg)
grabMessage()
hasMessages()
```
