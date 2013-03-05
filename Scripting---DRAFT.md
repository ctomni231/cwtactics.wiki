### Where is the code?

We should use plain Javascript because we already using it to describe data. In some discussions we came to the point that the engine decides the actions that scripts can do. 

    co:{
      name:"test",
      cop:{
        after_wait: function( ... ){
          if( model.units[uid].type === "INFT" ){
             action.giveMoney( model.units[uid].owner, 100 );
          }
        }
      }
    }


### Connection to game events

The biggest problem is how to connect the scripts to the game. But thanks to the action structure we simply can wrap every action. My idea is to allow the injection of the scripts before and after the action.

```
var actionKey;

scriptEngine.event( "before_"+actionKey, ... );

stack.doAction( ... );

scriptEngine.event( "after_"+actionKey, ... );
```

### Script owners


### Lifecycle of scripts

Some scripts remain on the field. Some scripts are only active for one day. Another approach of JSR is that script are only active after given intervalls. The main time unit of scripts will be turns and time. You can control the turn timing with the following values:

```
n = 2 active for two days
n = 1 active for one day
n = 0 active for this turn
n = -1 activates for one day every day ( aka forever active )
n = -2 activates for one day every second day
```

A timer activates after a given time. The start of the time check is the start of the game round. This is important for missile missions. 

To summarize, the engine has two time units. The first is called a `tick` and second one the `time`. Both counters will be ticked by the engine. A turn is usually a tick in `Custom Wars Tactics`. That means the above measure must be multiplied. 

```
if n > 0
   ticks = n*numberOfPlayers

if n = 0
   tick = 1

if n < 0
   tick = numberOfPlayers
   add tick again after being called
```

May this implementation could work...

```
function createTimer(){
  var timer = {};

  timer._connected = [];
  timer._ticks = 0;

  timer.ticks = function( n ){
    timer._ticks += n;
  }

  timer.clean = function(){
    timer._ticks = 0;
  }
  
  return timer;
}

// ?? 
scriptEngine.connectTimer = function(){ ... }

// ?? 
scriptEngine.disconnectTimer = function(){ ... }
```

### Script Memory

The script memory gives the ability to persist data between the events. This storage will be saved along with the save file. We need to divide it into a set of sub scopes to ensure that scripts do not overwrite values of other scripts ( specially when two different owners has the same scripts ). Every script owner should run its scripts in its own scope. 

### Script Context

A context is the object that will be called along with the function. The context is available with the keyword ```this```. At the moment we consider that a context will have:

1. script memory as ```memory```
2. script owner as ```owner```
3. script object ( that invokes the script ) as ```invoker```

----

# 5.3.13

### No runtime compiling

After some benchmarks we saw that compiling may harm performance and ram. In an unrealistic test case we was able to bring Chrome into a non-responsable state. This scenario may was unrealistic but shows that a compiling of a lot of scripts to functions in a short time with `eval`. May further tests shows that these problems was a result of the test case (BTW. we used 10 million rules --> 10 million function objects). This was the approach...

```
function parseRule( content ){
  "use strict";

  var fn;
  eval("fn = function(){"+content+"}");

  return fn;
}

ram = { x:0 };

myRule = parseRule("ram.x++");

myRule();

assert( ram.x === 1 );

```
