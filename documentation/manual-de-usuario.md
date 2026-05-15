# Manual de usuario

## Versiones soportadas y pasos de compilación

El juego es compatible con Linux a partir de Ubuntu 20.04 Focal Fossa.

## Instalación

1. Instalar Git:

```bash
sudo apt update
sudo apt upgrade
sudo apt install git
```

2. Clonar el repositorio:

```bash
git clone git@github.com:valentinbersi/TP_DuckGame_Grupo08.git
cd TP_DuckGame_Grupo08/
```

3. Ejecutar el instalador:

```bash
./installer.sh
```

El instalador instala las dependencias necesarias, corre los tests para verificar que el proyecto funcione correctamente e instala el juego. Durante la ejecución puede pedir la contraseña de `sudo`.

## Ejecución

Ejecutar el servidor dedicado:

```bash
DuckGameDedicatedServer [-h] [-c config_directory] [-m maps_directory] port
```

Ejecutar un cliente:

```bash
DuckGame [-h] [-r resources_directory] hostname port
```

Ejecutar el editor de niveles:

```bash
DuckGameLevelEditor [-h] [-r resources_directory]
```

## Cómo levantar el servidor

Para ejecutar el servidor, usar el primer comando de la sección de ejecución.

Argumentos:

1. `-h` opcional: muestra la ayuda y sale sin iniciar el servidor.
2. `-c config_directory` opcional: directorio que contiene el directorio `config/` y sus archivos de configuración. Si no se pasa, el servidor busca `config/` en `/etc/DuckGame/`.
3. `-m maps_directory` opcional: directorio con los mapas que el servidor puede cargar en las partidas. Si no se pasa, el servidor busca mapas en `/etc/DuckGame/maps/`.
4. `port`: puerto en el que el servidor escucha conexiones de clientes.

## Cómo levantar el cliente

Para ejecutar el cliente, usar el segundo comando de la sección de ejecución.

Argumentos:

1. `-h` opcional: muestra la ayuda y sale sin iniciar el cliente.
2. `-r resources_directory` opcional: directorio que contiene el directorio `assets/` y sus recursos. Si no se pasa, el cliente busca `assets/` en `/etc/DuckGame/`.
3. `hostname`: hostname del servidor.
4. `port`: puerto en el que el servidor escucha conexiones de clientes.

## Cómo levantar el editor de niveles

Para ejecutar el editor, usar el tercer comando de la sección de ejecución.

Argumentos:

1. `-h` opcional: muestra la ayuda y sale sin iniciar el editor.
2. `-r resources_directory` opcional: directorio que contiene el directorio `assets/` y sus recursos. Si no se pasa, el editor busca `assets/` en `/etc/DuckGame/`.

## Manual del servidor

El directorio `config` debe tener esta estructura:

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

Si el directorio de configuración pasado por argumento no tiene esta estructura, el servidor finaliza inmediatamente con código de error `1` y muestra un mensaje indicando el archivo faltante.

### Formato de los archivos de configuración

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

El campo `item name` puede tener una de estas opciones:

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

Una vez iniciado, el servidor se ejecuta hasta que se ingresa `q` por entrada estándar. En ese momento realiza un cierre ordenado, termina las partidas en ejecución y cierra las conexiones con los clientes.

## Manual de uso del editor de niveles

Primero, ejecutar el editor como se indica en la sección de ejecución.

Una vez dentro del editor, se ven cinco áreas principales:

1. Un espacio para ingresar el nombre deseado del mapa.
2. Una lista de backgrounds provistos por el editor.
3. Una barra de herramientas para seleccionar elementos del mapa: plataforma/tile, spawn de patos, spawn de armas/armaduras y cajas.
4. La grilla que representa el mapa.
5. El menú superior `Map Options`, con `New Map`, `Save Map`, `Edit Map` y `Clear All`.

![LevelEditorExplicacion.png](img/LevelEditorExplicacion.png)

La imagen resalta las cinco áreas mencionadas.

### Cómo agregar elementos al mapa

Seleccionar un elemento en la barra de herramientas y luego hacer click izquierdo donde se lo quiera colocar. También se puede mantener el click y arrastrar para agregar muchos elementos rápidamente.

