# Documentación técnica

## Diagramas del servidor

### Diagrama de clases de los threads

![ServerClass.png](./img/ServerClass.svg)

### Diagrama de secuencia de los threads

![secuencia.png](./img/secuencia.svg)

### Diagrama de clases del juego

![UMLGame](./img/GameClassDiagram.svg)

## Organización interna del juego

Internamente, el juego está organizado como un árbol de nodos `GameObject`. Cada `GameObject` tiene una referencia a su padre y a sus hijos. Los hijos se identifican con un nombre único, que también conocen dentro del árbol.

En esta implementación, la raíz del árbol es un `GameController`. Este objeto se encarga de controlar las rondas, los sets y los jugadores que participan en la partida.

Durante una ejecución, el árbol puede verse así:

![GameTree](./img/GameTreeExample.svg)

Como se ve en el diagrama, el `GameController` tiene como hijos a los jugadores y a un nodo `Level`. El nodo `Level` contiene todos los objetos que no persisten entre rondas. Al iniciar una nueva ronda, se elimina el `Level` actual junto con todos sus hijos y se lo reemplaza por un nuevo subárbol de nivel.

### Utilidades del árbol

- Si un `Object2D` tiene como padre a otro `Object2D`, se mueve siguiendo a su padre y su posición pasa a ser relativa a este.
- Cada vez que un `GameObject` entra o sale del árbol, se disparan los eventos `TreeEntered` y `TreeExited`. Esto permite que los nodos reaccionen ante cambios en su subárbol.
- Todos los objetos dentro del paquete `GameObjects` tienen un método `updateInternal` para tareas internas del framework. Por ejemplo, un `GameObject` puede actualizar a sus hijos sin que cada subclase tenga que repetir esa lógica en su propio `update`. Fuera del paquete, los objetos que heredan de estas clases no necesitan preocuparse por actualizar hijos o aplicarse gravedad manualmente.

### Colisiones

`GameController` cuenta con un `CollisionManager`. Cada vez que un objeto entra o sale del árbol, el controller lo registra o desregistra del collision manager si corresponde.

Cuando `GameController::update` se ejecuta, llama a `CollisionManager::processCollisions`.

Primero, el collision manager recorre todos los ray casts generados y registra colisiones contra los objetos que escanean. Luego cada ray cast procesa sus colisiones. Los ray casts disparan un evento `Collision` con el primer objeto con el que colisionan, permitiendo saber si hubo impacto y contra qué objeto.

Después de procesar los ray casts, el collision manager procesa los `CollisionObject`. Un `CollisionObject` puede detectar otros `CollisionObject`, pero no detecta ray casts.

Para resolver colisiones entre dos `CollisionObject`, el sistema usa un algoritmo de ray casting estilo AABB. En resumen, dispara un rayo desde el centro del rectángulo en movimiento en la dirección de su velocidad. Luego intersecta ese rayo con los ejes formados por los lados del rectángulo objetivo. Según qué colisión ocurre primero, se determina si el rectángulo colisionó y dónde debe posicionarse para no atravesar el otro objeto.

Una vez detectada la colisión, se dispara un evento `Collision` indicando con qué objeto se colisionó. Además, si la colisión se produce contra el lado inferior del rectángulo, se activa la flag `onGround` del `PhysicsObject`.

## Formato de archivos y protocolo

El protocolo usado es binario. Tiene cuatro formas principales de mensaje según la etapa y la dirección de la comunicación.

## Cliente a servidor

### Mensaje de lobby

Los mensajes de lobby se envían en este orden:

- Un byte literal `0x0`, indicando que es un mensaje de tipo `Lobby`.
- Un byte literal indicando el tipo de request:
  - `NEWMATCH` (`0x0`)
  - `JOINMATCH` (`0x1`)
  - `STARTMATCH` (`0x2`)
- Un byte sin signo indicando la cantidad de jugadores locales: `1` o `2`.
- Dos bytes sin signo en big-endian para indicar el `matchID`, salvo que la request sea `NEWMATCH`.

### Mensaje de juego

Los mensajes enviados desde el cliente gráfico SDL usan este formato:

- Un byte literal `0x1`, indicando que es un mensaje de tipo `Game`.
- Un byte literal indicando el input presionado, desde `0x0` hasta `0x1E`, incluyendo los inputs de cheats que maneja el cliente.
- Un byte indicando el jugador local: `1` para el jugador uno, `2` para el jugador dos.

![Client-Game.png](./img/Client-Game.png)

## Servidor a cliente

### Respuesta de lobby

Cuando el servidor responde una request de lobby, envía:

- Un byte literal `0x2`, indicando que es un mensaje de tipo `Reply`.
- Dos bytes sin signo en big-endian con el `matchID`. Si la request no pudo resolverse, el `matchID` es `0`.
- Un byte sin signo indicando si la partida empezó: `1` si empezó, `0` en caso contrario.
- Un byte sin signo indicando la cantidad de jugadores conectados actualmente a la partida.
- Dos bytes sin signo separados con los IDs de color del jugador uno y del jugador dos. Estos IDs se usan para diferenciar los colores de los patos.
- Un array de bytes con el mensaje de error si el `matchID` es `0`. Primero se envía el tamaño del array en dos bytes sin signo en big-endian y luego los bytes del string, sin terminador nulo.

### Snapshot de estado de juego

Cuando el servidor envía el estado actual del juego, también llamado `GameStatus` o snapshot, envía:

- Un byte literal `0x1`, indicando que es un mensaje de tipo `Game`.
- Un byte sin signo indicando si terminó la ronda: `0` si no terminó, `1` si terminó.
- Un byte sin signo indicando si terminó el set: `0` si no terminó, `1` si terminó.
- Un byte sin signo indicando si terminó la partida: `0` si no terminó, `1` si terminó.
- Un byte sin signo con el ID del fondo de la partida.
- Una serie de datos asociados a cada jugador:
  - Dos bytes sin signo en big-endian con la cantidad de entradas `DuckData`.
  - Un byte sin signo con el ID del jugador.
  - Un byte sin signo indicando la dirección hacia la que mira el jugador.
  - Un byte sin signo representando el arma equipada.
  - Dos bytes sin signo en big-endian con la cantidad de segmentos de balas disparadas en el frame actual, seguidos por cada segmento.
  - Dos bytes sin signo en big-endian representando las flags de cada jugador.
  - Cuatro bytes sin signo en big-endian indicando la cantidad de rondas ganadas por el jugador.
  - El rectángulo que representa la posición y dimensiones del jugador.
- Una lista de entradas `ItemData`:
  - Dos bytes sin signo en big-endian indicando el largo de la lista.
  - Un byte sin signo con el ID del ítem o arma.
  - El rectángulo asociado al ítem.
- Listas de bloques, cajas, explosiones e item spawns. Cada lista se codifica igual:
  - Dos bytes sin signo en big-endian indicando la cantidad de elementos.
  - Un rectángulo asociado a cada objeto.

### Codificación de vectores, rectángulos y segmentos

Los rectángulos y segmentos se codifican como vectores bidimensionales:

- Un segmento envía su vector de inicio y su vector de fin.
- Un rectángulo envía su vector de posición y su vector de tamaño.
- Un vector envía cuatro bytes sin signo en big-endian por cada coordenada.
