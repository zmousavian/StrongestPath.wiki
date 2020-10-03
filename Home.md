StrongestPath is a Cytoscape 3.0 application that enables to look for one or more cascades of interactions connecting two single or groups of proteins in a collection of protein-protein interaction (PPI) network or signaling network databases. When there are different levels of confidence over the interactions, it is able to process them and identify the cascade of interactions having the highest total confidence score. Given a set of proteins, StrongestPath can extract and show the network of interactions among them from the given databases, and expand the network by adding new proteins having the most interactions with highest total confidence to the current proteins. The application can also identify any activation or inhibition regulatory paths between two distinct sets of transcription factors and target genes. This appli-cation can be either used with a set of built-in human and mouse PPI or signaling databases, or any user-provided database for some organism. 

![AppLogo](https://cloud.githubusercontent.com/assets/6417359/8391749/8c16ec44-1ce2-11e5-9e04-7fe1eaa7a255.png)

## Requirements

#### Running
* Cytoscape version 3.x.

#### Compiling Java code 
* [Balloon tooltip java library](https://balloontip.java.net)
* Cytoscape 3.x jar file.

Both are included in the project files under `lib` folder.


## How to compile

Please run the following commands in the same directory as the `.java` files are located.
```
javac -source 1.6 -cp ".:./lib/*" *.java
jar cfm StrongestPath.jar META-INF/MANIFEST.MF *.class
```

## Quick Start - Demo

All you need to get started is Cytoscape 3.x and the StrongestPath app!

1- Download and install [Cytoscape](http://www.cytoscape.org).

2- Download the app from here: [Strongest Path](http://apps.cytoscape.org/apps/strongestpath)

<!-- 3- More detailed information can be found in the Installation Section. -->

3- Open Cytoscape and install the StrongestPath app by:
Apps -> App Manager -> Install from file.
Then browse to the location you downloaded the StrongestPath app.

4- Run the plugin, which is under Apps menu.

* You can find the instruction on how to run the app [here](https://github.com/zmousavian/StrongestPath/wiki/How-to-run-the-app!).
