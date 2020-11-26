An engine task is a scheduled job used by the system to complete an activity.
Currently gamification engine provides these tasks:
* Game statistics: this task runs every night at 2 AM as default and it procuced a set of statistics on the game `PointConcept`s. It's possible to configure which `PointConcept`s are involved in these statistics from the game definition.
* Challenge failure: this daily task runs at 4 AM as default and it checks if expired challenges of a player should be marked as failed.
* Job destroyer: this task  runs every night at 0 AM as default and it destroys the leaderboard tasks for the games marked as expired.
* Check performance group challenge: this task runs every night at 1 AM and it checks the state of the active best performance challenges.
  The goal of the task is to validate the state of expired instances of these type of challenges, so to proclaim the winner and to trigger for the reward.

The schedule configurations of these tasks are available from [game-engine.core/src/main/resources/engine.core.properties](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/game-engine.core/src/main/resources/engine.core.properties).

```
#
# ENGINE TASK SCHEDULES
#

schedule.task.job-destroyer=${SCHEDULE_TASK_JOB_DESTROYER:0 0 0 * * *}
schedule.task.check-performance-group-challenge=${SCHEDULE_TASK_CHECK_PERFORMANCE_GROUP_CHALLENGE:0 0 1 * * *}
schedule.task.challenge-failure=${SCHEDULE_TASK_CHALLENGE_FAILURE:0 0 4 * * *}
schedule.task.game-stats=${SCHEDULE_TASK_GAME_STATS:0 0 2 * * *}
```