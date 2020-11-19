This section explains the main objects and functions that can be used defining a rule.

# Objects
## Game
Game object contains information about the game involved in the execution.

Commonly it's used in rule condition part to get `gameId` value and use it in action part of rule.
### Fields
 * **id**: `String` representing id of the game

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
* **id**: `String` representing id of the player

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
* **id**: `String` representing action id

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

Arbitrary fields depending on parameters passed to execution.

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
        Dobule newScore = $pc.getScore() + greenBonus * bike;    
        modify($pc) { setScore(newScore) }
        log("You gained " + (greenBonus * bike) + "green points");
end

```

## PointConcept

PointConcept describes a type of score defined for the game.
It's created during game definition and then used in rules.
PointConcept are persisted in player state.

### Fields
* **name**: `String` value representing name or type of the score.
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
        double newScore = $pc.getScore() + green_pr_bonus;
        modify($pc) { setScore(newScore) }
end
```
## BadgeCollectionConcept
BadgeCollectionConcept describes a container of badge created for the game.
They are created during game definition and then used in rules.
BadgeCollectionConcept are persisted in player state.

### Fields
* **name**: `String` representing name of badge collection
* **badgeEarned**: a list of `String` representing the badges earned in this container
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
Classification is an object inserted in engine working memory by a `ClassificationTask`.
Use it to trigger a rule that defines the action to execute when a classification is calculated by the task.

### Fields
* **name**: `String` representing the classification name
* **position**: `int` representing the position reached by the player in mentioned classification
* **scoreType**: `String` representing the type of score on which classification has been calculated (green leaves, health,...).

### Usage

```
rule "final classification gold badge green"
	salience -1000
when
	Classification( name == 'final classification green', position == 1)
    Game( $gameId: id)
    Player( $playerId : id)
    $bc : BadgeCollectionConcept(name == "green leaves", badgeEarned not contains 'gold-medal-green')
then
	log("apply \'gold-medal-green badge\'");
	$bc.getBadgeEarned().add('gold-medal-green');
	insert( new BadgeNotification($gameId,$playerId,'gold-medal-green'));
	update( $bc );
end
```
## CustomData
CustomData is an `Map<String,Object>`.
Commonly it is used in rule to store custom information relative to a player.
It is persisted in player state.

### Fields

Arbitrary fields.

### Usage

```
rule "init customData"
when
    Action( $actionId: id == 'init-data')
    $cd : CustomData(this["counter"] == null)
then
	$cd.put("counter",1000);
	$cd.put("areas", new java.util.ArrayList<String>()); 
	update($cd);	
	log("Action: " + $actionId);
end


rule "edit areas"
when
    Action( id == 'add-area')
    $cd : CustomData(this["areas"] != null, this["areas"] not contains 'area-51')
then
	java.util.List<String> areas = (java.util.List<String>) $cd.get("areas"); 
	areas.add('area-51');
	log('added area-51');
	update($cd);
end
```

## BadgeNotification
It's a type of notification. Use it to notificate that a player earned a badge.
BadgeNotification objects can be reads using relative REST API.

### Fields
* **gameId**: `String` representing the game ID.
* **playerId**: `String` representing the player ID.
* **badge**: `String` representing the badge earned by player.
* **timestamp**: `long` representing timestamp of creation of the notification.

### Usage

```
import eu.trentorise.game.notification.BadgeNotification;

rule "10 point green badge"
	salience -1000
when
    PointConcept(name == 'green leaves', score >= 10.0)
    $bc : BadgeCollectionConcept(name == "green leaves", badgeEarned not contains '10-point-green')
    Game( $gameId: id)
    Player( $playerId : id)
then
	log("apply \'10-point-green badge\'");
	$bc.getBadgeEarned().add('10-point-green');
	insert( new BadgeNotification($gameId,$playerId,'10-point-green'));
	update( $bc );
end
```

# Functions

## log

```
log(String message)
```
It is an engine core function. Use it to log to console a message in a rule.

### Usage

```
rule "10 point green badge"
	salience -1000
when
    eval(true)
then
	log("Hello Game Engine !!");
end

```
## insert

```
insert(Object o)
```
It is a Drools function. It permits to add an Object to the working memory of execution.
An example can be add a new BadgeNotification to engine memory.
Objects added to engine memory can be bind to variable or analyzed in condition part of a rule.

### Usage

```
import eu.trentorise.game.notification.BadgeNotification;

rule "10 point green badge"
	salience -1000
when
    PointConcept(name == 'green leaves', score >= 10.0)
    $bc : BadgeCollectionConcept(name == "green leaves", badgeEarned not contains '10-point-green')
    Game( $gameId: id)
    Player( $playerId : id)
then
	insert( new BadgeNotification($gameId,$playerId,'10-point-green'));
end
```

## update

```
update(Object o)
```

It is a Drools function. It updates an existing object present in the working memory of the engine.
It is useful to trigger rules waiting for particular memory conditions.

### Usage

```
rule "green p+r bonus"
when
    InputData(data['p+r'] == true) 
    $pc : PointConcept(name == "green leaves")
then
	log("apply \'green p+r bonus\'");
        double newScore = $pc.getScore() + green_pr_bonus;
        modify($pc) { setScore(newScore) }
end

rule "10 point green badge"
when
    PointConcept(name == 'green leaves', score >= 10.0)
    $bc : BadgeCollectionConcept(name == "green leaves", badgeEarned not contains '10-point-green')
    Game( $gameId: id)
    Player( $playerId : id)
then
	log("apply \'10-point-green badge\'");
 	$bc.getBadgeEarned().add('10-point-green');
	 insert( new BadgeNotification($gameId,$playerId,'10-point-green'));
	update( $bc );
end

```

In this case update $pc is important because a badge rule can be trigger by new _green leaves_ score