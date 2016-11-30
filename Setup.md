
The engine may be used in two modalities:

* as a standalone Web application deployed on your own infrastructure. See “Installation” section on how the engine may be build from sources or installed from binary.
* as a Software-as-a-Service deployed on the SmartCommunity Open Service platform. To access the engine in this modality, the credentials should be requested. See “SmartCommunity Gamification SaaS” section on details regarding this modality.

## Installation

### Requirements

The requirements to run gamification engine are the following:

* oracle java 6 or higher (tested on 1.6.0\_45)
    [http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html\#jdk-6u45-oth-JPR](http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html\#jdk-6u45-oth-JPR)
*  mongodb v2.4 or higher (tested on version 2.4.8)
   [https://www.mongodb.org/downloads\#previous](https://www.mongodb.org/downloads\#previous)

To access the sources, the git client is required:

[http://git-scm.com/](http://git-scm.com/)

To compile from sources

* apache maven 3 or higher (tested on 3.0.4)
    [http://archive.apache.org/dist/maven/maven-3/3.0.4/](http://archive.apache.org/dist/maven/maven-3/3.0.4/)

### Build

1. Clone the sources:  
    `git checkout https://github.com/smartcommunitylab/smartcampus.gamification.git`
2. build core with Apache Maven (from the smartcampus.gamification/game-engine.core):  
    `mvn install`
3.  build web app with Apache Maven (from the smartcampus.gamification/game-engine.web):  
    `mvn package`

This will produce the ready-to-use executable jar with embedded web server (in the game-engine.web/target folder).

### Execution

To run the engine, the executable jar should be built locally or downloaded here: [https://github.com/smartcommunitylab/smartcampus.gamification/releases/](https://github.com/smartcommunitylab/smartcampus.gamification/releases/).

The releases page contains the latest binaries and sources of gamification engine.

To start the engine run

`java -jar game-engine.web.jar --server.contextPath=/gamification`

### First run

When engine is running you can access the administration console following the link

[http://localhost:8080/gamification/consoleweb/](http://localhost:8080/gamification/consoleweb/)

Read the tutorial to learn how to use console [here](Tutorial).



You can invoke operations on engine use its REST API interface. (for details [here](REST API engine))

## SmartCommunity Gamification SaaS

You can access remotely to gamification engine connecting to smartcommunity console.

To access the remote console you must:

*  Ask for an account to SmartCommunity Lab
* Visit the url [https://dev.smartcommunitylab.it/gamification/consoleweb/](https://dev.smartcommunitylab.it/gamification/consoleweb/)
* Connect to web console using credentials received.