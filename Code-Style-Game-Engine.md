This document describes the style of the source code and program design of the game engine. 

# Namspaces

The game engine is the whole number of objects and values in the root level object _cwt_. All logic of the game engine is stored in this object. It is the _cwt namespace_. Objects normally wraps variables of the same context. Regardless of this common used practice we use try to use a one level deep _cwt namespace_. This means you cannot go deeper than `cwt[varName]`. We use the privacy pattern ( see chapter Privacy ) to combine many variables to one context **visually**.

    cwt.myObj_var1 = 0;
    cwt.myObj_var2 = 1;
    cwt.myObj_var3 = true;
    cwt.myObj_var4Private_ = true;

The example above shows a way to realize a context object with name _myObj_ without having to create an object. 

# Privacy 

The language JavaScript itself does not provide any support for private values (**ES5 Specs**). We've decided to use a common pattern for private values. Every private value will marked with a `_` character at the end. Every private variable is only allowed to access directly from the same document where it is defined. 