The Gamification engine Web console is based upon React-Admin UI framework, where the games may be configured.

When run locally, the web console is accessible through the following link


[http://localhost:3000/#game/](http://localhost:3000/#/game)

## Games

Console homepage shows the list of your games.

You can:

* create a new game by clicking on “_Add new game_” button.
* export existing games by clicking "_Export_" button.
* view game details clicking on 'Manage' button.
* search from list of game by name.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-1-2023.jpg)

You can create a new game uploading the json file:

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-2-2023.jpg)

You can export the existing games to json file.

Cliking onf "_Manage_" button will this will open the landing page of game configuration.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-3-2023.jpg)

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



![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-6-2020.jpg)

### Game Rules

Rules page presents the list of game rules. You have the possibility to insert a new rule, edit or delete it.
A rule have a name and the content. System will provide a syntax validation before insert it, it will show a list of occurred errors.


![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-7-2020.jpg)

### Levels 

It's possible to define multiple levels for a game.
A level is calculated on a PointConcept and it contains a set of thresholds.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-8-2020.jpg)


When a player reach a level threshold can be reward with some inventory items.
These items can be configured accessing the advanced settings.

It's possible to define:
* choices: it's the number of inventory items a player can activate,
* available models: a set of inactive items gained by the player, 
* active models: a player can be reward with a set of immediately active items.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-9-2020.jpg)


### Leaderboards

Leaderboards page presents the list of active leaderboards for the game.
It is possible to create, delete or edit a leaderboard.
There are two types of leaderboards:
* incremental,
* general.


#### Incremental Leaderboard

An incremental leaderboard is bound to a period defined for a PointConcept.
The definition of the period regulates the trigger and content of these leaderboard.

Leaderboard fields:
* Name: name of the task,
* Point concept name: the score used to calculate the leaderboard,
* Period name: period used to define the temporal leaderboard duration,
* Number elements in classification: how many positions in your podium are rewarded though event rule trigger,
* Classification name: event name to trigger a particular rule.
* Delay: delay the trigger of a leaderboard (optional).

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-10-2020.jpg)

#### General Leaderboard

A general leaderboard is calculated on the total score of a PointConcept.

Leaderboard fields:
* Name: name of the task,
* Point concept name: the score used to calculate the leaderboard,
* Cron expression: task schedule is represent by a linux cron expression (some examples here [http://www.quartz-scheduler.org/documentation/quartz-1.x/tutorials/crontrigger](http://www.quartz-scheduler.org/documentation/quartz-1.x/tutorials/crontrigger))
* Number elements in classification: how many positions in your podium are rewarded though event rule trigger,
* Classification name: event name to trigger a particular rule.
* Delay: delay the trigger of a leaderboard (optional).

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-11-2020.jpg)

## Game Monitor

Game monitor is accessible from the game box in the console homepage.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-screen12.png)

Game monitor presents the list of the all players in the game and the possibility to filter the list by playerId.

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-12-2020.jpg)

It's presented the complete state for every player:
* PointConcept with relative total scores and scores of defined periods,
* gained badges,
* levels,
* inventory,
* challenges (single and group) assigned to the player,
* game custom data.



![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-13-2020.jpg)

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-14-2020.jpg)

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-15-2020.jpg)

![](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/documentation/wiki/images/console-16-2020.jpg)