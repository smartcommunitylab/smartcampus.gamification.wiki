<span>Game model</span>
=======================

<span></span>

<span>Each game model defined with the gamification engine consists of a set of elements, such as game </span><span class="c22">actions</span><span>, game </span><span class="c22">concepts</span><span>, </span><span class="c22">rules</span><span>, and </span><span class="c22">tasks</span><span>. During the game execution, the game </span><span class="c22">state</span><span> is being populated and maintained. The game state is represented with the state of its individual players, namely</span><span> </span><span class="c22">user state</span><span>, such as current user points, badges earned, etc.</span>

<span>Game</span>
-----------------

<span>The game is a container of other element and is defined with the following set of attributes:</span>

-   <span class="c11">id</span><span>: automatically assigned from system. It uniquely identifies the game within the engine instance. The game ID is important for relating the actions to the game state during the execution.</span>
-   <span class="c11">name</span><span>: the game name.</span>
-   <span class="c11">owner</span><span>: the user owner of the game. This is the ID of the game manager, and is relevant for the multitenant execution environment. </span>
-   <span class="c11">game model</span><span>: the set of concept instances used by this specific game (different types of points, badges, rules, classifications, etc).</span>

<span>Game Action</span>
------------------------

<span>The game actions represent the game-specific events that triggers changes in the game state. The game actions may be</span><span> </span><span class="c22">external</span><span> and </span><span class="c22">internal</span><span>. The external actions correspond to the user actions (when triggered, e.g., through a mobile app), while the internal ones correspond to the system triggers (e.g., timers to recalculate periodic user classifications). Each action may carry some data with it.</span>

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