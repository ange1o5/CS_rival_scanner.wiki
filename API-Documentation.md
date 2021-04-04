# SteamAPI
For our project we will use SteamAPI. Valve provides these APIs so website developers can use data from Steam in new and interesting ways. They allow developers to query Steam for information that they can present on their own sites.

# Steam Web APIs available
* ISteamNews: Steam provides methods to fetch news feeds for each Steam game.

* ISteamUserStats: Steam provides methods to fetch global stat information by game. (We will mostly use this one)

* ISteamUser: Steam provides API calls to provide information about Steam users.

* ITFItems_440: Team Fortress 2 provides API calls to use when accessing player item data.

# Output Formats
All API calls take the form `http://api.steampowered.com/<interface name>/<method name>/v<version>/?key=<api key>&format=<format>`.

# Format can be any of:

* json - The output will be returned in the JSON format (This one is default and will be used in our project)
* xml - Output is returned as an XML document
* vdf - Output is returned as a VDF file.

# roflanEbalo

...

Python module example