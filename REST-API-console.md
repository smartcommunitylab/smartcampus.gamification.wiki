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
<td align="left"><p><span class="c5">[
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
<td align="left"><p><span class="c5">DELETE</span></p></td>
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
<td align="left"><p><span class="c5">{
  "id": "9904390439490ff4309490",
  "name": "new game",
  "owner": "my user",
  "actions": [
    "action1",
    "action2"
  ]
}</span></p></td>
</tr>
<tr class="odd">
<td align="left"><p><span class="c5">sample</span></p></td>
<td align="left"><p><span class="c5"></span></p></td>
</tr>
</tbody>
</table>