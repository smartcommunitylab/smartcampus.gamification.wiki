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
* **id**: action id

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
## InputData

The object contains the map of parameters passed to execution.
InputData is an `HashMap` native Java object that has `String` keys and `Object` values.
It corresponds to `data` field of the JSON body of the execution request.

### Fields

Dynamic fields depending on parameters passed to execution.

### Usage

Sample of engine invocation

```
curl -i -X POST -H "Content-Type: application/json" -d "{\“gameId\": \“demo-game\”,\"userId\":\"1\",\"actionId\":\"save_itinerary\", \"data\":{\"bikeDistance\":1.0,\"bikeSharingMode\": true}}" http://localhost:8080/gengine/execute
```

Rule usage

```
rule "update green points"
when
    InputData( $bike : data["bikeDistance"], data["bikeSharingMode"] == true)
    $pc : PointConcept(name == "green leaves")
then
	Double bike = Math.round($bike != null ? (Double) $bike : 0);
	Integer greenBonus = 2;    
        $pc.setScore($pc.getScore() + greenBonus * bike);
        update($pc);
        log("You gained " + (greenBonus * bike) + "green points");
end

```

## PointConcept

PointConcept describes the types of scores defined for the game.
They are created during game definition and then used in rules.
PointConcept are persisted in player state.

### Fields
* **name**: name or type of the score.
* **score**: `Double` value representing the score gained by the player
* **id**: (optional) `String` representing id of PointConcept

### Usage

```
rule "green p+r bonus"
when
    InputData(data['p+r'] == true) 
    $pc : PointConcept(name == "green leaves")
then
	log("apply \'green p+r bonus\'");
	$pc.setScore($pc.getScore() + green_pr_bonus);
    update($pc);
end
```
## BadgeCollectionConcept
BadgeCollectionConcept describes a container of badge created for the game.
They are created during game definition and then used in rules.
BadgeCollectionConcept are persisted in player state.

### Fields
* **name**: name of badge collection
* **badgeEarned**: a list of String representing the badges earned in this container
* **id**: (optional) `String` representing container id

### Usage

```
rule "10 point green badge"
when
    PointConcept(name == 'green leaves', score >= 10.0)
    $bc : BadgeCollectionConcept(name == "green leaves", badgeEarned not contains '10-point-green')
    Game( $gameId: id)
    Player( $playerId : id)
then
	log("apply \'10-point-green badge\'");
	$bc.getBadgeEarned().add('10-point-green');
	update( $bc );
end
```
## Classification

### Fields


### Usage

## CustomData

### Fields


### Usage

## BadgeNotification
# Functions

log
insert
update