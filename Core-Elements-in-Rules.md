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

PointConcept describes the types of score you defined for the game.
They are created during game definition and then used in rules.

### Fields
* **name**:
* **score**:
* **id**:

### Usage

## BadgeCollectionConcept
BadgeCollectionConcept describes a container of badge created for the game.
They are created during game definition and then used in rules.

### Fields
* **name**:
* **badgeEarned**:
* **id**:

### Usage


## Classification

### Fields


### Usage

## CustomData

### Fields


### Usage


# Functions

log
insert
update