### Cómo eliminar elementos del mapa

Hacer click derecho sobre el elemento que se quiere eliminar. También se puede mantener el click derecho y arrastrar para eliminar varios elementos.

### Cómo moverse por el mapa

Para moverse por el mapa, arrastrar la pantalla manteniendo click izquierdo sin tener seleccionado ningún elemento de la barra de herramientas.

### Cómo guardar, crear o editar un mapa

Una vez armado el mapa, se puede guardar con `Save Map` en el menú `Map Options` o presionando `CTRL+S`.

El menú `Map Options` también ofrece:

- `New Map`, o `CTRL+N`, para crear un mapa nuevo.
- `Edit Map`, o `CTRL+E`, para editar un mapa existente.
- `Clear All`, para eliminar todos los elementos del mapa.

Se recomienda guardar los mapas en `/etc/DuckGame/maps`, para que el servidor pueda cargarlos y mostrarlos en el juego. Esta carpeta se genera durante la instalación. El servidor lee desde esa carpeta por default, aunque la ubicación se puede cambiar con los argumentos del servidor.

### Controles del editor

- Seleccionar o deseleccionar objeto para agregar: barra lateral derecha.
- Agregar objeto seleccionado al mapa: click izquierdo.
- Eliminar objeto del mapa: click derecho.
- Nuevo mapa: `CTRL+N`.
- Guardar mapa: `CTRL+S`.
- Cargar o editar mapa: `CTRL+E`.

## Manual de uso del lobby

Después de ejecutar el cliente, se abre la aplicación del lobby.

El primer menú tiene dos opciones: `Play` para continuar hacia el flujo de juego y `Exit` para cerrar la aplicación.

Al presionar `Play`, aparece una pantalla donde el usuario elige cuántos jugadores locales van a jugar, `1` o `2`, y si quiere crear una partida o unirse a una existente.

Si el usuario crea una partida, el cliente se comunica con el servidor y entra al lobby de esa partida. El host puede iniciar la partida cuando quiera.

Si el usuario se une a una partida, debe ingresar un `MatchID` válido de una partida que todavía no haya empezado. Luego espera en el lobby hasta que el host inicie la partida.

Si el `MatchID` es inválido o la partida ya empezó, se informa al usuario para que decida cómo continuar.

Una vez que el host inicia la partida, a todos los jugadores conectados al lobby se les cierra la aplicación del lobby y se abre DuckGame.

## Dinámica del juego

La jugabilidad es simple: los jugadores combaten durante varias rondas usando armas tomadas del mapa. Las rondas se agrupan en sets, y cada set dura cinco rondas.

Al finalizar cada set, el juego muestra cuántas rondas ganó cada jugador. El primero en llegar a diez rondas gana la partida.

Por default, cada jugador resiste un solo ataque, independientemente del arma. Esto vuelve el gameplay rápido y caótico.

Además, el jugador puede:

- Hacerse el muerto.
- Aumentar la altura del salto manteniendo presionada la tecla de salto.
- Moverse hacia los lados y aletear en el aire presionando repetidamente la tecla de salto.
- Tomar armas y armaduras.

Cada pieza de armadura, casco o pechera, absorbe un ataque extra.

### Controles del juego

- Fullscreen: `F11`.

#### Jugador 1

- Movimiento: `WASD`.
- Salto: `SPACE`.
- Interactuar: `E`.
- Disparo: `G`.

#### Jugador 2

- Movimiento: flechas de dirección.
- Salto: `COMMA`.
- Interactuar: `PERIOD`.
- Disparo: `SLASH`.

#### Cheats

- `CTRL+1`: equipar AK-47.
- `CTRL+2`: equipar Shotgun.
- `CTRL+3`: equipar Magnum.
- `CTRL+4`: equipar Cowboy Pistol.
- `CTRL+5`: equipar Duel Pistol.
- `CTRL+6`: equipar Sniper.
- `CTRL+9`: equipar Grenade.
- `CTRL+Y`: finalizar ronda.
- `CTRL+U`: finalizar partida.
- `CTRL+I`: munición completa para el arma equipada.
- `CTRL+O`: equipar casco en las manos.
- `CTRL+P`: equipar armadura en las manos.
