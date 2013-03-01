### Where is the code?

We should use plain Javascript because we already using it to describe data. In some discussions we came to the point that the engine decides the actions that scripts can do. 

    co:{
      name:"test",
      cop:{
        afterWait: function( uid ){
          if( model.units[uid].type === "INFT" ){
             action.giveMoney( model.units[uid].owner, 100 );
          }
        }
      }
    }


### Connection to game events

The biggest problem is how to connect the scripts to the game. But thanks to the action structure we simply can wrap every action. My idea is to allow the injection of the scripts before and after the action.

    // FIRE BEFORE SCRIPTS
    stack.doAction( ... );
    // FIRE AFTER SCRIPTS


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

### Script Memory

The script memory gives the ability to persist data between the events. This storage will be saved along with the save file. We need to divide it into a set of sub scopes to ensure that scripts do not overwrite values of other scripts ( specially when two different owners has the same scripts ). Every script owner should run its scripts in its own scope. 

### Script Context

A context is the object that will be called along with the function. The context is available with the keyword ```this```. At the moment we consider that a context will have:

1. script memory as ```memory```
2. script owner as ```owner```
3. script object ( that invokes the script ) as ```invoker```