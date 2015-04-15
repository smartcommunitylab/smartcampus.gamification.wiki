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
<p><span>Use value </span><span class="c11">sec</span><span class="c5"> to activate security</span></p>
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