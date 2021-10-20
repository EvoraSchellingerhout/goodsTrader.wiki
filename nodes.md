# nodes

the nodes/ endpoint currently accepts GET requests

### GET

A GET request sent to $server/nodes/ with optional symbol and type parameters will return a list of all game nodes that can be filtered by symbol and type. This will only return the basic information about the node as shown below.

Example GET response:
```
{
    "HUB": {
        "name": "H.U.B",
        "type": -1,
        "symbol": "HUB",
        "rLoc": 0,
        "tLoc": 0
    },
    ...,
    "d20a9f5e": {
        "name": "eEiEa",
        "type": 3,
        "symbol": "d20a9f5e",
        "rLoc": 5,
        "tLoc": 64
    }
}
```

