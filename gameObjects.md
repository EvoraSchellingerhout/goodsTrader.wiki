# Game Objects

This page covers game objects, their attributes (including their status), and future plans for objects

***

## Accounts

Accounts hold the information for each account including the userToken (The most important atribute).

### username

The username tied to the account (only used for leaderboard display purposes)

### userToken

a 16 bit hex token used to confirm the users identity. commonly required for any function involving the users account or things.

### cash

the amount of cash held by the user, this starts at $10,000 when an account it created.

### transports

The list of transTokens for all transports held by the user. A more complete dictionary can be printed by sending a GET request to $server/account/transports/ with the userToken parameter.

***

## Transports

Transports are the basis of the logistics empire. They can travel between nodes and hold goods allowing them to move goods between nodes.

### userToken

This is the userToken for the owner of the transport

### id

This is the transToken for the transport

### inventory

This is the current inventory of the transport. Currently this represents the amount of goods the transport is carrying but will likely be more complex as goods are expanded.

### maxInventory

This is the maximum inventory the transport can have.

### speed

Currently the speed does not effect anything, but will be implemented to reduce travel time between nodes in the future.

### rLoc

The current radial location of the transport, based on polar coordinates.

### tLoc

The current angular location of the transport, based on polar coordinates.

### status

currently not implemented but will be used to determine if the transport in question is traveling or not.

***

## Nodes

Nodes are where users can buy, refine, and sell goods.

### The H.U.B node

The H.U.B node is meant to be the central point of the game world. It does not facilitate trade or refinement of any kind. It currently serves as the starting point for all goodsTraders as any new transport purchased starts at the H.U.B location (0, 0). In the future it is meant to server as a social hub as proximity chat is developed.

### name

Node names have little usage from a technical standpoint. They are randomly generated using only vowels as a fun mechanic. Might get used in the future over symbols for players to talk about nodes in a less technical manner.

### type

Node type controls what the nodes main function is and what it can do.

type 1 nodes: Producers which will have their inventory increase over time as the game "ticks". This is where players currently buy goods. In the future type 1 nodes will produce unrefined goods which can either be sold directly or refined at type 2 nodes

type 2 nodes: Currently not implemented but will eventually refine unrefined goods into refined goods which will sell for higher profits

type 3 nodes: Consumers which will have their inventory decrease over time as the game "ticks". This is where player currently sell goods.

### rate

Rate defines the amount of inventory change for each game "tick". For producers this will increase inventory and for consumers this will decrease the inventory.

### cost

The price that a node will buy/sell/refine goods for. Currently it is statically defined but in the future will change as inventory level changes

### symbol

The unique hex token for each node. This is what is used for technical requests such as travel and trade.

### inventory

The current inventory for the node. Shows how many goods can be brought from producers and how many goods are currently in inventory for a node

### inventoryMax

The maximum inventory for the node. The node inventory cannot exceed this amount.

### rLoc

The radial location of the node on the map. (based on polar coordinates)

### tLoc

The angular location of the node on the map. (based on polar coordinates)