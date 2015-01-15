### Assets

```
onFinish(cb)
onStepFinished(cb)
onCategoryFinished(cb)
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
```