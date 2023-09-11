![Custom Wars](https://i.imgur.com/dfAqrqs.png)

# Custom Wars Tactics Breakdown

## What is the point of this?

Okay, so let's first talk about the purpose of this document. There is so much information about Custom Wars Tactics, but it is a lot harder to find it all in one place. So, instead of having people have to search far and wide to find this data, this document will attempt to accumulate it all in one spot. If it can't fit on here, then we will put links to guide you where this information can be found.

## What is Custom Wars Tactics?

Custom Wars Tactics has two parts, the engine and the community.

The Custom Wars Tactics engine is an attempt to blend the gameplay styles of Advance Wars 2: Black Hole Rising, Advance Wars 3: Dual Strike, and Advance Wars 4: Days of Ruin / Dark Conflict. The goal of this engine is to be as customizable as possible, but the focus of the engine is to be able to customize maps, terrain, properties, units, commanding officers, and game rules. The technologies that we are using for the main game engine is both JavaScript for the online version, and Java for the downloadable version. The plan is to have artificial intelligence (AI) and simple online lobbies.

The Custom Wars Tactics leadership team and community consists of members that are focused on evolving the Advance Wars gameplay, as well as preserving as much of the Advance Wars history as possible. We strive for inclusivity wherever possible, as the more knowledge we have the better we'll be as a learning unit. This project is a spiritual successor to the original Custom Wars, so we hope to achieve what they did and hopefully more in the future. 

# Game Rules

## Introduction

This game is striving to be a mix between Advance Wars 2: Black Hole Rising, Advance Wars 3: Dual Strike, and Advance Wars 4: Days of Ruin / Dark Conflict. However, we can't take everything from everywhere, so this is going to be a breakdown on what the core engine is taking from each of the game types. We did write up one of these before, but as new ideas come in, we do not truly update them in the sheets. I hope to not turn this one into the same thing, but an attempt was made if it does :P. There are also going to be some custom elements in this sheet, which we will label as Custom Wars Tactics. We strive to stay as close to the base games as we possibly can, but you can judge for yourself how good of a job we did.

## Units

### Damage Formula

The damage formula of Custom Wars Tactics is a 50/50 blend of both the Advance Wars 2 and Advance Wars 4 damage formula

| Stars | AW2 | AW4 | CWT |
| :---: | :---: | :---: | :---: |
| 0* | 55% | 55% | 55% |
| 1* | 49% | 50% | 49% |
| 2* | 44% | 45% | 44% |
| 3* | 38% | 42% | 39% |
| 4* | 33% | 39% | 35% |
| 5* | 27% | 36% | 31% |
| 6* | 22% | 34% | 27% |
| 7* | 16% | 32% | 23% |
| 8* | 11% | 30% | 19% |
| 9* | 5% | 28% | 16% |
| 10* | 0% | 27% | 13% |



# Miscellaneous Information 

## Damage Conversion #2

This was made to convert AWDoR defense values into the literal damage percentages for AW2. It is my quick reference for handling how many stars certain defensive values is in AWDoR. For instance, AWDoR Commander Waylon has 410 defense, so that would translate to about 7.5* (100 atk / 175 def) when converting to Advance Wars 2. This chart helps with those types of conversions.

| Stars | AW2 | AWDoR | CWT |
| :---: | | :---: | :---: | :---: |
| 0* | 55% | 100/100 (0*) | 55% |
| 1* | 49% | 100/111 (1*) | 49% |
| 2* | 44% | 100/125 (2*) | 44% |
| 3* | 38% | 100/142 (4*) | 39% |
| 4* | 33% | 100/166 (6*) | 35% |
| 4.5* | 30% | 100/181 (8*) | 33% |
| 5* | 27% | 100/200 (10*) | 31% |
| 6* | 22% | 100/250 (15*) | 27% |
| 7* | 16% | 100/333 (23*) | 23% |
| 7.5* | 13% | 100/400 (30*) | 21% |
| 8* | 11% | 100/500 (40*) | 19% |
| 9* | 5% | 100/1000 (90*) | 16% |
| 9.9* | 1% | 100/2000 (190*) | 14% |
| 10* | 0% | 100/10000 (990*) | 13% |
