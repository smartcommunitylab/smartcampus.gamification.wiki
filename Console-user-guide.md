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

<span>You can delete a game clicking the X button (after confirmation, as every delete operation in the console), view game details clicking on game name or create a new game clicking “</span><span class="c22">Add new game</span><span>”</span><span> button.</span>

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

<span>As default, when you open game details, concepts page is selected. The page  presents a tab menu of existing concept types (point and badge collection). Navigating the tabs you can see the list of concept types created, create a new one or delete it.</span>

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
-   <span class="c11">Cron expression</span><span>: task schedule is represent by a linux cron expression (some examples here </span><span class="c0">[http://www.quartz-scheduler.org/documentation/quartz-1.x/tutorials/crontrigger](http://www.google.com/url?q=http%3A%2F%2Fwww.quartz-scheduler.org%2Fdocumentation%2Fquartz-1.x%2Ftutorials%2Fcrontrigger&sa=D&sntz=1&usg=AFQjCNGYD61GoWSMBfO9qKO6LH4TwFifFg)</span><span> )</span>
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

