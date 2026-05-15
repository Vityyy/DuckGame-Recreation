# User Manual

## Supported Versions and Build Steps

The game supports Linux starting from Ubuntu 20.04 Focal Fossa.

## Installation

1. Install Git:

```bash
sudo apt update
sudo apt upgrade
sudo apt install git
```

2. Clone the repository:

```bash
git clone git@github.com:valentinbersi/TP_DuckGame_Grupo08.git
cd TP_DuckGame_Grupo08/
```

3. Run the installer:

```bash
./installer.sh
```

The installer installs the required dependencies, runs the tests to verify that the project works correctly, and installs the game. During execution, it may ask for the `sudo` password.

## Execution

Run the dedicated server:

```bash
DuckGameDedicatedServer [-h] [-c config_directory] [-m maps_directory] port
```

Run a client:

```bash
DuckGame [-h] [-r resources_directory] hostname port
```

Run the level editor:

```bash
DuckGameLevelEditor [-h] [-r resources_directory]
```

## Starting the Server

To run the server, use the first command from the execution section.

Arguments:

1. `-h` optional: shows help and exits without starting the server.
2. `-c config_directory` optional: directory containing the `config/` directory and its configuration files. If omitted, the server looks for `config/` in `/etc/DuckGame/`.
3. `-m maps_directory` optional: directory containing the maps that the server can load into matches. If omitted, the server looks for maps in `/etc/DuckGame/maps/`.
4. `port`: port where the server listens for client connections.

## Starting the Client

To run the client, use the second command from the execution section.

Arguments:

1. `-h` optional: shows help and exits without starting the client.
2. `-r resources_directory` optional: directory containing the `assets/` directory and its resource files. If omitted, the client looks for `assets/` in `/etc/DuckGame/`.
3. `hostname`: server hostname.
4. `port`: port where the server is listening for client connections.

## Starting the Level Editor

To run the editor, use the third command from the execution section.

Arguments:

1. `-h` optional: shows help and exits without starting the editor.
2. `-r resources_directory` optional: directory containing the `assets/` directory and its resource files. If omitted, the editor looks for `assets/` in `/etc/DuckGame/`.

## Server Manual

The `config` directory must use this structure:

```text
config/
  weapons/
    ak_47.yaml
    banana.yaml
    cowboy_pistol.yaml
    duel_pistol.yaml
    grenade.yaml
    laser_rifle.yaml
    magnum.yaml
    pew_pew_laser.yaml
    shotgun.yaml
    sniper.yaml
  armor.yaml
  duck.yaml
  match.yaml
  physics.yaml
  weapons.yaml
```

If the configuration directory passed as an argument does not have this structure, the server exits immediately with error code `1` and prints a message indicating the missing file.

### Configuration File Format

#### weapons/ak_47.yaml

- `ammo: [value]`
- `reach: [value]`
- `recoil:`
  - `x: [value]`
  - `y: [value]`
- `time between shoots: [value]`
- `min dispersion: [value]`
- `mid dispersion: [value]`
- `max dispersion: [value]`

#### weapons/banana.yaml

- `ammo: [value]`
- `reach: [value]`

#### weapons/cowboy_pistol.yaml

- `ammo: [value]`
- `reach: [value]`
- `dispersion: [value]`
- `recoil:`
  - `x: [value]`
  - `y: [value]`

#### weapons/duel_pistol.yaml

- `ammo: [value]`
- `reach: [value]`
- `dispersion: [value]`
- `recoil:`
  - `x: [value]`
  - `y: [value]`

#### weapons/grenade.yaml

- `ammo: [value]`
- `reach: [value]`
- `radius: [value]`
- `explosion time: [value]`

#### weapons/laser_rifle.yaml

- `ammo: [value]`
- `reach: [value]`
- `dispersion: [value]`
- `recoil:`
  - `x: [value]`
  - `y: [value]`
- `time between shoots: [value]`
- `ray angle: [value]`
- `bounces: [value]`

#### weapons/magnum.yaml

- `ammo: [value]`
- `reach: [value]`
- `dispersion: [value]`
- `recoil:`
  - `x: [value]`
  - `y: [value]`

#### weapons/pew_pew_laser.yaml

- `ammo: [value]`
- `dispersion: [value]`
- `recoil:`
  - `x: [value]`
  - `y: [value]`
- `min_reach: [value]`
- `max_reach: [value]`
- `rays per shot: [value]`

#### weapons/shotgun.yaml

- `ammo: [value]`
- `dispersion: [value]`
- `recoil:`
  - `x: [value]`
  - `y: [value]`
- `min reach: [value]`
- `max reach: [value]`
- `pellets per shot: [value]`
- `reload time: [value]`

#### weapons/sniper.yaml

- `ammo: [value]`
- `reach: [value]`
- `dispersion: [value]`
- `recoil:`
  - `x: [value]`
  - `y: [value]`
