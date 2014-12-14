# Custom Wars: Tactics - Deployment

**Authors: Cesar Ramirez, JakeSamiRulz (ctomni231) and BlackCat (Tapsi)** 
**Version: 14.12.2014**

Custom Wars Tactics can run on any system that supports Eclipse, Git and Maven.


### CustomWars:Tactics game engine

This section decribes how you can build the game engine from source.

#### Requirements

* Eclipse 4.4.1
* Git
* Maven (Should be included in Eclipse)

#### Setup the development environment

1. Download and install Eclipse 4.4.1
2. Make sure that *Maven Integration for Eclipse* is installed from the *Eclipse Marketplace*
3. Checkout the web page source from our github repository and select the *master* branch
4. Import the folder as java project
5. Convert the project to a maven project by selecting the following in the context menu: *Configure => Convert to maven project*
6. Create a new *Maven build* starter in the *Run => Run Configurations..* dialog with the name *BUILD GAME ENGINE JS*
  6.1. Set the working directory to the folder of the web page project
  6.2. Add *compile org.st-js:maven-plugin:generate* as maven goal
  6.3. *EMBEDDED 3.x.y.z* should be selected as maven runtime
  

#### Build the game

*..Under construction..*


#### Running the game

*..Under construction..*


### CustomWars:Tactics web page

This section describes how you can build the web page from source.

#### Requirements

* Eclipse 4.4.1
* Git
* Maven (Should be included in Eclipse)

#### Setup the development environment

1. Download and install Eclipse 4.4.1
2. Make sure that *Maven Integration for Eclipse* is installed from the *Eclipse Marketplace*
3. Checkout the web page source from our github repository and select the *gh-pages* branch
4. Import the folder as java project
5. Convert the project to a maven project by selecting the following in the context menu: *Configure => Convert to maven project*
6. Create a new *Maven build* starter in the *Run => Run Configurations..* dialog with the name *BUILD WEBPAGE JS*
  6.1. Set the working directory to the folder of the web page project
  6.2. Add *compile org.st-js:maven-plugin:generate org.apache.maven.plugins:maven-antrun-plugin:run* as maven goal
  6.3. *EMBEDDED 3.x.y.z* should be selected as maven runtime


#### Build the web page

1. Run the *BUILD WEBPAGE JS* starter to generate the javascript file *(There should be a **BUILD SUCCESS** in your console when the build was successful)*
2. Start a http server which uses your project folder as document root
3. Open *localhost/index.html* in your web browser

#### Publish the web page

1. Check the web page by doing everything in *Build the web page*
2. Commit your changes
3. Publish your committed stuff to the repository

The changes should be visible on *ctomni231.github.io/cwtactics* in some minutes.
