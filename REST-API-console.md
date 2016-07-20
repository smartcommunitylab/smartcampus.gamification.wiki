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


