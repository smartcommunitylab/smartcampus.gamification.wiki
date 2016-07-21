## Create a game

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">
    {
        "name": "play and go",
        "owner": "long-rovereto",
        "actions":
        [
            "save_itinerary",
            "survey"
        ],
        "rules":
        [
        ],
        "expiration": 0,
        "terminated": false,
        "classificationTask":
        [
        ],
        "pointConcept":
        [
            {
                "id": "1",
                "name": "health",
                "score": 0
            },
            {
                "id": "1",
                "name": "green leaves",
                "score": 0
            }
        ],
        "badgeCollectionConcept":
        [
            {
                "id": "1",
                "name": "pioneer",
                "badgeEarned":
                [
                ]
            }
        ]
    }</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">
    {
        "id": "576b98e1e4b00327389b5ff7",
        "name": "play and go",
        "owner": "long-rovereto",
        "actions":
        [
            "save_itinerary",
            "survey"
        ],
        "rules":
        [
        ],
        "expiration": 0,
        "terminated": false,
        "classificationTask":
        [
        ],
        "pointConcept":
        [
            {
                "id": "1",
                "name": "health",
                "score": 0
            },
            {
                "id": "1",
                "name": "green leaves",
                "score": 0
            }
        ],
        "badgeCollectionConcept":
        [
            {
                "id": "1",
                "name": "pioneer",
                "badgeEarned":
                [
                ]
            }
        ]
    }</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5"></span></p></td>
</tr>
</tbody>
</table>

## DELETE a game

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">DELETE</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>

