
The engine may be used in two modalities:

*as a standalone Web application deployed on your own infrastructure. See “Installation” section on how the engine may be build from sources or installed from binary.
* as a Software-as-a-Service deployed on the SmartCommunity Open Service platform. To access the engine in this modality, the credentials should be requested. See “SmartCommunity Gamification SaaS” section on details regarding this modality.

## Installation


### Requirements

The requirements to run gamification engine are the following:

*   oracle java 6 or higher (tested on 1.6.0\_45)
    [http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html\#jdk-6u45-oth-JPR](http://www.google.com/url?q=http%3A%2F%2Fwww.oracle.com%2Ftechnetwork%2Fjava%2Fjavase%2Fdownloads%2Fjava-archive-downloads-javase6-419409.html%23jdk-6u45-oth-JPR&sa=D&sntz=1&usg=AFQjCNH28KgZ8xZUJo0syw0DeNQTcdME2A)
*  mongodb v2.4 or higher (tested on version 2.4.8)
   [https://www.mongodb.org/downloads\#previous](https://www.google.com/url?q=https%3A%2F%2Fwww.mongodb.org%2Fdownloads%23previous&sa=D&sntz=1&usg=AFQjCNEMJxwH-RUpVdjILCr8qGOq8tQGwQ)

To access the sources, the git client is required:

[http://git-scm.com/](http://www.google.com/url?q=http%3A%2F%2Fgit-scm.com%2F&sa=D&sntz=1&usg=AFQjCNFOqwvh2KbuCJQUVsR5fW38FrTRTw)

To compile from sources

* apache maven 3 or higher (tested on 3.0.4)
    [http://archive.apache.org/dist/maven/maven-3/3.0.4/](http://www.google.com/url?q=http%3A%2F%2Farchive.apache.org%2Fdist%2Fmaven%2Fmaven-3%2F3.0.4%2F&sa=D&sntz=1&usg=AFQjCNF7CTwpVOQKHPbrJAUAnP6mI3EuBw)

### Build

1.  Clone the sources:  

git checkout [https://github.com/smartcommunitylab/smartcampus.gamification.git](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fsmartcommunitylab%2Fsmartcampus.gamification.git&sa=D&sntz=1&usg=AFQjCNFhHg68ZztN0E_MVRNiFzhRa-DzTA)

2.  build core with Apache Maven (from the smartcampus.gamification/game-engine.core): 
``mvn install
3.  build web app with Apache Maven (from the smartcampus.gamification/game-engine.web): 

`mvn package`

This will produce the ready-to-use executable jar with embedded web server

(in the game-engine.web/target folder).

### Execution

To run the engine, the executable jar should be built or downloaded.

Latest Binaries and sources of gamification engine are available here
[https://github.com/smartcommunitylab/smartcampus.gamification/releases/](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fsmartcommunitylab%2Fsmartcampus.gamification%2Freleases%2F&sa=D&sntz=1&usg=AFQjCNH_HDtbeFOfgYOwUxnYyXXB8GyvOQ)

To start the engine run

`java -jar game-engine.web.jar`

### First run

When engine is running you can access the administration console following the link

[http://localhost:8080/consoleweb/](http://www.google.com/url?q=http%3A%2F%2Flocalhost%3A8080%2Fconsoleweb%2F&sa=D&sntz=1&usg=AFQjCNFxGaa06UO3bT7cyBkArpFpGCtjkQ)

Read the tutorial to learn how to use console [here](#h.ta4xjonr58ht).



You can invoke operations on engine use its REST API interface. (for details [here](#h.tkyzddjbhszc))

## SmartCommunity Gamification SaaS

You can access remotely to gamification engine connecting to smartcommunity console.

To access the remote console you must:

*  Ask for an account to SmartCommunity Lab
* Visit the url [https://dev.smartcommunitylab.it/gamification/consoleweb/](https://www.google.com/url?q=https%3A%2F%2Fdev.smartcommunitylab.it%2Fgamification%2Fconsoleweb%2F&sa=D&sntz=1&usg=AFQjCNG6VqDcxoYlxxEt24Wcn_BYsE6SvA)
* Connect to web console using credentials received.