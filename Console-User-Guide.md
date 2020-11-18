The Gamification Engine is equipped with a Web console, where the games may be configured.

When run locally, the web console is accessible through the following link


[http://localhost:8010/gamification/consoleweb/](http://localhost:8010/gamification/consoleweb/)

## Games

in console homepage you can find the list of your games.

You can delete a game clicking the X button (after confirmation, as every delete operation in the console), view game details clicking on game name or create a new game clicking “_Add new game_” button.
Near delete button there is the game monitor button which move to monitoring page. See _Game Monitor_ section for details.


![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen1.png)

You can create a new game inserting the name and eventually an expiration date for it.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen2.png)

## Game Details

Game details presents on the left the menu of game components and on the right the page of selected component.

### Game Concepts

As default, when you open game details, concepts page is selected. The page  presents a tab menu of existing concept types (point and badge collection). Navigating the tabs you can see the list of concept types created, create a new one or delete it.



![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen3.png)


![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen4.png)

### Game Actions

Actions page show the list of actions bound to the game with the possibility to create a new action or delete it.



![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen5.png)



![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen6.png)

### Game Rules

Rules page presents the list of rules created. You have the possibility to insert a new rule, edit or delete it.
A rule can have a name (if you not insert it, the system will create automatically one) and a mandatory content. System will provide a syntax validation before insert it, it will show a list of occurred errors.


![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen7.png)


![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen8.png)

### Game Tasks

Task page presents the list of active tasks with buttons to create a new task, edit or delete it.

Actually you can create only task of classification.

Classification task has following fields:


*   **Name**: name of the task
*   **Cron expression**: task schedule is represent by a linux cron expression (some examples here [http://www.quartz-scheduler.org/documentation/quartz-1.x/tutorials/crontrigger](http://www.quartz-scheduler.org/documentation/quartz-1.x/tutorials/crontrigger))
*   **Number elements in classification**: how many positions there are in your podium
*   **Point concept name**: point concept on which task will calculate the podium
*   **Classification name**: name of the classification.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen9.png)


![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen10.png)

## Game Monitor

Game monitor presents the list of all game players. The page can be viewed from home page as shown below.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen12.png)

Every row presents player state data: total score and number of earned badges.
In player state details there is the every single score, and the complete list of badges reached.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen11.png)