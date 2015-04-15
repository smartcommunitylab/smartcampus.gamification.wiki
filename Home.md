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

------------------------------------------------------------------------



------------------------------------------------------------------------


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
