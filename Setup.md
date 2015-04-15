<span>Setup</span>
==================

<span>The engine may be used in two modalities:</span>

-   <span>as a standalone Web application deployed on your own infrastructure. See “Installation” section on how the engine may be build from sources or installed from binary.</span>
-   <span>as a Software-as-a-Service deployed on the SmartCommunity Open Service platform. To access the engine in this modality, the credentials should be requested. See “SmartCommunity Gamification SaaS” section on details regarding this modality. </span>

<span>Installation</span>
-------------------------

### <span>Requirements</span>

<span></span>

<span>The requirements to run gamification engine are the following:</span>

-   <span>oracle java 6 or higher (tested on 1.6.0\_45)
    </span><span class="c0">[http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html\#jdk-6u45-oth-JPR](http://www.google.com/url?q=http%3A%2F%2Fwww.oracle.com%2Ftechnetwork%2Fjava%2Fjavase%2Fdownloads%2Fjava-archive-downloads-javase6-419409.html%23jdk-6u45-oth-JPR&sa=D&sntz=1&usg=AFQjCNH28KgZ8xZUJo0syw0DeNQTcdME2A)</span>
-   <span>mongodb v2.4 or higher (tested on version 2.4.8)
    </span><span class="c0">[https://www.mongodb.org/downloads\#previous](https://www.google.com/url?q=https%3A%2F%2Fwww.mongodb.org%2Fdownloads%23previous&sa=D&sntz=1&usg=AFQjCNEMJxwH-RUpVdjILCr8qGOq8tQGwQ)</span>

<span></span>

<span>To access the sources, the git client is required:</span>

<span class="c0">[http://git-scm.com/](http://www.google.com/url?q=http%3A%2F%2Fgit-scm.com%2F&sa=D&sntz=1&usg=AFQjCNFOqwvh2KbuCJQUVsR5fW38FrTRTw)</span><span> </span>

<span> </span>

<span>To compile from sources</span>

-   <span>apache maven 3 or higher (tested on 3.0.4)
    </span><span class="c0">[http://archive.apache.org/dist/maven/maven-3/3.0.4/](http://www.google.com/url?q=http%3A%2F%2Farchive.apache.org%2Fdist%2Fmaven%2Fmaven-3%2F3.0.4%2F&sa=D&sntz=1&usg=AFQjCNF7CTwpVOQKHPbrJAUAnP6mI3EuBw)</span>

### <span>Build</span>

1.  <span>Clone the sources:  </span>

<span class="c27">git checkout </span><span class="c0">[https://github.com/smartcommunitylab/smartcampus.gamification.git](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fsmartcommunitylab%2Fsmartcampus.gamification.git&sa=D&sntz=1&usg=AFQjCNFhHg68ZztN0E_MVRNiFzhRa-DzTA)</span>

1.  <span>build core with Apache Maven (from the smartcampus.gamification/game-engine.core): </span><span class="c27">mvn install</span>
2.  <span>build web app with Apache Maven (from the smartcampus.gamification/game-engine.web): </span><span class="c27">mvn package</span>

<span>This will produce the ready-to-use executable jar with embedded web server</span>

<span>(in the game-engine.web/target folder).   </span>

<span></span>

### <span>Execution</span>

<span></span>

<span>To run the engine, the executable jar should be built or downloaded. </span>

<span>Latest Binaries and sources of gamification engine are available here
</span><span class="c0">[https://github.com/smartcommunitylab/smartcampus.gamification/releases/](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fsmartcommunitylab%2Fsmartcampus.gamification%2Freleases%2F&sa=D&sntz=1&usg=AFQjCNH_HDtbeFOfgYOwUxnYyXXB8GyvOQ)</span><span> </span>

<span></span>

<span>To start the engine run </span>

<span class="c27">java -jar game-engine.web.jar</span>

<span></span>

### <span>First run</span>

<span></span>

<span>When engine is running you can access the administration console following the link</span>

<span></span>

<span class="c0">[http://localhost:8080/consoleweb/](http://www.google.com/url?q=http%3A%2F%2Flocalhost%3A8080%2Fconsoleweb%2F&sa=D&sntz=1&usg=AFQjCNFxGaa06UO3bT7cyBkArpFpGCtjkQ)</span><span> </span>

<span></span>

<span>Read the tutorial to learn how to use console </span><span class="c0">[here](#h.ta4xjonr58ht)</span><span>.</span>

<span></span>

<span>You can invoke operations on engine use its REST API interface. (for details </span><span class="c0">[here](#h.tkyzddjbhszc)</span><span>) </span>

<span></span>

<span>SmartCommunity Gamification SaaS</span>
---------------------------------------------

<span>You can access remotely to gamification engine connecting to smartcommunity console.</span>

<span></span>

<span>To access the remote console you must:</span>

-   <span>Ask for an account to SmartCommunity Lab</span>
-   <span>Visit the url </span><span class="c0">[https://dev.smartcommunitylab.it/gamification/consoleweb/](https://www.google.com/url?q=https%3A%2F%2Fdev.smartcommunitylab.it%2Fgamification%2Fconsoleweb%2F&sa=D&sntz=1&usg=AFQjCNG6VqDcxoYlxxEt24Wcn_BYsE6SvA)</span><span> </span><span> </span>
-   <span>Connect to web console using credentials received.</span>

<span></span>
