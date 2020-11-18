The Gamification Engine is equipped with a Web console, where the games may be configured.

When run locally, the web console is accessible through the following link


[http://localhost:8010/gamification/consoleweb/](http://localhost:8010/gamification/consoleweb/)

## Games

Console homepage shows the list of your games.

You can:
* delete a game clicking the X button (after confirmation, as every delete operation in the console), 
* view game details clicking on game name,
* create a new game clicking “_Add new game_” button.
* monitoring the game


![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-1-2020.jpg)

You can create a new game inserting the name and eventually configure some settings:
* an expiration date for the game.
* if game accepts hidden challenge, it is possible to configure a date to disclosure them.


![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-2-2020.jpg)

## Game Details

### Game Concepts

As default, when you open game details, concepts page is selected. The page  presents a tab menu of existing concept types (point, badge collection and challenge models). Navigating the tabs you can see the list of concept types created, create a new one or delete it.

#### PointConcept
You can configure periods for `PointConcept`.
A period has:
* a label to identificate it,
* a start date (optional),
* an end date (optional), 
* a duration (in days),
* a capacity: how many period instances should be stored (optional).

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-3-2020.jpg)

#### BadgeCollectionConcept

A `BadgeCollection` is a container for a category of badges.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-4-2020.jpg)

#### Challenge Model

A `ChallengeModel` represents a template for a challenge type.
For every model it's possible to configure:
* the name of the model
* a list of fields that define the challenge.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-5-2020.jpg)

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