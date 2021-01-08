Ship Types
* Battleship (large, slow, powerful turrets, long orders queue)
* Destroyer (squadron)
* Aircraft Carrier
  * Aircraft do not reduce FOW
* Submarine (very slow, medium sight, enemy must be very close to see)

Orders
* Ahead (1, 2, 3x)
* Turn (R/L, 1/2/3, angle)
* Increase firepower
* Maybe orders can be "transparent", so that a firepower card can be played overtop a movement card)
* Deploy (during this move, if ship runs aground, it transforms into an island fortress)
* Evasive (increase dodge, decrease own accuracy, can't fire torpedoes)
* Ram?
* Board?

Weapon Types
* Turret (turn speed, barrel count, reload rate, range, LOS angles)
* Torpedoes
* Aircraft

Ship Defense
* Armor Class (likelihood of a hit doing damage)
* Torpedo nets
* Size (likelihood of being hit) - len, width, height?

Collisions
* Islands
* Board Edge
* Smaller Ships
* Same size ship
* Larger ship

Ubiquitous Language
- (COMMAND) PATH: the sum total of all COMMANDs issued to a ship. It specifies the ship's ROUTE and SPECIAL ORDERs. 
- CURRENT PATH: the path a ship will take if no new orders are placed.
- (PATH) ELEMENT: 
- CURRENT (PATH) ELEMENT
- TIME UNIT: 
- COMMAND: e.g. `Right, Speed 3, 45deg`, or `Straight, Speed 1`. In the earlier phases of development, a command has a duration of 1 TIME UNIT. Later, commands may have higher durations, but probably always in TIME UNIT multiples.
- (COMMAND) CARD: something like a poker deck playing card, showing a COMMAND. This COMMAND CARD can be drag-and-dropped onto a ship's PATH ELEMENT to change its PATH.
- (COMMAND) DECK: A collection of CARDS. Each UNIT starts with its own COMMAND DECK. Each of a DECK's CARDs is in *one* of the following states at any one time: draw deck, path, river, discard, destroyed. Question: should there be a discard pile at all? If yes, should there be some mechanism to shuffle it back into the draw deck? 
- (PC, or PLAYER CHARACTER) UNIT: a large ship or squadron of smaller ships
- NPC, or NON-PLAYER CHARACTER UNIT: a unit that does not have a command deck, but is either guided automatically by a PC UNIT's AI, or initiated via COMMAND. Examples include spotter teams, fighter-bomber aircraft. 