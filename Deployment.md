![Custom Wars](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/cwtactics.png)

----

## Custom Wars: Tactics - Deployment

**Authors: Cesar Ramirez and JakeSamiRulz (ctomni231)** 
**Version: 1.1 (28.04.2014)**

Custom Wars Tactics can run on any system that supports NodeJS(0.3.5) and Python. This are the platforms where CWT has been deployed and tested: NodeJS is not a requirement for Version 0.4.

### Linux:
* Arch Linux(x86)

### Windows
* Windows 7

***
## Requirements (Version 0.38):

* python2 (not version 3)

## Build the environment (Version 0.38):

- Go to the home directory for the game using command prompt or terminal.
- Start the python server with the command "python -m SimpleHTTPServer 8000".

## Running the Game (Version 0.38)

- http://localhost:8000/build/0.3.6/body.html

***
## Requirements (Version 0.3.5):
* nodeJS (latest version)
* npm (latest version)
* python2 (not version 3)
* uglifyJS (installed by npm)
  - To uglifyJS will be installed via npm, the command to do it is "npm install uglify-js -g". Given certain environments and permissions you may need to change this command.

## Build the environment (Version 0.3.5):
- Go to the home directory for the game using command prompt or terminal.
- Crete the folder "dist" and "dist/nightly".
- Run the command "node jsBin/buildGame.js".
- The game should build properly.
- Start the python server with the command "python -m SimpleHTTPServer 8000".

## Running the Game (Version 0.3.5)
- Go to link "http://localhost:8000/dist/nightly/game_dev/game.html"
- If game does not run, then open up Developer console and type "controller.screenStateMachine.event( 'start' );"