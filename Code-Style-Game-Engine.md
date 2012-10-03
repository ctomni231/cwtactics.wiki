This document describes the style of the source code and program design of the game engine. 


# Folder Structure

    srcGameEngine\
      controller\*.js
      system\*.js
      main.js

### Main

Main is the start entry of the complete game engine. It contains the basic structure of custom wars tactics and some basic utility functions.

### System

The system scripts contains the backend logic of the game engine. This stuff has nothing to do with the game logic. System modules solves things like logging, persistence, tags and so on. This scripts will be loaded before any controller modules are loaded.

### Controller

The sum of the controller modules realizes the game. Every action or logic that stands in a relationship to game content will be stored here.

# Namspaces

The game engine is the whole number of objects and values in the root level object _cwt_. All logic of the game engine is stored in this object. It is the _cwt namespace_. Objects normally wraps variables of the same context. Regardless of this common used practice we use try to use a one level deep _cwt namespace_. This means you cannot go deeper than `cwt[varName]`. We use the privacy pattern ( see chapter Privacy ) to combine many variables to one context visually.

    cwt.myObj_var1 = 0;
    cwt.myObj_var2 = 1;
    cwt.myObj_var3 = true;
    cwt.myObj_var4Private_ = true;

The example above shows a way to realize a context object with name _myObj_ without having to create an object. 

# Privacy 

The language JavaScript itself does not provide any support for private values (**ES5 Specs**). We've decided to use a common pattern for private values. Every private value will marked with a `_` character at the end. Every private variable is only allowed to access directly from the same document where it was defined. 

# Comments and Documentation

Documentation and comments are written in english. The javascript source documentation is written to fit the jsDoc 2 specifications. Comments are written in capital letters to have a good contrast. Unlike source code documentation, comments may not have a layout or special syntax. 

    /** 
     * I'm a nice function to make ....
     **/
    cwt.niceFn = function(){
      
      // HERE WE DO SOMETHING
      ...do something...
    }

    /** @private */
    cwt.privateVar_ = ...