## Read games

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">GET</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">[
    {
        "id": "576b98e1e4b00327389b5ff7",
        "name": "play and go",
        "owner": "long-rovereto",
        "actions":
        [
            "save_itinerary",
            "survey"
        ],
        "rules":
        [
        ],
        "expiration": 0,
        "terminated": false,
        "classificationTask":
        [
        ],
        "pointConcept":
        [
            {
                "id": "1",
                "name": "health",
                "score": 0
            },
            {
                "id": "1",
                "name": "green leaves",
                "score": 0
            }
        ],
        "badgeCollectionConcept":
        [
            {
                "id": "1",
                "name": "pioneer",
                "badgeEarned":
                [
                ]
            }
        ]
    },
    {
        "id": "56f2a73ae4b0090bdacde8b7",
        "name": "demo-game",
        "owner": "long-rovereto",
        "actions":
        [
            "save_itinerary"
        ],
        "rules":
        [
            {
                "id": "db://56f2a73be4b0090bdacde8b8",
                "content": null,
                "name": "constants"
            },
            {
                "id": "db://56f2a73be4b0090bdacde8ba",
                "content": null,
                "name": "greenPoints"
            },
            {
                "id": "db://56f2a73be4b0090bdacde8bd",
                "content": null,
                "name": "prPoints"
            },
            {
                "id": "db://56f2a73ce4b0090bdacde8c0",
                "content": null,
                "name": "weekClassificationBadges"
            },
            {
                "id": "db://56f2a73ce4b0090bdacde8bf",
                "content": null,
                "name": "specialBadges"
            },
            {
                "id": "db://56f2a73be4b0090bdacde8bc",
                "content": null,
                "name": "healthBadges"
            },
            {
                "id": "db://56f2a73be4b0090bdacde8bb",
                "content": null,
                "name": "healthPoints"
            },
            {
                "id": "db://56f2a73ce4b0090bdacde8c1",
                "content": null,
                "name": "finalClassificationBadges"
            },
            {
                "id": "db://56f2a73be4b0090bdacde8be",
                "content": null,
                "name": "prBadges"
            },
            {
                "id": "db://56f2a73be4b0090bdacde8b9",
                "content": null,
                "name": "greenBadges"
            }
        ],
        "expiration": 0,
        "terminated": false,
        "classificationTask":
        [
            {
                "name": "week classification green",
                "schedule":
                {
                    "cronExpression": "0 0/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 1,
                "itemType": "green leaves",
                "classificationName": "week classification green"
            },
            {
                "name": "final classification health",
                "schedule":
                {
                    "cronExpression": "0 5/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 3,
                "itemType": "health",
                "classificationName": "final classification health"
            },
            {
                "name": "week classification p+r",
                "schedule":
                {
                    "cronExpression": "0 0/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 1,
                "itemType": "p+r",
                "classificationName": "week classification p+r"
            },
            {
                "name": "final classification p+r",
                "schedule":
                {
                    "cronExpression": "0 5/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 3,
                "itemType": "p+r",
                "classificationName": "final classification p+r"
            },
            {
                "name": "week classification health",
                "schedule":
                {
                    "cronExpression": "0 0/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 1,
                "itemType": "health",
                "classificationName": "week classification health"
            },
            {
                "name": "final classification green",
                "schedule":
                {
                    "cronExpression": "0 5/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 3,
                "itemType": "green leaves",
                "classificationName": "final classification green"
            }
        ],
        "pointConcept":
        [
            {
                "name": "p+r",
                "score": 0
            },
            {
                "name": "green leaves",
                "score": 0
            },
            {
                "name": "health",
                "score": 0
            }
        ],
        "badgeCollectionConcept":
        [
            {
                "name": "p+r",
                "badgeEarned":
                [
                ]
            },
            {
                "name": "green leaves",
                "badgeEarned":
                [
                ]
            },
            {
                "name": "special",
                "badgeEarned":
                [
                ]
            },
            {
                "name": "health",
                "badgeEarned":
                [
                ]
            }
        ]
    },</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5"></span></p></td>
</tr>
</tbody>
</table>

## Add a point concept

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/game/{gameId}/point</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">{
  "name": "green points",
  "score": 2.3
}</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Read point concepts

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">GET</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/game/{gameId}/point</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">

    [
        {
            "id": "1",
            "name": "health",
            "score": 0
        },
        {
            "id": "1",
            "name": "green leaves",
            "score": 0
        }
    ]

</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Add a badgecollection concept

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/game/{gameId}/badgecoll</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">{
  "name": "bike pioneer"
}</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>

## Add a badgecollection concept

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">GET</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/game/{gameId}/badgecoll</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">   [
        {
            "id": "1",
            "name": "pioneer",
            "badgeEarned":
            [
            ]
        }
    ]</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>

## Add a rule

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/game/{gameId}/rule/db</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-Type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">

    {
        "content": "package eu.trentorise.game.model


    global Integer green_walk_bike_points;
    global Integer green_bus_train_points;
    global Integer green_pr_bonus;
    global Integer green_sustainable_bonus;

    declare PRItinerary end


    rule "update green points"
    when
        InputData( $bike : data["bikeDistance"], $walk : data["walkDistance"], $bus : data["busDistance"],$train : data["trainDistance"])
        $pc : PointConcept(name == "green leaves")
    then
    	log("apply \'update green points\'");
    	Double bike = $bike != null ? (Double) $bike : 0;
    	Double walk = $walk != null ? (Double) $walk : 0;
        Double bus = $bus != null ? (Double) $bus : 0;
        Double train = $train != null ? (Double) $train : 0;

    	Long dist1 = Math.round(bike + walk);
    	//log("dist1 " + dist1);
    	Long dist2 = Math.round(bus + train);
        //log("dist2 " + dist2);
        
        $pc.setScore($pc.getScore() + green_walk_bike_points * dist1 + green_bus_train_points * dist2);
        update($pc);
    end

    rule "green p+r bonus"
    	salience 10
    when
        InputData(data['p+r'] == true) 
        $pc : PointConcept(name == "green leaves")
    then
    	log("apply \'green p+r bonus\'");
    	$pc.setScore($pc.getScore() + green_pr_bonus);
        update($pc);
        insert(new PRItinerary());
    end

    rule "green sustainable bonus"
    	salience 1
    when
        InputData(data['sustainable'] == true)
        //InputData(data['p+r'] == false)
        not PRItinerary()
        $pc : PointConcept(name == "green leaves")
    then
    	log("apply \'green sustainable bonus\'");
    	$pc.setScore($pc.getScore() + green_sustainable_bonus);
        update($pc);
    end

    ",
        "name": "greenPoints"
    }

</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">

    {
        "id": "56f2a73be4b0090bdacde8ba",
        "content": "package eu.trentorise.game.model


    global Integer green_walk_bike_points;
    global Integer green_bus_train_points;
    global Integer green_pr_bonus;
    global Integer green_sustainable_bonus;

    declare PRItinerary end


    rule "update green points"
    when
        InputData( $bike : data["bikeDistance"], $walk : data["walkDistance"], $bus : data["busDistance"],$train : data["trainDistance"])
        $pc : PointConcept(name == "green leaves")
    then
    	log("apply \'update green points\'");
    	Double bike = $bike != null ? (Double) $bike : 0;
    	Double walk = $walk != null ? (Double) $walk : 0;
        Double bus = $bus != null ? (Double) $bus : 0;
        Double train = $train != null ? (Double) $train : 0;

    	Long dist1 = Math.round(bike + walk);
    	//log("dist1 " + dist1);
    	Long dist2 = Math.round(bus + train);
        //log("dist2 " + dist2);
        
        $pc.setScore($pc.getScore() + green_walk_bike_points * dist1 + green_bus_train_points * dist2);
        update($pc);
    end

    rule "green p+r bonus"
    	salience 10
    when
        InputData(data['p+r'] == true) 
        $pc : PointConcept(name == "green leaves")
    then
    	log("apply \'green p+r bonus\'");
    	$pc.setScore($pc.getScore() + green_pr_bonus);
        update($pc);
        insert(new PRItinerary());
    end

    rule "green sustainable bonus"
    	salience 1
    when
        InputData(data['sustainable'] == true)
        //InputData(data['p+r'] == false)
        not PRItinerary()
        $pc : PointConcept(name == "green leaves")
    then
    	log("apply \'green sustainable bonus\'");
    	$pc.setScore($pc.getScore() + green_sustainable_bonus);
        update($pc);
    end

    ",
        "name": "greenPoints"
    }

</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Delete a rule

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">GET</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/rule/db/{ruleId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">

</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Read a rule

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">DELETE</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/rule/db/{ruleId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">   {
        "id": "56f2a73be4b0090bdacde8ba",
        "content": "package eu.trentorise.game.model


    global Integer green_walk_bike_points;
    global Integer green_bus_train_points;
    global Integer green_pr_bonus;
    global Integer green_sustainable_bonus;

    declare PRItinerary end


    rule "update green points"
    when
        InputData( $bike : data["bikeDistance"], $walk : data["walkDistance"], $bus : data["busDistance"],$train : data["trainDistance"])
        $pc : PointConcept(name == "green leaves")
    then
    	log("apply \'update green points\'");
    	Double bike = $bike != null ? (Double) $bike : 0;
    	Double walk = $walk != null ? (Double) $walk : 0;
        Double bus = $bus != null ? (Double) $bus : 0;
        Double train = $train != null ? (Double) $train : 0;

    	Long dist1 = Math.round(bike + walk);
    	//log("dist1 " + dist1);
    	Long dist2 = Math.round(bus + train);
        //log("dist2 " + dist2);
        
        $pc.setScore($pc.getScore() + green_walk_bike_points * dist1 + green_bus_train_points * dist2);
        update($pc);
    end

    rule "green p+r bonus"
    	salience 10
    when
        InputData(data['p+r'] == true) 
        $pc : PointConcept(name == "green leaves")
    then
    	log("apply \'green p+r bonus\'");
    	$pc.setScore($pc.getScore() + green_pr_bonus);
        update($pc);
        insert(new PRItinerary());
    end

    rule "green sustainable bonus"
    	salience 1
    when
        InputData(data['sustainable'] == true)
        //InputData(data['p+r'] == false)
        not PRItinerary()
        $pc : PointConcept(name == "green leaves")
    then
    	log("apply \'green sustainable bonus\'");
    	$pc.setScore($pc.getScore() + green_sustainable_bonus);
        update($pc);
    end

    ",
        "name": "greenPoints"
    }</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Read a rule

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/task</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-Type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5"> {
                "name": "week classification green",
                "schedule":
                {
                    "cronExpression": "0 0/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 1,
                "itemType": "green leaves",
                "classificationName": "week classification green"
            }</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5"> {
                "name": "week classification green",
                "schedule":
                {
                    "cronExpression": "0 0/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 1,
                "itemType": "green leaves",
                "classificationName": "week classification green"
            }   </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Delete a rule

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/task/del</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-Type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5"> {
                "name": "week classification green",
                "schedule":
                {
                    "cronExpression": "0 0/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 1,
                "itemType": "green leaves",
                "classificationName": "week classification green"
            }</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5"> n.a. </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Edit a rule

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">PUT</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/task</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-Type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5"> {
                "name": "week classification green",
                "schedule":
                {
                    "cronExpression": "0 0/15 * * * *",
                    "frequency": null
                },
                "itemsToNotificate": 1,
                "itemType": "green leaves",
                "classificationName": "week classification green"
            }</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5"> n.a. </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Create a player

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/player</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-Type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5"> {"playerId":"10915","gameId":"570bb8e2e4b0dc2975eb5e3c","state":{"BadgeCollectionConcept":[{"id":"1","name":"sustainable life","badgeEarned":[]},{"id":"1","name":"park and ride pioneer","badgeEarned":[]},{"id":"1","name":"recommendations","badgeEarned":[]},{"id":"1","name":"bike sharing pioneer","badgeEarned":[]},{"id":"1","name":"leaderboard top 3","badgeEarned":[]},{"id":"1","name":"bike aficionado","badgeEarned":[]},{"id":"1","name":"green leaves","badgeEarned":[]},{"id":"1","name":"public transport aficionado","badgeEarned":[]}],"PointConcept":[{"id":"1","name":"green leaves week 14","score":0.0},{"id":"1","name":"green leaves","score":0.0},{"id":"1","name":"green leaves week 12","score":0.0},{"id":"1","name":"green leaves week 5","score":0.0},{"id":"1","name":"green leaves week 18","score":0.0},{"id":"1","name":"green leaves week 2","score":0.0},{"id":"1","name":"green leaves week 9","score":0.0},{"id":"1","name":"green leaves week 3","score":0.0},{"id":"1","name":"green leaves week 19","score":0.0}]},"customData":{"ch_2bdc0467-06c8-4363-9b71-5979ec4d3439_counter":0}}</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5"> n.a. </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>



## Delete a player

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">DELETE</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/player/{playerId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5"> n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5"> n.a. </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>

## Update player custom data

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">PUT</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/player/{playerId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-Type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">
{"customData":{"ch_2bdc0467-06c8-4363-9b71-5979ec4d3439_counter":0}}
</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5"> {"playerId":"10915","gameId":"570bb8e2e4b0dc2975eb5e3c","state":{"BadgeCollectionConcept":[{"id":"1","name":"sustainable life","badgeEarned":[]},{"id":"1","name":"park and ride pioneer","badgeEarned":[]},{"id":"1","name":"recommendations","badgeEarned":[]},{"id":"1","name":"bike sharing pioneer","badgeEarned":[]},{"id":"1","name":"leaderboard top 3","badgeEarned":[]},{"id":"1","name":"bike aficionado","badgeEarned":[]},{"id":"1","name":"green leaves","badgeEarned":[]},{"id":"1","name":"public transport aficionado","badgeEarned":[]}],"PointConcept":[{"id":"1","name":"green leaves week 14","score":0.0},{"id":"1","name":"green leaves","score":0.0},{"id":"1","name":"green leaves week 12","score":0.0},{"id":"1","name":"green leaves week 5","score":0.0},{"id":"1","name":"green leaves week 18","score":0.0},{"id":"1","name":"green leaves week 2","score":0.0},{"id":"1","name":"green leaves week 9","score":0.0},{"id":"1","name":"green leaves week 3","score":0.0},{"id":"1","name":"green leaves week 19","score":0.0}]},"customData":{"ch_2bdc0467-06c8-4363-9b71-5979ec4d3439_counter":0}} </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Create a team

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/team</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-Type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">
{"playerId":"1000", "name":"my team", "members":["32323","3333","323k3k"]}
</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">n.a. </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>



## Delete a team

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">DELETE</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/team/{teamId}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">
n.a.
</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">n.a. </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Get teams of member

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">GET</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/player/{playerId}/teams</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-Type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">
n.a.
</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">
[{"playerId":"1000", "name":"my team", "members":["32323","3333","323k3k"]},{"playerId":"1111", "name":"team3", "members":["32323"]}]
 </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>


## Update team members

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/game/{gameId}/team/{teamId}/members</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">Content-Type: application/json</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">
"members":["32323","3333","323k3k"]
</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">
n.a.
 </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>

## Validate a rule

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><p><span class="c5">http method</span></p></td>
<td align="left"><p><span class="c5">POST</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">url</span></p></td>
<td align="left"><p><span>/console/rule/validate</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">headers</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">params</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">body sample</span></p></td>
<td align="left"><p><span class="c5">
/* my rule content*/
</span></p></td>
</tr>
<tr class="even">
<td align="left"><p><span class="c5">response</span></p></td>
<td align="left"><p><span class="c5">
List of errors or empty list if rule is valid
 </span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5">n.a.</span></p></td>
</tr>
</tbody>
</table>
