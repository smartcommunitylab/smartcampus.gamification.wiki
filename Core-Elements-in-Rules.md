This section explains the main objects and functions that can be used defining a rule.

# Objects
## Game
Game object contains information about the game involved in the execution.

Commonly it's used in rule condition part to get `gameId` value and use it in action part of rule.
### Fields
 * **id**: id of the game

### Usage

```
rule "sample rule"
when
    Game( $gameId: id)
then
	log("This is game " + $gameId);
end
```

## Player
Player object contains information about player involved in the execution.

Commonly it's used in rule condition part to get `playerId` value and use it in action part of rule.

### Fields
* **id**: id of the player

### Usage

```
rule "sample rule"
when
    Player( $playerId: id)
then
	log("Execution on player " + $playerId);
end
```

##Action

Action object contains the action trigger of the execution.

Commonly it's used in rule condition part to:
* get `actionId` that caused the game execution ( `Action( $actionId: id)` )
* trigger specific rules ( `Action(id == 'init-data')` )

### Fields
* id: action id

### Usage

```
rule "init customData"
when
    Action( $actionId: id == 'init-data')
    $cd : CustomData(this["counter"] == null)
then
	$cd.put("counter",1000);	
	log("Action: " + $actionId);
end
```
InputData
PointConcept
BadgeCollectionConcept


Classification

CustomData


Functions

log
insert
update