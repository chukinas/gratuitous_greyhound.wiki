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

Damage
* Perhaps ships have a classic health stat. Run it to zero and you're dead. If you hit a halfway point, you're at reduced capacity (like in new Dystopian Wars)
* Maybe health is instead represented by your deck of cards. If that's the case, larger ships need to either be harder to damage in the first place, or they need to have larger decks. I like the idea of the a big hit doing a single kind of damage. For example, a shell hit might reduce firepower or accuracy. Torpedoes might impact speed or turning. 
* Maybe damage is represented by damage cards, similar to Curse cards in Dominion. These could either replace cards in your deck or just add to them. 
* Or maybe damage just removes cards
* Or maybe damage changes cards. For examgle, all your turns (L and R) get +15deg added to them.

Decision Space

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
- (COMMAND) PATH: the sum total of all COMMANDs issued to a ship. It specifies the ship's ROUTE and ACTIONs. Question: should this be called the command queue instead? Then path can go back to being just about movement.
- ROUTE: a sub-set of PATH, this controls a UNIT's movement.
- ACTION: a part of PATH, an action lets a unit do something special, like boost its firepower or -rate, for some duration.
- (PATH) ELEMENT: The game is broken up into discrete time chunks, each of which is an ELEMENT and has a duration of one TIME UNIT. ELEMENT and TIME UNIT are almost synonymous. Every player and unit perceives ELEMENTs the same. In other words, at any one point in real time, every player/unit is e.g. 32% through the 15th ELEMENT.
- TIME UNIT: the time it takes to complete a single element.
- COMMAND: e.g. `Right, Speed 3, 45deg`, or `Straight, Speed 1`. In the earlier phases of development, a command has a duration of 1 TIME UNIT. Later, commands may have higher durations, but probably always in TIME UNIT multiples.
- (COMMAND) CARD: something like a poker deck playing card, showing a COMMAND. This COMMAND CARD can be drag-and-dropped onto a ship's PATH ELEMENT to change its PATH.
- (COMMAND) DECK: A collection of CARDS. Each UNIT starts with its own COMMAND DECK. Each of a DECK's CARDs is in *one* of the following states at any one time: draw deck, path, river, discard, destroyed. Question: should there be a discard pile at all? If yes, should there be some mechanism to shuffle it back into the draw deck? 
- (PC, or PLAYER CHARACTER) UNIT: a large ship or squadron of smaller ships
- NPC, or NON-PLAYER CHARACTER UNIT: a unit that does not have a command deck, but is either guided automatically by a PC UNIT's AI, or initiated via COMMAND. Examples include spotter teams, fighter-bomber aircraft. 
- LOCK DURATION: COMMANDS that are within X ELEMENTS of their UNIT become locked and can no longer be removed, moved, or overridden. Though perhaps there may someday be a CARD whose special power is that it can be placed on a locked ELEMENT.

# Quick Notes
- look into Captain Sonor
- how upgrade cards? When they fall off the track? Are there powerups on the board? Combine cards? 