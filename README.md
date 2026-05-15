<p align="right">
  <strong>🇺🇸 English</strong> | <a href="README.es.md">🇦🇷 Español</a>
</p>

# DuckGame Recreation

<div align="center">

![C++](https://img.shields.io/badge/C++20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![POSIX Sockets](https://img.shields.io/badge/POSIX_Sockets-111827?style=for-the-badge)
![Multithreading](https://img.shields.io/badge/Multithreading-pthread-7c3aed?style=for-the-badge)
![SDL2](https://img.shields.io/badge/SDL2-173B6D?style=for-the-badge)
![Qt](https://img.shields.io/badge/Qt_Level_Editor-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![yaml-cpp](https://img.shields.io/badge/yaml--cpp-config-0f766e?style=for-the-badge)
![GoogleTest](https://img.shields.io/badge/GoogleTest-tests-4285F4?style=for-the-badge&logo=google&logoColor=white)

</div>

---

A real-time multiplayer Duck Game recreation built in C++ with a **server-authoritative architecture**, **custom TCP protocol**, **concurrent client handling**, synchronized match lifecycle management, and a hand-built 2D game simulation.

## Highlights

> Multiplayer backend infrastructure for a real-time game. The interesting part is not only rendering a Duck Game clone, but coordinating **sockets, threads, queues, game loops, protocol serialization**, and shared match state safely.

- **Server-authoritative real-time simulation**: clients send compact input commands; the dedicated server owns the game state, processes commands inside a fixed-rate loop, and broadcasts authoritative snapshots.
- **Per-client concurrent networking model**: every connected socket is wrapped by a virtual client with independent receiver and sender threads, separating blocking reads from outbound backpressure.
- **Thread-safe command and snapshot delivery**: receiver threads push decoded commands into a game-loop queue; game loops broadcast immutable shared messages into bounded per-client queues.
- **Synchronized lobby and match registry**: match creation, joining, starting, and cleanup are protected by a monitor to avoid race conditions across simultaneous clients.
- **Custom binary protocol over TCP**: lobby requests, input commands, replies, and game snapshots are serialized manually with explicit message types, big-endian numeric fields, and full-send/full-receive socket wrappers.
- **Graceful shutdown under failure**: RAII socket ownership, queue closing, thread joins, weak client queues, and expected disconnect exceptions keep server teardown predictable.

---

## What It Is

DuckGame Recreation is a multiplayer systems project built around a dedicated C++ server, an SDL2 client, and a Qt level editor.

The server is the **source of truth**. Clients do not simulate the match independently; they send player actions to the server, and the server advances the world, resolves collisions, applies commands, updates rounds and sets, and sends **compact state snapshots** back to the clients.

This makes the project a backend-heavy game architecture exercise: **networking, concurrency, synchronization, protocol design**, lifecycle management, and deterministic-ish state progression all sit on the hot path.

---

## Detailed Documentation

This README is intentionally focused on providing a quick overview. For deeper explanations, the full documentation is available here:

| Topic | Documentation |
| --- | --- |
| Technical architecture, game tree, collisions, and binary protocol | [Technical Documentation](documentation/technical-documentation.md) |
| Build/run instructions, server config, editor usage, lobby flow, and gameplay controls | [User Manual](documentation/user-manual.md) |
| Team organization, tooling, project difficulties, and course feedback | [Project Manual](documentation/project-manual.md) |

---

## Architecture Snapshot

The runtime is split into an **acceptor thread**, **per-client communication threads**, synchronized match resolution, and **one game loop per active match**.

```mermaid
%%{init: {
  "flowchart": { "rankSpacing": 32, "nodeSpacing": 24, "htmlLabels": true },
  "themeVariables": { "fontSize": "14px" }
}}%%
graph TD
    TCP["TCP Client Connection"]
    ACC["Acceptor Thread<br/>accepts sockets / reaps dead clients"]
    VC["VirtualClient<br/>owns socket + queues"]
    RX["Receiver Thread<br/>blocking read / decode protocol"]
    TX["Sender Thread<br/>blocking pop / encode protocol"]
    MON["GameMapMonitor<br/>mutex-protected match registry"]
    GL["GameLoop Thread<br/>30 FPS authoritative simulation"]
    CMD["BlockingQueue&lt;Command&gt;<br/>client inputs"]
    OUT["Bounded Send Queue<br/>server messages"]

    TCP --> ACC --> VC
    VC --> RX
    VC --> TX
    RX -->|"lobby requests"| MON
    MON -->|"join/start/create"| GL
    RX -->|"game inputs"| CMD --> GL
    GL -->|"snapshots/replies"| OUT --> TX --> TCP
```

<p align="center">
  <img src="documentation/img/secuencia.svg" alt="server-thread-sequence" width="850"/><br>
  <em style="color: #6a737d; font-size: 18px;">Thread sequence for accepting clients, resolving lobbies, and streaming game updates.</em>
</p>

---

## Concurrency Model

### Per-Connection Sender/Receiver Split

Each accepted socket becomes a **`VirtualClient`**. The virtual client starts **two independent threads**:

- **Receiver**: blocks on TCP reads, parses lobby or game messages, resolves the target match, and pushes commands to the match queue
- **Sender**: blocks on the outbound queue and writes serialized server messages to the socket

This keeps slow outbound clients from **blocking inbound command processing** and keeps blocking **`recv` calls isolated** from game-loop execution.

```mermaid
%%{init: {
  "flowchart": { "rankSpacing": 28, "nodeSpacing": 22, "htmlLabels": true },
  "themeVariables": { "fontSize": "14px" }
}}%%
graph LR
    S["ActiveSocket"]
    RX["Receiver<br/>recv lobby/game messages"]
    TX["Sender<br/>send replies/snapshots"]
    CQ["Game Command Queue"]
    SQ["Client Send Queue"]

    S --> RX
    S --> TX
    RX -->|"Command objects"| CQ
    SQ -->|"ServerMessage objects"| TX
```

### Blocking Queues and Backpressure

The project includes a custom **`BlockingQueue<T>`** implemented with **`std::mutex`**, **`std::condition_variable`**, bounded capacity, move-only payload support, and explicit **`close()` semantics**.

It is used in two different ways:

- **Input fan-in**: receiver threads push player commands into the game loop queue
- **Output fan-out**: game loops push snapshots into each connected client's bounded sender queue

Closed queues wake **blocked threads** and throw a **`ClosedQueue` exception**, allowing shutdown paths to unwind without busy-waiting or orphaning blocked threads.

### Match Registry Monitor

**`GameMapMonitor`** protects the shared map of matches with a **mutex**. Creation, joining, starting, and cleanup are **serialized** so that two clients cannot concurrently overfill a match, start an already-started game, or observe a partially-created game.

The monitor also performs match ID generation and cleanup of ended game loops, joining completed threads before erasing them.

---

## Authoritative Game Loop

Each active match runs in its own **`GameLoop` thread**.

The loop runs at **30 FPS** and follows a consistent frame pipeline:

1. Drain queued player commands from the thread-safe command queue
2. Execute commands against the authoritative `GameController`
3. Advance game objects and physics using frame delta time
4. Resolve collisions and lifecycle events
5. Build a `GameStatus` snapshot
6. Broadcast the snapshot to connected client queues
7. Sleep/yield through the frame timer to preserve the target tick rate

```mermaid
%%{init: {
  "flowchart": { "rankSpacing": 26, "nodeSpacing": 22, "htmlLabels": true },
  "themeVariables": { "fontSize": "14px" }
}}%%
graph TD
    T["Frame Start<br/>GameTimer delta"]
    D["Drain Command Queue<br/>popAll"]
    C["Execute Commands<br/>movement / shoot / interact / cheats"]
    U["Update Game Tree<br/>players / items / level"]
    P["Collision Manager<br/>ray casts / AABB objects"]
    S["Build GameStatus<br/>compact snapshot"]
    B["Broadcast<br/>weak queues / bounded push"]
    E["Frame End<br/>target 30 FPS"]

    T --> D --> C --> U --> P --> S --> B --> E --> T
```

---

## Custom TCP Protocol

The networking layer does not rely on JSON or text framing. Messages are **compact binary packets** with **explicit type bytes** and **fixed-size numeric fields**.

### Client to Server

- **Lobby messages**: create match, join match, start match, local player count, optional match ID
- **Game messages**: action ID plus local player selector

### Server to Client

- **Reply messages**: match ID, start flag, connected player count, assigned duck colors, optional error string
- **Game snapshots**: round/set/game flags, background ID, duck states, bullet segments, item states, terrain blocks, spawners, boxes, and explosions

The socket abstraction guarantees **full message transfer** by looping until the requested number of bytes has been sent or received. Numeric fields are converted with `htons`, `htonl`, `ntohs`, and `ntohl`, keeping the **wire format stable** across hosts.

The full packet layout is documented in the [technical documentation](documentation/technical-documentation.md).

```mermaid
%%{init: {
  "flowchart": { "rankSpacing": 25, "nodeSpacing": 20, "htmlLabels": true },
  "themeVariables": { "fontSize": "14px" }
}}%%
graph TD
    CM["ClientMessage"]
    DEC["ReceiveProtocol<br/>typed binary decode"]
    CMD["CommandFactory<br/>input to command object"]
    GAME["GameController"]
    STATUS["GameStatus"]
    ENC["SendProtocol<br/>typed binary encode"]
    SNAP["Client Snapshot"]

    CM --> DEC --> CMD --> GAME --> STATUS --> ENC --> SNAP
```

---

## Game Simulation Design

### GameObject Tree

The internal simulation is organized as a **tree of `GameObject` nodes**. The root **`GameController`** owns players and the current **`Level`**. Level-scoped entities are children of the level node, so starting a new round can replace the level subtree without tearing down persistent player state.

**Tree enter/exit events** are used to register and unregister collision objects automatically. This keeps physics bookkeeping close to lifecycle events instead of scattering registration calls across gameplay code.

<p align="center">
  <img src="documentation/img/GameTreeExample.svg" alt="game-object-tree" width="760"/><br>
  <em style="color: #6a737d; font-size: 18px;">GameObject tree structure used to reset level state between rounds.</em>
</p>

### Collision and Physics

The simulation includes a custom collision system:

- Ray casts for bullets and hit-scan interactions
- AABB-style collision resolution for moving rectangular objects
- Layer-based filtering for items, players, terrain, and interaction areas
- Event dispatch when objects collide, enter, or leave the tree

This keeps the server capable of producing authoritative state snapshots without depending on the client renderer.

---

## Patterns and Engineering Choices

- **Command pattern**: player inputs are decoded into command objects before they mutate the game state
- **Monitor pattern**: match registry operations are synchronized through `GameMapMonitor`
- **Producer/consumer queues**: receiver, sender, and game-loop threads communicate through blocking queues
- **RAII resource ownership**: sockets, threads, game objects, and match loops clean themselves up through destructors and explicit stop/join flows
- **Observer-style events**: tree lifecycle and collision events decouple object registration from object behavior
- **Factory pattern**: weapons, items, commands, and equippable objects are built through dedicated factories
- **Configuration-driven tuning**: maps, physics, match rules, armor, ducks, and weapons are loaded from YAML files

---

## Repository Structure

```text
server/          Dedicated server, lobby resolution, match monitor, game loop, commands, physics
client/          SDL2 client, rendering, input handling, menus, communication threads
common/          Shared sockets, protocols, messages, thread abstractions, math, synchronized containers
editor/          Qt level editor
config/          YAML gameplay configuration
maps/            YAML level definitions
assets/          Sprites, fonts, sounds, backgrounds, HUD assets
documentation/   Technical docs and architecture diagrams
tests/           GoogleTest target
```

---

## Build

The project targets Linux/POSIX APIs and uses CMake.

For installation details, runtime arguments, configuration file formats, editor usage, and gameplay controls, see the [user manual](documentation/user-manual.md).

```bash
cmake -S . -B build
cmake --build build
```

Optional build flags:

```bash
cmake -S . -B build -DCLIENT=ON -DSERVER=ON -DEDITOR=ON -DTESTS=ON
cmake --build build --target DuckGameDedicatedServer
cmake --build build --target DuckGame
cmake --build build --target DuckGameLevelEditor
cmake --build build --target DuckGameTests
```

---

## Status

Academic multiplayer systems project. The repository includes the dedicated server, SDL2 client, Qt level editor, shared protocol/socket layer, maps, configuration, assets, tests, and technical documentation.
