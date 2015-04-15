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