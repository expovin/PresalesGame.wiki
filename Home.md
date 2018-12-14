# API Endpoint

The target version has been designed to have multiple concurrent game instances. This version only allow one game instance at each giving time. Because of that all requests have to send the gameID header parameter, set to the fix value "m" in this version.

`gameID: m`

The game has several entities which are:
* Company (each player will make and manage rheir own Company)
* Opportunities contended by companies
* Presales, people hired by companies and belonging to the presales team.
* Market, the environment where everything happens.

Each entity expose its API endpoints. There are on top of that other endpoints collected in categories like Admin, Game, QIX.