- `reload time: [value]`

#### armor.yaml

- `armor: [value]`
- `helmet: [value]`

#### duck.yaml

- `jump time: [value]`
- `acceleration: [value]`
- `air acceleration: [value]`
- `min speed: [value]`
- `max speed: [value]`
- `jump speed: [value]`
- `default hand item: [item name]`
- `default armor: [true/false]`
- `default helmet: [true/false]`

#### match.yaml

- `rounds: [value]`
- `points to win: [value]`

#### physics.yaml

- `gravity: [value]`

#### weapons.yaml

- `min spawn time: [value]`
- `max spawn time: [value]`

The `item name` field can be one of the following:

- `grenade`
- `ak-47`
- `duel pistol`
- `cowboy pistol`
- `magnum`
- `shotgun`
- `sniper`
- `helmet`
- `armor`
- `nothing`

After the server starts, it keeps running until `q` is entered through standard input. At that point, the server performs an orderly shutdown, ends running matches, and closes client connections.

## Level Editor Manual

First, run the editor as described in the execution section.

Once inside the editor, the screen shows five main areas:

1. A field for entering the desired map name.
2. A list of backgrounds provided by the editor.
3. A toolbar for selecting map elements: platform/tile, duck spawn, weapon/armor spawn, and boxes.
4. The grid representing the map.
5. The top `Map Options` menu, with `New Map`, `Save Map`, `Edit Map`, and `Clear All`.

![LevelEditorExplicacion.png](img/LevelEditorExplicacion.png)

The image highlights the five areas listed above.

### Adding Elements to the Map

Select an element from the toolbar and then left-click where you want to place it. You can click once or hold the mouse button and drag to add many elements quickly.

### Removing Elements from the Map

Right-click the element you want to remove. You can also hold right-click and drag to remove multiple elements.

### Moving Around the Map

To move around the map, drag the screen while holding left-click, with no toolbar element selected.

### Saving, Creating, and Editing Maps

After building a map, save it with `Save Map` in the `Map Options` menu or by pressing `CTRL+S`.

The `Map Options` menu also provides:

- `New Map`, or `CTRL+N`, to create a new map.
- `Edit Map`, or `CTRL+E`, to edit an existing map.
- `Clear All`, to remove every element from the map.

It is recommended to save maps in `/etc/DuckGame/maps`, so the server can load them and use them in game. This folder is created during installation. The server reads from it by default, but the location can be changed with the server arguments.

### Editor Controls

- Select or deselect an object to add: use the right-side toolbar.
- Add selected object to the map: left-click.
- Remove object from the map: right-click.
- New map: `CTRL+N`.
- Save map: `CTRL+S`.
- Load or edit map: `CTRL+E`.

## Lobby Manual

After starting the client, the lobby application opens.

The first menu has two options: `Play` to continue into the game flow, and `Exit` to close the application.

After pressing `Play`, a new screen lets the user choose how many local players will play, either `1` or `2`, and whether to create or join a match.

If the user creates a match, the client contacts the server and enters that match lobby. The host can start the match when ready.

If the user joins a match, they must enter a valid `MatchID` for a match that has not started yet. The user then waits in the lobby until the host starts the match.

If the `MatchID` is invalid or the match has already started, the user is informed so they can decide how to continue.

Once the host starts the match, every player currently connected to the lobby closes the lobby application and opens DuckGame.

## Gameplay

The gameplay is simple: players battle each other across multiple rounds using weapons found on the map. Rounds are grouped into sets, and each set lasts five rounds.

At the end of each set, the game shows how many rounds each player has won. The first player to reach ten rounds wins the match.

By default, each player can survive only one hit, regardless of the weapon. This makes the gameplay fast and chaotic.

Players can also:

- Play dead.
- Increase jump height by holding the jump key.
- Move sideways and flap in the air by repeatedly pressing the jump key.
- Pick up weapons and armor.

Each armor piece, helmet or chestplate, absorbs one extra hit.

### Game Controls

- Fullscreen: `F11`.

#### Player 1

- Movement: `WASD`.
- Jump: `SPACE`.
- Interact: `E`.
- Shoot: `G`.

#### Player 2

- Movement: arrow keys.
- Jump: `COMMA`.
- Interact: `PERIOD`.
- Shoot: `SLASH`.

#### Cheats

- `CTRL+1`: equip AK-47.
- `CTRL+2`: equip Shotgun.
- `CTRL+3`: equip Magnum.
- `CTRL+4`: equip Cowboy Pistol.
- `CTRL+5`: equip Duel Pistol.
- `CTRL+6`: equip Sniper.
- `CTRL+9`: equip Grenade.
- `CTRL+Y`: end round.
- `CTRL+U`: end match.
- `CTRL+I`: full ammo for the equipped weapon.
- `CTRL+O`: equip helmet in hands.
- `CTRL+P`: equip armor in hands.
