# account/

The account/ endpoint currently accepts GET requests

### GET

A GET request sent to $server/account/ with the userToken sent as a parameter will return the information for the account associated with that token.

Example GET Response
```
{
    "User": {
        "username": "testUser",
        "userToken": "6bf5a8cc93b6900183e5824e06b566db",
        "cash": 100000,
        "transports": []
    }
}
```

***

## account/create/$username/

The account/create/$username/ end point currently accepts POST requests

### POST

A POST request sent to $server/account/create/$username/ where $username is any string will attempt to create an account with $username and return a JSON response with the User information similar to a GET request to /account

Example POST Response
```
{
    "User": {
        "username": "testUser",
        "userToken": "6bf5a8cc93b6900183e5824e06b566db",
        "cash": 100000,
        "transports": []
    }
}
```

***

## account/transports/

the account/transports/ endpoint currently accepts GET and POST requests

### GET

A GET request sent to $server/account/transports/ with a userToken parameter responds with a list of the transports that the user currently owns

Example GET response
```
{
    "80077f49d4f05a7dc80b7162c8595700": {
        "id": "80077f49d4f05a7dc80b7162c8595700",
        "inventory": 0,
        "maxInventory": 1000,
        "speed": 1,
        "rLoc": 0,
        "tLoc": 0,
        "status": "Stopped"
    },
    "c54423506ad57e6e382d88d06660a468": {
        "id": "c54423506ad57e6e382d88d06660a468",
        "inventory": 0,
        "maxInventory": 1000,
        "speed": 1,
        "rLoc": 0,
        "tLoc": 0,
        "status": "Stopped"
    }
}
```

### POST

A POST request send to $server/account/transports/ with the userToken parameter will attempt to purchase a new transport for the user. Each transport costs 10,000 and has the same stats currently (Planned to change in the future). If the purchase is successful then it will return the user's info including the new transports transToken.

Example POST response
```
{
    "User": {
        "username": "testUser",
        "userToken": "6bf5a8cc93b6900183e5824e06b566db",
        "cash": 40000,
        "transports": [
            "c54423506ad57e6e382d88d06660a468",
            "80077f49d4f05a7dc80b7162c8595700",
            "d257d27e088142dabf3487b34d72ccb5",
            "55efe14fc6135e8820897799a3e8f7ff",
            "e4d834332396e4ff8d978b18fdf8ccc3",
            "cd9dc9c47c47e0ca3b838258c708a215"
        ]
    },
    "Transport": {
        "userToken": "6bf5a8cc93b6900183e5824e06b566db",
        "id": "cd9dc9c47c47e0ca3b838258c708a215",
        "inventory": 0,
        "maxInventory": 1000,
        "speed": 1,
        "rLoc": 0,
        "tLoc": 0,
        "status": "Stopped"
    }
}
```

***

## accounts/transports/$transToken

The account/transports/$transToken endpoint currently accepts GET and POST requests

### GET

A GET request sent to $server/account/transports/$transToken/ with a userToken parameter will return a JSON response containing that transports information.

Example GET response:
```
{
    "Transport": {
        "userToken": "6bf5a8cc93b6900183e5824e06b566db",
        "id": "c54423506ad57e6e382d88d06660a468",
        "inventory": 0,
        "maxInventory": 1000,
        "speed": 1,
        "rLoc": 0,
        "tLoc": 0,
        "status": "Stopped"
    }
}
```

### POST

A POST request sent to $server/account/transports/$transToken/ with userToken and nodeSymbol parameters will attempt to move the transport to the given node an return the transport's information after the move (In the future the move will take time and the position will not update till after the transport has arrived)

Example POST response:
```
{
    "Transport": {
        "userToken": "6bf5a8cc93b6900183e5824e06b566db",
        "id": "c54423506ad57e6e382d88d06660a468",
        "inventory": 0,
        "maxInventory": 1000,
        "speed": 1,
        "rLoc": 5,
        "tLoc": 64,
        "status": "Stopped"
    }
}
```

***

## account/transports/$transToken/$nodeSymbol

the account/transports/$transToken/$nodeSymbol endpoint currently accepts GET and POST requests.

### GET

A GET request sent to $server/account/transports/$transToken/$nodeSymbol/ with userToken parameter will return the full information about a node as long as the $transToken transport is at the node.

Example GET response:
```
{
    "d20a9f5e": {
        "name": "eEiEa",
        "type": 3,
        "cost": 20,
        "rate": 871,
        "inventory": 620,
        "maxInventory": 5000,
        "rLoc": 5,
        "tLoc": 64
    }
}
```

### POST

A POST request sent to $server/account/transports/$transToken/$nodeSymbol/ with userToken and amount parameters will attempt to purchase/sell (dependent on node type) goods between $transToken transport and $nodeSymbol node.

Example POST response:
```
{
    "User": {
        "username": "testUser",
        "userToken": "6bf5a8cc93b6900183e5824e06b566db",
        "cash": 38000,
        "transports": [
            "c54423506ad57e6e382d88d06660a468",
            "80077f49d4f05a7dc80b7162c8595700",
            "d257d27e088142dabf3487b34d72ccb5",
            "55efe14fc6135e8820897799a3e8f7ff",
            "e4d834332396e4ff8d978b18fdf8ccc3",
            "cd9dc9c47c47e0ca3b838258c708a215"
        ]
    },
    "Transport": {
        "userToken": "6bf5a8cc93b6900183e5824e06b566db",
        "id": "c54423506ad57e6e382d88d06660a468",
        "inventory": 100,
        "maxInventory": 1000,
        "speed": 1,
        "rLoc": 94,
        "tLoc": 136,
        "status": "Stopped"
    }
}
```