<span>Gamification Engine User Guide</span>

<span>Fondazione Bruno Kessler - Smart Community Lab</span>

<span>DRAFT - Version 0.1 - Date:2015-04-10</span>

<span></span>

<span class="c0">[Introduction](#h.wixp5ekkng0n)</span>

<span class="c0">[Setup](#h.ocf8ekw7uihq)</span>

<span class="c0">[Installation](#h.vh6xipqxkt3q)</span>

<span class="c0">[Requirements](#h.lseupzljbswv)</span>

<span class="c0">[Build](#h.zb05vn9xd4w7)</span>

<span class="c0">[Execution](#h.89wbrohph4zu)</span>

<span class="c0">[First run](#h.fi97hofrxmle)</span>

<span class="c0">[SmartCommunity Gamification SaaS](#h.e23pm9vzmr7x)</span>

<span class="c0">[Game model](#h.pvtje1qgk2li)</span>

<span class="c0">[Game](#h.f21zzu5f4djp)</span>

<span class="c0">[Game Action](#h.q5mqeddlw2ww)</span>

<span class="c0">[Game Concepts](#h.1rx0hlolp385)</span>

<span class="c0">[Game Rules](#h.68oi7jn82rjh)</span>

<span class="c0">[Game Tasks](#h.dmyrjcjwksj3)</span>

<span class="c0">[Console User Guide](#h.ta4xjonr58ht)</span>

<span class="c0">[Games](#h.oj90linm7l76)</span>

<span class="c0">[Game Details](#h.jf43s55b0xya)</span>

<span class="c0">[Game Concepts](#h.8gjn6o1rve3s)</span>

<span class="c0">[Game Actions](#h.erliatbzvj8v)</span>

<span class="c0">[Game Rules](#h.5nvuciur3ixf)</span>

<span class="c0">[Game Tasks](#h.49espsitn0k0)</span>

<span class="c0">[Tutorial](#h.ssfyn3sysjg5)</span>

<span class="c0">[Mobility Game](#h.r9jwss31pa87)</span>

<span class="c0">[Game Concepts](#h.egds03mv8xqu)</span>

<span class="c0">[Game Actions](#h.rij8ltjsuse3)</span>

<span class="c0">[Game Rules](#h.14a1ji50fg0k)</span>

<span class="c0">[Game Classification Tasks](#h.1o30nvu4qywk)</span>

<span class="c0">[Game Execution](#h.c5avx76zyuqb)</span>

<span class="c0">[Initial State](#h.wpxnej7p5buw)</span>

<span class="c0">[Triggering User Action](#h.392zr8wi2trf)</span>

<span class="c0">[REST API engine](#h.tkyzddjbhszc)</span>

<span class="c0">[Execute an action](#h.9fe14rh3aoxe)</span>

<span class="c0">[Read player state](#h.6fgk0ddktny3)</span>

<span class="c0">[Read all player state in game](#h.l7iou2toaemu)</span>

<span class="c0">[Read notifications about a player](#h.l7iou2toaemu)</span>

<span class="c0">[Read notifications of a game](#h.l7iou2toaemu)</span>

<span class="c0">[Advances options](#h.pbr903u0cxbf)</span>

<span></span>

<span>Introduction</span>
=========================

<span>This document describes the gamification engine, the conceptual model of the game as used in the engine, the API exposed by the engine, and provides a brief tutorial on how the game may be constructed and executed.</span>

------------------------------------------------------------------------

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

<span class="c0">[http://git-scm.com/](http://www.google.com/url?q=http%3A%2F%2Fgit-scm.com%2F&sa=D&sntz=1&usg=AFQjCNFOqwvh2KbuCJQUVsR5fW38FrTRTw)</span><span> </span>

<span> </span>

<span>To compile from sources</span>

-   <span>apache maven 3 or higher (tested on 3.0.4)
    </span><span class="c0">[http://archive.apache.org/dist/maven/maven-3/3.0.4/](http://www.google.com/url?q=http%3A%2F%2Farchive.apache.org%2Fdist%2Fmaven%2Fmaven-3%2F3.0.4%2F&sa=D&sntz=1&usg=AFQjCNF7CTwpVOQKHPbrJAUAnP6mI3EuBw)</span>

### <span>Build</span>

1.  <span>Clone the sources:  </span>

<span class="c27">git checkout </span><span class="c0">[https://github.com/smartcommunitylab/smartcampus.gamification.git](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fsmartcommunitylab%2Fsmartcampus.gamification.git&sa=D&sntz=1&usg=AFQjCNFhHg68ZztN0E_MVRNiFzhRa-DzTA)</span>

1.  <span>build core with Apache Maven (from the smartcampus.gamification/game-engine.core): </span><span class="c27">mvn install</span>
2.  <span>build web app with Apache Maven (from the smartcampus.gamification/game-engine.web): </span><span class="c27">mvn package</span>

<span>This will produce the ready-to-use executable jar with embedded web server</span>

<span>(in the game-engine.web/target folder).   </span>

<span></span>

### <span>Execution</span>

<span></span>

<span>To run the engine, the executable jar should be built or downloaded. </span>

<span>Latest Binaries and sources of gamification engine are available here
</span><span class="c0">[https://github.com/smartcommunitylab/smartcampus.gamification/releases/](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fsmartcommunitylab%2Fsmartcampus.gamification%2Freleases%2F&sa=D&sntz=1&usg=AFQjCNH_HDtbeFOfgYOwUxnYyXXB8GyvOQ)</span><span> </span>

<span></span>

<span>To start the engine run </span>

<span class="c27">java -jar game-engine.web.jar</span>

<span></span>

### <span>First run</span>

<span></span>

<span>When engine is running you can access the administration console following the link</span>

<span></span>

<span class="c0">[http://localhost:8080/consoleweb/](http://www.google.com/url?q=http%3A%2F%2Flocalhost%3A8080%2Fconsoleweb%2F&sa=D&sntz=1&usg=AFQjCNFxGaa06UO3bT7cyBkArpFpGCtjkQ)</span><span> </span>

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
-   <span>Visit the url </span><span class="c0">[https://dev.smartcommunitylab.it/gamification/consoleweb/](https://www.google.com/url?q=https%3A%2F%2Fdev.smartcommunitylab.it%2Fgamification%2Fconsoleweb%2F&sa=D&sntz=1&usg=AFQjCNG6VqDcxoYlxxEt24Wcn_BYsE6SvA)</span><span> </span><span> </span>
-   <span>Connect to web console using credentials received.</span>

<span></span>

------------------------------------------------------------------------

<span>Game model</span>
=======================

<span></span>

<span>Each game model defined with the gamification engine consists of a set of elements, such as game </span><span class="c22">actions</span><span>, game </span><span class="c22">concepts</span><span>, </span><span class="c22">rules</span><span>, and </span><span class="c22">tasks</span><span>. During the game execution, the game </span><span class="c22">state</span><span> is being populated and maintained. The game state is represented with the state of its individual players, namely</span><span> </span><span class="c22">user state</span><span>, such as current user points, badges earned, etc.</span>

<span>Game</span>
-----------------

<span>The game is a container of other element and is defined with the following set of attributes:</span>

-   <span class="c11">id</span><span>: automatically assigned from system. It uniquely identifies the game within the engine instance. The game ID is important for relating the actions to the game state during the execution.</span>
-   <span class="c11">name</span><span>: the game name.</span>
-   <span class="c11">owner</span><span>: the user owner of the game. This is the ID of the game manager, and is relevant for the multitenant execution environment. </span>
-   <span class="c11">game model</span><span>: the set of concept instances used by this specific game (different types of points, badges, rules, classifications, etc).</span>

<span>Game Action</span>
------------------------

<span>The game actions represent the game-specific events that triggers changes in the game state. The game actions may be</span><span> </span><span class="c22">external</span><span> and </span><span class="c22">internal</span><span>. The external actions correspond to the user actions (when triggered, e.g., through a mobile app), while the internal ones correspond to the system triggers (e.g., timers to recalculate periodic user classifications). Each action may carry some data with it.</span>

<span>Game Concepts</span>
--------------------------

<span>The game concepts represent elements like points and badges. Each game may define its own set of points (green points, community points, etc.), as well as badge collections. Participating to the game (through the actions), the user can earn or lose the points (i.e., her state changes).</span>

<span>Game Rules</span>
-----------------------

<span>A rule defines how the state of the users changes in reaction to some actions. Rules follow the “event-condition-action” paradigm, where event corresponds to the game action triggering the rule, condition represent the situation around the current user state and the action payload, and the action defines how the state should evolve (e.g., points that are added, badge that is earned, and the notification is sent).</span>

<span>Currently, the Drools Rule (</span><span class="c0">[http://www.drools.org/](http://www.google.com/url?q=http%3A%2F%2Fwww.drools.org%2F&sa=D&sntz=1&usg=AFQjCNEi8qMdKTUODEboC3eHjBTF_58_Tw)</span><span>) language is used for specifying the game rools.</span>

<span>Game Tasks</span>
-----------------------

<span>The task defines a periodically scheduled internal actions and their characteristics. A typical example of the game task is the classification task, where for some specific type of points the activity is triggered on a fixed schedule (e.g., daily) to incentivate best users. </span>

<span>Console User Guide</span>
===============================

<span>The Gamification Engine is equipped with a Web console, where the games may be configured.</span>

<span>When run locally, the web console is accessible through the following link</span>

<span></span>

<span class="c0">[http://localhost:8080/consoleweb/](http://www.google.com/url?q=http%3A%2F%2Flocalhost%3A8080%2Fconsoleweb%2F&sa=D&sntz=1&usg=AFQjCNFxGaa06UO3bT7cyBkArpFpGCtjkQ)</span>

<span></span>

<span>Games</span>
------------------

<span>in console homepage you can find the list of your games.</span>

<span>You can delete a game clicking the X button (after confirmation, as every delete operation in the console), view game details clicking on game name or create a new game clicking “</span><span class="c22">Add new game</span><span>”</span><span> button.</span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 246.00px;">![screen1.png](images/image03.png)</span>

<span></span>

<span>You can create a new game inserting the name and eventually an expiration date for it.</span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 316.00px;">![screen2.png](images/image05.png)</span>

<span></span>

<span>Game Details</span>
-------------------------

<span>Game details presents on the left the menu of game components and on the right the page of selected component.</span>

### <span>Game Concepts</span>

<span>As default, when you open game details, concepts page is selected. The page  presents a tab menu of existing concept types (point and badge collection). Navigating the tabs you can see the list of concept types created, create a new one or delete it.</span>

<span></span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 377.33px;">![screen3.png](images/image08.png)</span>

<span></span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 322.67px;">![screen4.png](images/image06.png)</span>

<span></span>

### <span>Game Actions</span>

<span>Actions page show the list of actions bound to the game with the possibility to create a new action or delete it.</span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 308.00px;">![screen5.png](images/image07.png)</span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 292.00px;">![screen6.png](images/image09.png)</span>

<span></span>

### <span>Game Rules</span>

<span>Rules page presents the list of rules created. You have the possibility to insert a new rule, edit or delete it.</span>

<span></span>

<span>A rule can have a name (if you not insert it, the system will create automatically one) and a mandatory content. System will provide a syntax validation before insert it, it will show a list of occurred errors.</span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 390.67px;">![screen7.png](images/image01.png)</span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 396.00px;">![screen8.png](images/image02.png)</span>

<span></span>

### <span>Game Tasks</span>

<span>Task page presents the list of active tasks with buttons to create a new task, edit or delete it.</span>

<span>Actually you can create only task of classification.</span>

<span></span>

<span>Classification task has following fields:</span>

<span></span>

-   <span class="c11">Name</span><span>: name of the task</span>
-   <span class="c11">Cron expression</span><span>: task schedule is represent by a linux cron expression (some examples here </span><span class="c0">[http://www.quartz-scheduler.org/documentation/quartz-1.x/tutorials/crontrigger](http://www.google.com/url?q=http%3A%2F%2Fwww.quartz-scheduler.org%2Fdocumentation%2Fquartz-1.x%2Ftutorials%2Fcrontrigger&sa=D&sntz=1&usg=AFQjCNGYD61GoWSMBfO9qKO6LH4TwFifFg)</span><span> )</span>
-   <span class="c11">Number elements in classification</span><span>: how many positions there are in your podium</span>
-   <span class="c11">Point concept name</span><span>: point concept on which task will calculate the podium</span>
-   <span class="c11">Classification name</span><span>: name of the classification.</span>

<span></span>

<span class="c11">ATTENTION: if you decide to use one or more classification task instances remember to add to the game an action called ‘</span><span class="c11 c22">classification</span><span class="c11">’. Otherwise task rules will never be applied. </span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 332.00px;">![screen9.png](images/image04.png)</span>

<span></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 376.00px;">![screen10.png](images/image00.png)</span>

<span></span>

------------------------------------------------------------------------

<span>Tutorial</span>
=====================

<span></span>

<span>This section explores in detail our demo-game, which is packaged with the engine. Visit the administration web console to have a look to following explanations. </span>

<span></span>

<span>Mobility Game</span>
--------------------------

<span>The game target the mobility domain, where the objective is to incentivate the users of the mobility information application on planning the trips with the app focusing on the promoted transport means and modalities.</span>

### <span>Game Concepts</span>

<span>The game defined three point concepts </span>

-   <span class="c11">green leaves</span><span>, corresponding to the “green” movements in the city</span>
-   <span class="c11">health</span><span>, corresponding to healthier transport means (bike, walk) </span>
-   <span class="c11">p+r </span><span>(park-and-ride, where the external parkings and bike sharing is promoted. </span>

<span>Also, four badge collections concepts (</span><span class="c11">green leaves</span><span>,</span><span class="c11"> health</span><span>,</span><span class="c11"> p+r</span><span>,</span><span class="c11"> special</span><span>) are introduced.The collections will be used to collect badges earned on the three point types plus a special one to collect special badges.</span>

### <span>Game Actions</span>

<span>Moreover game has two actions: </span><span class="c11">save\_itinerary</span><span> (external) and </span><span class="c11">classification</span><span> (internal action to define some classification tasks).</span>

### <span>Game Rules</span>

<span>A set of rules is specified to control the different type of points and to trigger badges and classifiations. For example, the following rule is used to state that the user will gain a “10-green-point” badge when he gains first 10 green points:</span>

<span></span>

<span>More specifically, this rule is executed when player has collected more than 10 points of type green leaves and he hasn’t yet earned the badge 10-point-green. Other two lines in condition part are used only to bound values in variables. When condition is satisfied a log message will be written, the badge 10-point-green is inserted in relative badge collections, a notification will be sent to the system to inform that user has gained a new badge, and the badge collection object will be updated.</span>

<span></span>

<span class="c4">rule "10 point green badge"</span>

<span class="c4">    salience -1000</span>

<span class="c4">when</span>

<span class="c4">        PointConcept(name == 'green leaves', score \>= 10.0)</span>

<span class="c4">        $bc : BadgeCollectionConcept(name == "green leaves", badgeEarned not contains '10-point-green')</span>

<span class="c4">        Game( $gameId: id)</span>

<span class="c4">        Player( $playerId : id)</span>

<span class="c4">then</span>

<span class="c4">    log("apply \\'10-point-green badge\\'");</span>

<span class="c4">    $bc.getBadgeEarned().add('10-point-green');</span>

<span class="c4">    insert( new BadgeNotification($gameId,$playerId,'10-point-green'));</span>

<span class="c4">    update( $bc );</span>

<span class="c4">end</span>

<span></span>

### <span>Game Classification Tasks</span>

<span>Our demo game defined six classification tasks. These tasks are used to calculated the week classifications on green leaves, health and p+r points and the final classifications.</span>

<span>In particular a week classification, green leaves for example, rewards the player with better score on green leaves points of the week. The same thing is done for health and p+r points.</span>

<span>A final classification rewards the better 3 players on single point type.</span>

<span></span>

<span>Game Execution </span>
----------------------------

<span>To simulate the game execution, the engine REST API may be exploited. The API defines the methods for triggering user action, reading the user state, and reading the user notifications. Detailed explanation of the engine REST API interface is </span><span class="c0">[here](#h.tkyzddjbhszc)</span><span>. </span>

<span></span>

<span class="c11">NOTE</span><span>: to access all the API methods the game ID parameter should be provided. Game ID is generated by the platform and is shown in the game “card” in the console. Use that value to perform the requests.</span>

<span></span>

<span class="c11">NOTE</span><span>: all the API methods defined below are relative to the engine endpoint. In case of the local installation, the  </span><span class="c0">[http://localhost:8080](http://www.google.com/url?q=http%3A%2F%2Flocalhost%3A8080&sa=D&sntz=1&usg=AFQjCNHe-wK21qitFTuLNvLF8GFyaOoS3w)</span><span class="c4"> </span><span>should be used. When the SaaS version is used, the following endpoint is due: </span><span class="c0">[https://dev.smartcommunitylab.it/gamification](https://www.google.com/url?q=https%3A%2F%2Fdev.smartcommunitylab.it%2Fgamification&sa=D&sntz=1&usg=AFQjCNEZSpXrMqe_Ym88AvU0D-YP38RX7Q)</span><span>.</span>

### <span>Initial State</span>

<span>Initially, the user state is empty. To read the user state the following request may be performed (here and later we will use the value “1” to represent the user ID):</span>

<span></span>

<span class="c4">GET</span><span class="c4"> /gengine</span><span class="c4">/state/\<gameId\>/1</span>

<span class="c4"></span>

<span class="c4">{  </span>

<span class="c4">   "playerId":"1",</span>

<span class="c4">   "gameId":"\<gameId\>",</span>

<span class="c4">   "state":{  </span>

<span class="c4">      "BadgeCollectionConcept":[  </span>

<span class="c4">         {  "name":"p+r","badgeEarned":[] },</span>

<span class="c4">         {  "name":"green leaves", "badgeEarned":[]},</span>

<span class="c4">         {  "name":"special", "badgeEarned":[] },</span>

<span class="c4">         {  "name":"health", "badgeEarned":[] }</span>

<span class="c4">      ],</span>

<span class="c4">      "PointConcept":[  </span>

<span class="c4">         {  "name":"p+r", "score":0.0 },</span>

<span class="c4">         {  "name":"health", "score":0.0 },</span>

<span class="c4">         {  "name":"green leaves", "score":0.0 }</span>

<span class="c4">      ]</span>

<span class="c4">   }</span>

<span class="c4">}</span>

<span></span>

### <span>Triggering User Action</span>

<span>In order to reflect the user activities (i.e., planning and performing the trips), the corresponding actions should be triggered. For example, to reflect the fact that the user has performed a trip of 1 km in b</span><span>i</span><span>c</span><span>y</span><span>cle: </span>

<span></span>

<span class="c4">POST </span><span class="c4">/gengine/execute</span>

<span class="c4">{</span>

<span class="c4">    "gameId": "\<gameId\>",</span>

<span class="c4">    "userId": "1",</span>

<span class="c4">    "actionId": "save\_itinerary",</span>

<span class="c4">    "data": {</span>

<span class="c4">        "bikeDistance": 1.0</span>

<span class="c4">    }</span>

<span class="c4">}</span>

<span></span>

<span>In the JSON request body we can see the fields used during a engine execution call:</span>

-   <span>gameId identifies the game</span>
-   <span>actionId activates a set of game rules</span>
-   <span>userId identifies the player target of execution</span>
-   <span>data is the set of data about user on which execute the action</span>

<span></span>

<span>Calling the player state again, we will see</span>

<span></span>

<span class="c4">  </span>

<span class="c4">   "playerId":"1",</span>

<span class="c4">   "gameId":"\<gameId\>",</span>

<span class="c4">   "state":{  </span>

<span class="c4">      "BadgeCollectionConcept":[  </span>

<span class="c4">         {  "name":"p+r","badgeEarned":[] },</span>

<span class="c4">         {  "name":"green leaves", "badgeEarned":[]},</span>

<span class="c4">         {  "name":"special", "badgeEarned":["</span><span class="c4 c11">zero-impact</span><span class="c4">"] },</span>

<span class="c4">         {  "name":"health", "badgeEarned":[] }</span>

<span class="c4">      ],</span>

<span class="c4">      "PointConcept":[  </span>

<span class="c4">         {  "name":"p+r", "score":0.0 },</span>

<span class="c4">         {  "name":"health", "score":</span><span class="c4 c11">3.0</span><span class="c4"> },</span>

<span class="c4">         {  "name":"green leaves", "score":</span><span class="c4 c11">5.0</span><span class="c4"> }</span>

<span class="c4">      ]</span>

<span class="c4">   }</span>

<span class="c4">}</span>

<span></span>

<span>So player 1 gained 5 green leaves points, 3 health points and “zero-impact” badge in special badge collection.</span>

<span></span>

<span>How did he gain these points ? Let’s analyze an extract of </span><span class="c22">greenPoints</span><span>, </span><span class="c22">constants</span><span>, </span><span class="c22">healthPoints</span><span> and </span><span class="c22">specialBadges</span><span> rules, that are the rules involved in this.</span>

<span></span>

<span></span>

<span class="c4">rule "update green points"</span>

<span class="c4">when</span>

<span class="c4">        InputData( </span><span class="c4 c11">$bike : data["bikeDistance"]</span><span class="c4">, $walk : data["walkDistance"], $bus : data["busDistance"],$train : data["trainDistance"])</span>

<span class="c4">        $pc : PointConcept(name == "green leaves")</span>

<span class="c4">then</span>

<span class="c4">    log("apply \\'update green points\\'");</span>

<span class="c4">    Double bike = $bike != null ? (Double) $bike : 0;</span>

<span class="c4">    Double walk = $walk != null ? (Double) $walk : 0;</span>

<span class="c4">    Double bus = $bus != null ? (Double) $bus : 0;</span>

<span class="c4">    Double train = $train != null ? (Double) $train : 0;</span>

<span class="c4"></span>

<span class="c4">    </span><span class="c4 c11">Long dist1 = Math.round(bike + walk);</span>

<span class="c4">    Long dist2 = Math.round(bus + train);</span>

<span class="c4">    </span>

<span class="c4">    $pc.setScore(</span><span class="c4 c11">$pc.getScore() + green\_walk\_bike\_points \* dist1</span><span class="c4"> +</span>

<span class="c4">                 green\_bus\_train\_points \* dist2);</span>

<span class="c4">    </span><span class="c4 c11">update</span><span class="c4">($pc);</span>

<span class="c4">end</span>

<span></span>

<span>In greenPoints rule when a data </span><span class="c22">bikeDistance</span><span> is found, green score of player 1 is incremented of green\_walk\_bike\_points \* distance points (green\_walk\_bike\_points is a constant and its value is in rule </span><span class="c22">constants</span><span>).</span>

<span></span>

<span class="c4">\# GREEN BONUS</span>

<span class="c4">green\_walk\_bike\_points=5</span>

<span class="c4"></span>

<span>So for 1 kilometer in bicycle player 1 gained 5 points.</span>

<span></span>

<span>The same thing happened for health points assignment.</span>

<span></span>

<span class="c4">rule "update health points"</span>

<span class="c4">when</span>

<span class="c4">        InputData( </span><span class="c4 c11">$bike : data["bikeDistance"]</span><span class="c4">, $walk : data["walkDistance"])</span>

<span class="c4">        $pc : PointConcept(name == "health")</span>

<span class="c4">then</span>

<span class="c4">    log("apply \\'update health points\\'");</span>

<span class="c4">    Double bike = $bike != null ? (Double) $bike : 0;</span>

<span class="c4">    Double walk = $walk != null ? (Double) $walk : 0;</span>

<span class="c4"></span>

<span class="c4">    Long dist1 = Math.round(walk);</span>

<span class="c4">    </span><span class="c4 c11">Long dist2 = Math.round(bike);</span>

<span class="c4">    </span>

<span class="c4">        $pc.setScore($pc.getScore() + health\_walk\_points \* dist1 +</span><span class="c4 c11"> </span>

<span class="c4 c11">                    health\_bike\_points \* dist2</span><span class="c4">);</span>

<span class="c4">        update($pc);</span>

<span class="c4">end</span>

<span></span>

<span class="c4">\# HEALTH BONUS</span>

<span class="c4">health\_walk\_points=10</span>

<span class="c4">health\_bike\_points=3</span>

<span></span>

<span></span>

<span>Let’s see how zero-impact badge is assigned in </span><span class="c22">specialBadges</span><span> rules</span>

<span></span>

<span class="c4">rule "zero impact badge"</span>

<span class="c4">    salience -1000</span>

<span class="c4">when</span>

<span class="c4">           InputData((data['walkDistance'] != null || </span><span class="c4">data['bikeDistance'] != null</span><span class="c4">) </span>

<span class="c4">      && ((data['busDistance'] == null || data['busDistance'] == 0) </span>

<span class="c4">      &&  (data['carDistance'] == null || data['carDistance'] == 0)))</span>

<span class="c4">      </span>

<span class="c4">     $bc : BadgeCollectionConcept(name == "special", </span>

<span class="c4">                                  badgeEarned not contains 'zero-impact')</span>

<span class="c4">     Game( $gameId: id)</span>

<span class="c4">     Player( $playerId : id)</span>

<span class="c4">then</span>

<span class="c4">    log("apply \\'zero-impact badge\\'");</span>

<span class="c4">    </span><span class="c4 c11">$bc.getBadgeEarned().add('zero-impact');</span>

<span class="c4">    update( $bc );</span>

<span class="c4">  </span><span class="c4 c11">  insert( new BadgeNotification($gameId,$playerId,'zero-impact'));</span>

<span class="c4">end</span>

<span></span>

<span>The bold lines are the most interesting: the first added badge to player 1 special badges, the second one send a notification in the system. </span>

<span></span>

<span>To see the notification, the notification REST API may be used. For example:</span>

<span></span>

<span class="c4">GET /gengine/notification/\<gameId\>/1</span>

<span></span>

<span class="c4">[</span>

<span class="c4">   {</span>

<span class="c4">"gameId":"demo-game",</span>

<span class="c4">"playerId":"1",</span>

<span class="c4">"timestamp":1427804153766,</span>

<span class="c4">"badge":"zero-impact"</span>

<span class="c4">   }</span>

<span class="c4">]</span>

------------------------------------------------------------------------

<span>REST API engine</span>
============================

<span>Execute an action</span>
------------------------------

<span></span>

[](#)[](#)

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/gengine/execute</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">{“gameId&quot;: “demo-game”, userId&quot;:&quot;1&quot;,&quot;actionId&quot;:&quot;save_itinerary&quot;, &quot;data&quot;:{&quot;bikeDistance&quot;:1.0}}</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">curl -i -X POST -H &quot;Content-Type: application/json&quot; -d &quot;{\“gameId\&quot;: \“demo-game\”,\&quot;userId\&quot;:\&quot;1\&quot;,\&quot;actionId\&quot;:\&quot;save_itinerary\&quot;, \&quot;data\&quot;:{\&quot;bikeDistance\&quot;:1.0}}&quot; http://localhost:8080/gengine/execute</span></p>
<p><span class="c5"><br />HTTP/1.1 200 OK</span></p>
<p><span class="c5">Content-Length: 0</span></p>
<p><span class="c5">Server: Jetty(8.1.15.v20140411)</span></p></td>
</tr>
</tbody>
</table>

<span></span>

<span>Read player state</span>
------------------------------

<span></span>

<span></span>

[](#)[](#)

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">GET</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/gengine/state/{gameId}/{playerId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response sample</span></p></td>
<td align="left"><p><span class="c5">{&quot;playerId&quot;:&quot;1&quot;,&quot;gameId&quot;:&quot;demo-game&quot;,&quot;state&quot;:[{&quot;id&quot;:null,&quot;name&quot;:&quot;special&quot;,&quot;badgeEarned&quot;:[&quot;zero-impact&quot;]},{&quot;id&quot;:null,&quot;name&quot;:&quot;green leaves&quot;,&quot;score&quot;:5.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;p+r&quot;,&quot;score&quot;:0.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;green leaves&quot;,&quot;badgeEarned&quot;:[]},{&quot;id&quot;:null,&quot;name&quot;:&quot;health&quot;,&quot;score&quot;:3.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;p+r&quot;,&quot;badgeEarned&quot;:[]},{&quot;id&quot;:null,&quot;name&quot;:&quot;health&quot;,&quot;badgeEarned&quot;:[]}]}</span></p>
<p><span class="c5"></span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">curl -i -X GET http://localhost:8080/gengine/state/demo-game/1</span></p>
<p><span class="c5">HTTP/1.1 200 OK</span></p>
<p><span class="c5">Content-Type: application/json;charset=UTF-8</span></p>
<p><span class="c5">Transfer-Encoding: chunked</span></p>
<p><span class="c5">Server: Jetty(8.1.15.v20140411)</span></p>
<p><span class="c5"></span></p>
<p><span class="c5">{&quot;playerId&quot;:&quot;1&quot;,&quot;gameId&quot;:&quot;demo-game&quot;,&quot;state&quot;:[{&quot;id&quot;:null,&quot;name&quot;:&quot;green leaves&quot;,&quot;badgeEarned&quot;:[]},{&quot;id&quot;:null,&quot;name&quot;:&quot;green leaves&quot;,&quot;score&quot;:5.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;special&quot;,&quot;badgeEarned&quot;:[&quot;zero-impact&quot;]},{&quot;id&quot;:null,&quot;name&quot;:&quot;p+r&quot;,&quot;score&quot;:0.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;health&quot;,&quot;score&quot;:3.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;health&quot;,&quot;badgeEarned&quot;:[]},{&quot;id&quot;:null,&quot;name&quot;:&quot;p+r&quot;,&quot;badgeEarned&quot;:[]}]}</span></p></td>
</tr>
</tbody>
</table>

<span></span>

<span>Read all player state in game</span>
------------------------------------------

<span></span>

<span></span>

[](#)[](#)

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">GET</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span class="c5">/gengine/state/{gameId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response sample</span></p></td>
<td align="left"><p><span class="c5">[{&quot;playerId&quot;:&quot;1&quot;,&quot;gameId&quot;:&quot;demo-game&quot;,&quot;state&quot;:[{&quot;id&quot;:null,&quot;name&quot;:&quot;special&quot;,&quot;badgeEarned&quot;:[&quot;zero-impact&quot;]},{&quot;id&quot;:null,&quot;name&quot;:&quot;green leaves&quot;,&quot;score&quot;:5.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;p+r&quot;,&quot;score&quot;:0.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;green leaves&quot;,&quot;badgeEarned&quot;:[]},{&quot;id&quot;:null,&quot;name&quot;:&quot;health&quot;,&quot;score&quot;:3.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;p+r&quot;,&quot;badgeEarned&quot;:[]},{&quot;id&quot;:null,&quot;name&quot;:&quot;health&quot;,&quot;badgeEarned&quot;:[]}]}]</span></p>
<p><span class="c5"></span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">curl -i -X GET http://localhost:8080/gengine/state/demo-game</span></p>
<p><span class="c5">HTTP/1.1 200 OK</span></p>
<p><span class="c5">Content-Type: application/json;charset=UTF-8</span></p>
<p><span class="c5">Transfer-Encoding: chunked</span></p>
<p><span class="c5">Server: Jetty(8.1.15.v20140411)</span></p>
<p><span class="c5"></span></p>
<p><span class="c5">[{&quot;playerId&quot;:&quot;1&quot;,&quot;gameId&quot;:&quot;demo-game&quot;,&quot;state&quot;:[{&quot;id&quot;:null,&quot;name&quot;:&quot;green leaves&quot;,&quot;badgeEarned&quot;:[]},{&quot;id&quot;:null,&quot;name&quot;:&quot;green leaves&quot;,&quot;score&quot;:5.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;special&quot;,&quot;badgeEarned&quot;:[&quot;zero-impact&quot;]},{&quot;id&quot;:null,&quot;name&quot;:&quot;p+r&quot;,&quot;score&quot;:0.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;health&quot;,&quot;score&quot;:3.0},{&quot;id&quot;:null,&quot;name&quot;:&quot;health&quot;,&quot;badgeEarned&quot;:[]},{&quot;id&quot;:null,&quot;name&quot;:&quot;p+r&quot;,&quot;badgeEarned&quot;:[]}]}]</span></p></td>
</tr>
</tbody>
</table>

<span></span>

<span>Read notifications about a player</span>
----------------------------------------------

<span></span>

[](#)[](#)

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">GET</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/gengine/notification/{gameId}/{playerId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">timestamp: used to retrieve notifications newer than it</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response sample</span></p></td>
<td align="left"><p><span class="c5">[{&quot;gameId&quot;:&quot;demo-game&quot;,&quot;playerId&quot;:&quot;1&quot;,&quot;timestamp&quot;:1427804153766,&quot;badge&quot;:&quot;zero-impact&quot;}]</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">curl -i -X GET http://localhost:8080/gengine/state/demo-game</span></p>
<p><span class="c5">HTTP/1.1 200 OK</span></p>
<p><span class="c5">Content-Type: application/json;charset=UTF-8</span></p>
<p><span class="c5">Transfer-Encoding: chunked</span></p>
<p><span class="c5">Server: Jetty(8.1.15.v20140411)</span></p>
<p><span class="c5"></span></p>
<p><span class="c5">[{&quot;gameId&quot;:&quot;demo-game&quot;,&quot;playerId&quot;:&quot;1&quot;,&quot;timestamp&quot;:1427804153766,&quot;badge&quot;:&quot;zero-impact&quot;}]</span></p></td>
</tr>
</tbody>
</table>

<span></span>

<span></span>

<span>Read notifications of a game</span>
-----------------------------------------

<span></span>

<span></span>

[](#)[](#)

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">GET</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/gengine/notification/{gameId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">timestamp: used to retrieve notifications newer than it</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response sample</span></p></td>
<td align="left"><p><span class="c5">[{&quot;gameId&quot;:&quot;demo-game&quot;,&quot;playerId&quot;:&quot;1&quot;,&quot;timestamp&quot;:1427804153766,&quot;badge&quot;:&quot;zero-impact&quot;}]</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">curl -i -X GET http://localhost:8080/gengine/notification/demo-game</span></p>
<p><span class="c5">HTTP/1.1 200 OK</span></p>
<p><span class="c5">Content-Type: application/json;charset=UTF-8</span></p>
<p><span class="c5">Transfer-Encoding: chunked</span></p>
<p><span class="c5">Server: Jetty(8.1.15.v20140411)</span></p>
<p><span class="c5"></span></p>
<p><span class="c5">[{&quot;gameId&quot;:&quot;demo-game&quot;,&quot;playerId&quot;:&quot;1&quot;,&quot;timestamp&quot;:1427804153766,&quot;badge&quot;:&quot;zero-impact&quot;}]</span></p></td>
</tr>
</tbody>
</table>

<span></span>

<span></span>

------------------------------------------------------------------------

<span>Advances options</span>
=============================

<span>The gamification engine configuration can be modified using the following properties that one can pass to the engine run command arguments:</span>

<span></span>

[](#)[](#)

<table>
<colgroup>
<col width="33%" />
<col width="33%" />
<col width="33%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c21 c11">name</span></p></td>
<td align="left"><p><span class="c21 c11">default value</span></p></td>
<td align="left"><p><span class="c11 c21">description</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">--server.port</span></p></td>
<td align="left"><p><span class="c5">8080</span></p></td>
<td align="left"><p><span class="c5">HTTP server listening port</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">--spring.profiles.active</span></p></td>
<td align="left"><p><span class="c5">no-sec</span></p></td>
<td align="left"><p><span class="c5">the flag activates basic HTTP authentication on web console and engine REST API.</span></p>
<p><span>Use value </span><span class="c11">sec</span><span class="c5"> to activate security</span></p>
<p><span class="c5">default user</span></p>
<p><span>name: </span><span class="c21 c11">sco_master</span></p>
<p><span>password: </span><span class="c21 c11">GenGine.ADMIN</span></p>
<p><span class="c5"></span></p>
<p><span class="c5">Users can be added and modifying</span></p>
<p><span class="c5">game-engine.web/src/main/resources/users.yml</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">--mongo.host</span></p></td>
<td align="left"><p><span class="c5">localhost</span></p></td>
<td align="left"><p><span class="c5">mongodb host</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">--mongo.port</span></p></td>
<td align="left"><p><span class="c5">27017</span></p></td>
<td align="left"><p><span class="c5">mongodb port</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">--mongo.dbname</span></p></td>
<td align="left"><p><span class="c5">gamification</span></p></td>
<td align="left"><p><span class="c5">mongodb database name</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">--task.persistence.activate</span></p></td>
<td align="left"><p><span class="c5">true</span></p></td>
<td align="left"><p><span class="c5">this flag activates the persistence of game task state in mongodb to permit task restore if server crashes [useful in production mode]</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">--org.quartz.jobStore.addresses</span></p></td>
<td align="left"><p><span class="c5">localhost</span></p></td>
<td align="left"><p><span class="c5">mongodb host for task persistence database</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">--org.quartz.jobStore.dbName</span></p></td>
<td align="left"><p><span class="c5">gamification_task_store</span></p></td>
<td align="left"><p><span class="c5">mongodb db name for task persistence database</span></p></td>
</tr>
</tbody>
</table>

<span></span>

<span></span>

<span></span>

<span></span>
