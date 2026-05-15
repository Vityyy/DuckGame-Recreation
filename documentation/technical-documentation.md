# Technical Documentation

## Server Diagrams

### Thread Class Diagram

![ServerClass.png](./img/ServerClass.svg)

### Thread Sequence Diagram

![secuencia.png](./img/secuencia.svg)

### Game Class Diagram

![UMLGame](./img/GameClassDiagram.svg)

## Internal Game Organization

Internally, the game is organized as a tree of `GameObject` nodes. Each `GameObject` stores a reference to its parent and to its children. Children are identified by unique names, and each child is aware of its own name inside the tree.

In this implementation, the root node is a `GameController`. It controls match rounds, sets, and the players currently participating in the game.

During execution, the tree can look like this:

![GameTree](./img/GameTreeExample.svg)

As shown in the diagram, the `GameController` has the players and a `Level` node as children. The `Level` node contains every object that does not persist between rounds. When a new round starts, the current `Level` node is deleted together with all of its children, and a new level subtree replaces it.

### Tree Utilities

- If an `Object2D` has another `Object2D` as its parent, it moves together with that parent and its position becomes relative to it.
- Every time a `GameObject` enters or leaves the tree, the `TreeEntered` and `TreeExited` events are emitted. This lets nodes react to structural changes inside their subtree.
- Objects inside the `GameObjects` package expose an `updateInternal` method for internal framework work. For example, a `GameObject` can update its children without every subclass having to repeat that logic in its own `update` override. Outside the package, objects that inherit from these classes do not need to manually update their children or apply gravity to themselves.

### Collisions

`GameController` owns a `CollisionManager`. Whenever an object enters or leaves the tree, the controller registers or unregisters it from the collision manager if it is collision-aware.

When `GameController::update` runs, it calls `CollisionManager::processCollisions`.

The collision manager first iterates over all generated ray casts and registers collisions against the objects they scan. Each ray cast then processes its registered collisions. Ray casts emit a `Collision` event with the first object they hit, allowing gameplay code to know whether the ray hit something and which object was involved.

After ray casts are processed, the collision manager processes regular `CollisionObject` instances. A `CollisionObject` can detect other `CollisionObject` instances, but it does not detect ray casts.

For collisions between two `CollisionObject` instances, the system uses an AABB-style ray casting algorithm. In short, it casts a ray from the center of the moving rectangle in the direction of that rectangle's velocity. It then intersects that ray with the axes formed by the target rectangle's sides. Based on which collision happens first, the system determines whether the moving rectangle collided and where it must be placed so it does not pass through the other object.

Once a collision is detected, a `Collision` event is emitted with the object that was hit. If the collision happens against the lower side of the rectangle, the `onGround` flag is set on the `PhysicsObject`.

## File Format and Protocol

The network protocol is binary. It has four main message shapes depending on the communication stage and direction.

## Client to Server

### Lobby Message

Lobby messages are sent in this order:

- One literal byte `0x0`, identifying the message as a `Lobby` message.
- One literal byte identifying the request type:
  - `NEWMATCH` (`0x0`)
  - `JOINMATCH` (`0x1`)
  - `STARTMATCH` (`0x2`)
- One unsigned byte with the local player count: `1` or `2`.
- Two unsigned bytes in big-endian order with the `matchID`, unless the request is `NEWMATCH`.

### Game Message

Messages sent from the SDL game client use this layout:

- One literal byte `0x1`, identifying the message as a `Game` message.
- One literal byte with the pressed input action, from `0x0` to `0x1E`, including cheat inputs handled by the client.
- One byte indicating the local player: `1` for player one, `2` for player two.

![Client-Game.png](./img/Client-Game.png)

## Server to Client

### Lobby Reply

When the server responds to a lobby request, it sends:

- One literal byte `0x2`, identifying the message as a `Reply`.
- Two unsigned bytes in big-endian order with the `matchID`. If the request could not be resolved, the `matchID` is `0`.
- One unsigned byte indicating whether the match has started: `1` if it started, `0` otherwise.
- One unsigned byte with the number of currently connected players in the match.
- Two separate unsigned bytes with the player-one and player-two color IDs. These IDs are used to differentiate duck colors.
- A byte array containing an error message when `matchID` is `0`. The string is sent as a two-byte big-endian size followed by the bytes of the string, without a null terminator.

### Game Status Snapshot

When the server sends the current game state, also called a `GameStatus` or snapshot, it sends:

- One literal byte `0x1`, identifying the message as a `Game` message.
- One unsigned byte indicating whether the round ended: `0` for no, `1` for yes.
- One unsigned byte indicating whether the set ended: `0` for no, `1` for yes.
- One unsigned byte indicating whether the match ended: `0` for no, `1` for yes.
- One unsigned byte with the background ID for the current match.
- A sequence of player data entries:
  - Two unsigned big-endian bytes with the number of `DuckData` entries.
  - One unsigned byte with the player ID.
  - One unsigned byte with the direction the player is facing.
  - One unsigned byte with the equipped weapon.
  - Two unsigned big-endian bytes with the number of bullet segments fired in the current frame, followed by each segment.
  - Two unsigned big-endian bytes representing the flags for each player.
  - Four unsigned big-endian bytes with the number of rounds won by the player.
  - The rectangle representing the player's dimensions and position.
- A list of `ItemData` entries:
  - Two unsigned big-endian bytes with the list length.
  - One unsigned byte with the item or weapon ID.
  - The rectangle associated with the item.
- Lists for blocks, boxes, explosions, and item spawns. Each list is encoded in the same way:
  - Two unsigned big-endian bytes with the element count.
  - One rectangle for each object.

### Vector, Rectangle, and Segment Encoding

Rectangles and segments are encoded as two-dimensional vectors:

- A segment sends its start vector and end vector.
- A rectangle sends its position vector and size vector.
- A vector sends four unsigned big-endian bytes for each coordinate.
