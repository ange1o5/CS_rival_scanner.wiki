# SteamAPI
For our project we will use SteamAPI. Valve provides these APIs so website developers can use data from Steam in new and interesting ways. They allow developers to query Steam for information that they can present on their own sites.

## Steam Web APIs available
* `ISteamNews`: Steam provides methods to fetch news feeds for each Steam game.

* `ISteamUserStats`: Steam provides methods to fetch global stat information by game.

* `ISteamUser`: Steam provides API calls to provide information about Steam users.

* `ITFItems_440`: Team Fortress 2 provides API calls to use when accessing player item data.

_We will use_ __ISteamUserStats__ _that can give us statistics of certain player._

### ISteamUserStats: Interfaces and method that will be used
#### GetUserStatsForGame (v0002)
Gets the list of stats that the specified user has set in an app.

Example URL: `http://api.steampowered.com/ISteamUserStats/GetUserStatsForGame/v0002/?appid=<<ID>>&key=<<KEY>>&steamid=<<STEAMID>>`

#### Arguments:
* ID
> The ID for the game you're requesting, in our case it is "Counter Strike: Global Offensive", which id is `730`.
* KEY
> Your API key.
* STEAMID
> SteamID of user
* l (Optional)
> Language. If specified, it will return language data for the requested language.

## Format can be any of:
* json - The output will be returned in the JSON format
* xml - Output is returned as an XML document
* vdf - Output is returned as a VDF file.

_We will use_ __json__ _format, which is good to use while working with_ __Python.__

### .json format
* The API returns an object containing the named object with the result data.
* Arrays are represented as an array with the name of the type of the objects in the array (ie. an object named "items" containing an array of objects of type "item" would be represented as an object named "items" containing an array named "item" containing several objects following the "item" structure).
* Null is represented as JSON's null.

# Python module example
#### request.py:
```
from urllib.request import urlopen
import json

url = http://api.steampowered.com/ISteamUserStats/GetUserStatsForGame/v0002/?appid=730&key=<<KEY>>&steamid=<<PROFILEID>>
response = urlopen(url).read()
data = json.loads(response)
```
#### Result file:
```
{
    "playerstats": {
        "steamID": "7656-EDITED-OUT",
        "gameName": "ValveTestApp260",
        "stats": [
            {
                "name": "total_kills",
                "value": 110527
            },
            {
                "name": "total_deaths",
                "value": 95930
            },
            {
                "name": "total_time_played",
                "value": 5784386
            },
            {
                "name": "total_planted_bombs",
                "value": 2726
            },
            {
                "name": "total_defused_bombs",
                "value": 594
            },
            {
                "name": "total_wins",
                "value": 26937
            },
            ...
        ]
    }
}
```

# roflanEbalo

...
