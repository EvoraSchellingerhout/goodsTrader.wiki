# admin
The admin endpoint currently does not react to any requests and has no functions associated with it.

***

## admin/nodes/

The admin/nodes/ endpoint currently responds to GET requests.

### GET
A GET request sen to $server/admin/nodes/ with a adminToken parameter will return a JSON response of all nodes with all information.

Example Response:
```
{
    "HUB": {
        "name": "H.U.B",
        "type": -1,
        "rate": 0,
        "cost": 0,
        "symbol": "HUB",
        "inventory": 0,
        "inventoryMax": 0,
        "rLoc": 0,
        "tLoc": 0
    },

    ...,

    "bcc0530d": {
        "name": "eEoEeEeEi",
        "type": 3,
        "rate": 836,
        "cost": 20,
        "symbol": "bcc0530d",
        "inventory": -65527,
        "inventoryMax": 5000,
        "rLoc": 63,
        "tLoc": 211
    }
}
```

***
