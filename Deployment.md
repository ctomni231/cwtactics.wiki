![Custom Wars](http://i1264.photobucket.com/albums/jj496/CustomWarTactics/cwtactics.png)

----

## Custom Wars: Tactics - Deployment

**Authors: Cesar Ramirez and JakeSamiRulz (ctomni231)** 
**Version: 1.0 (26.01.2014)**

Custom Wars Tactics can run on any system that supports nodeJS and python. This are the platforms where CWT has been deployed and tested:

### Linux:
* Arch Linux(x86)

## Requirements:
* nodeJS (latest version)
* npm (latest version)
* python2 (not version 3)
* uglifyJS (installed by npm)
  - To uglifyJS will be installed via npm, the command to do it is "npm install uglify-js -g". Given certain environments and permissions you may need to change this command.

## Build the environment:
- Go to the home directory for the game using command prompt or terminal.
- Crete the folder "dist" and "dist/nightly".
- Run the command "node jsBin/buildGame.js".
- The game should build properly.
- Start the python server with the command "python -m SimpleHTTPServer 8000".

## Running the Game
- Go to link "http://localhost:8000/dist/nightly/game_dev/game.html"
- If game does not run, then open up Developer console and type "controller.screenStateMachine.event( 'start' );"