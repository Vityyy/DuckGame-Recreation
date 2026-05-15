<p align="right">
  <a href="README.md">🇺🇸 English</a> | <strong>🇦🇷 Español</strong>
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

Recreación multijugador de Duck Game construida en C++ con **arquitectura autoritativa del servidor**, **protocolo TCP custom**, **manejo concurrente de clientes**, gestión sincronizada del ciclo de vida de partidas y una simulación 2D construida desde cero.

## Puntos destacados

> Infraestructura backend multijugador para un juego en tiempo real. Lo interesante no es solo renderizar un clon de Duck Game, sino coordinar **sockets, threads, colas, game loops, serialización de protocolo** y estado compartido de partidas de forma segura.

- **Simulación en tiempo real autoritativa del servidor**: los clientes envían comandos de input compactos; el servidor dedicado posee el estado del juego, procesa comandos dentro de un loop a tasa fija y transmite snapshots autoritativos.
- **Modelo de red concurrente por cliente**: cada socket conectado se envuelve en un cliente virtual con threads independientes de recepción y envío, separando las lecturas bloqueantes de la contrapresión de salida.
- **Entrega thread-safe de comandos y snapshots**: los threads receptores insertan comandos decodificados en la cola del game loop; los game loops transmiten mensajes compartidos inmutables en colas acotadas por cliente.
- **Lobby y registro de partidas sincronizado**: la creación, unión, inicio y limpieza de partidas están protegidos por un monitor para evitar race conditions entre clientes simultáneos.
- **Protocolo binario custom sobre TCP**: solicitudes de lobby, comandos de input, respuestas y snapshots del juego se serializan manualmente con tipos de mensaje explícitos, campos numéricos en big-endian y wrappers de socket con garantía de transferencia completa.
- **Apagado ordenado ante fallos**: propiedad RAII de sockets, cierre de colas, joins de threads, colas débiles de clientes y excepciones de desconexión esperada mantienen el apagado del servidor predecible.

---

## Qué es

DuckGame Recreation es un proyecto de sistemas multijugador construido alrededor de un servidor dedicado en C++, un cliente SDL2 y un editor de niveles en Qt.

El servidor es la **fuente de verdad**. Los clientes no simulan la partida de forma independiente; envían acciones del jugador al servidor, y el servidor avanza el mundo, resuelve colisiones, aplica comandos, actualiza rondas y sets, y envía **snapshots de estado compactos** de vuelta a los clientes.

Esto convierte al proyecto en un ejercicio de arquitectura de juego con fuerte carga en el backend: **networking, concurrencia, sincronización, diseño de protocolo**, gestión del ciclo de vida y progresión de estado determinista son todos parte del hot path.

---

## Documentación Detallada

Este README está intencionalmente enfocado en dar un vistazo rápido. Para explicaciones más profundas, la documentación completa está disponible aquí:

| Tema | Documentación |
| --- | --- |
| Arquitectura técnica, árbol de objetos, colisiones y protocolo binario | [Documentación Técnica](documentation/documentacion-tecnica.md) |
| Instrucciones de build/ejecución, configuración del servidor, uso del editor, flujo de lobby y controles | [Manual de Usuario](documentation/manual-de-usuario.md) |
| Organización del equipo, herramientas, dificultades del proyecto y feedback de la materia | [Manual de Proyecto](documentation/manual-de-proyecto.md) |

---

## Vista General de la Arquitectura

El runtime se divide en un **thread aceptador**, **threads de comunicación por cliente**, resolución sincronizada de partidas y **un game loop por partida activa**.

```mermaid
%%{init: {
  "flowchart": { "rankSpacing": 32, "nodeSpacing": 24, "htmlLabels": true },
  "themeVariables": { "fontSize": "14px" }
}}%%
graph TD
    TCP["Conexión TCP del Cliente"]
    ACC["Acceptor Thread<br/>acepta sockets / limpia clientes muertos"]
    VC["VirtualClient<br/>posee socket + colas"]
    RX["Receiver Thread<br/>lectura bloqueante / decodifica protocolo"]
    TX["Sender Thread<br/>pop bloqueante / codifica protocolo"]
    MON["GameMapMonitor<br/>registro de partidas protegido por mutex"]
    GL["GameLoop Thread<br/>simulación autoritativa a 30 FPS"]
    CMD["BlockingQueue&lt;Command&gt;<br/>inputs del cliente"]
    OUT["Cola de Envío Acotada<br/>mensajes del servidor"]

    TCP --> ACC --> VC
    VC --> RX
    VC --> TX
    RX -->|"solicitudes de lobby"| MON
    MON -->|"join/start/create"| GL
    RX -->|"inputs del juego"| CMD --> GL
    GL -->|"snapshots/respuestas"| OUT --> TX --> TCP
```

<p align="center">
  <img src="documentation/img/secuencia.svg" alt="server-thread-sequence" width="850"/><br>
  <em style="color: #6a737d; font-size: 18px;">Secuencia de threads para aceptar clientes, resolver lobbies y transmitir actualizaciones del juego.</em>
</p>

---

## Modelo de Concurrencia

### División Sender/Receiver por Conexión

Cada socket aceptado se convierte en un **`VirtualClient`**. El cliente virtual inicia **dos threads independientes**:

- **Receiver**: bloquea en lecturas TCP, parsea mensajes de lobby o juego, resuelve la partida destino e inserta comandos en la cola de la partida
- **Sender**: bloquea en la cola de salida y escribe mensajes del servidor serializados al socket

Esto evita que clientes lentos **bloqueen el procesamiento de comandos entrantes** y mantiene las **llamadas bloqueantes de `recv` aisladas** de la ejecución del game loop.

```mermaid
%%{init: {
  "flowchart": { "rankSpacing": 28, "nodeSpacing": 22, "htmlLabels": true },
  "themeVariables": { "fontSize": "14px" }
}}%%
graph LR
    S["ActiveSocket"]
    RX["Receiver<br/>recibe mensajes de lobby/juego"]
    TX["Sender<br/>envía respuestas/snapshots"]
    CQ["Cola de Comandos del Juego"]
    SQ["Cola de Envío del Cliente"]

    S --> RX
    S --> TX
    RX -->|"objetos Command"| CQ
    SQ -->|"objetos ServerMessage"| TX
```

### Blocking Queues y Contrapresión

El proyecto incluye una **`BlockingQueue<T>`** custom implementada con **`std::mutex`**, **`std::condition_variable`**, capacidad acotada, soporte de payload move-only y semántica explícita de **`close()`**.

Se usa de dos formas distintas:

- **Fan-in de entrada**: los threads receptores insertan comandos del jugador en la cola del game loop
- **Fan-out de salida**: los game loops insertan snapshots en la cola acotada de envío de cada cliente conectado

Las colas cerradas despiertan los **threads bloqueados** y lanzan una **excepción `ClosedQueue`**, permitiendo que los caminos de apagado se desenreden sin busy-waiting ni threads bloqueados huérfanos.

### Monitor del Registro de Partidas

**`GameMapMonitor`** protege el mapa compartido de partidas con un **mutex**. La creación, unión, inicio y limpieza se **serializan** para que dos clientes no puedan llenar concurrentemente una partida, iniciar un juego ya iniciado u observar una partida creada parcialmente.

El monitor también realiza la generación de IDs de partida y la limpieza de game loops terminados, haciendo join de los threads completados antes de eliminarlos.

---

## Game Loop Autoritativo

Cada partida activa corre en su propio **thread `GameLoop`**.

El loop corre a **30 FPS** y sigue un pipeline de frame consistente:

1. Vaciar comandos del jugador encolados desde la cola thread-safe
2. Ejecutar comandos contra el `GameController` autoritativo
3. Avanzar objetos del juego y física usando el delta de tiempo del frame
4. Resolver colisiones y eventos de ciclo de vida
5. Construir un snapshot `GameStatus`
6. Transmitir el snapshot a las colas de clientes conectados
7. Dormir/ceder a través del temporizador de frame para mantener la tasa objetivo

```mermaid
%%{init: {
  "flowchart": { "rankSpacing": 26, "nodeSpacing": 22, "htmlLabels": true },
  "themeVariables": { "fontSize": "14px" }
}}%%
graph TD
    T["Inicio de Frame<br/>delta GameTimer"]
    D["Vaciar Cola de Comandos<br/>popAll"]
    C["Ejecutar Comandos<br/>movimiento / disparo / interacción / cheats"]
    U["Actualizar Árbol de Objetos<br/>jugadores / items / nivel"]
    P["Collision Manager<br/>ray casts / objetos AABB"]
    S["Construir GameStatus<br/>snapshot compacto"]
    B["Transmitir<br/>colas débiles / push acotado"]
    E["Fin de Frame<br/>objetivo 30 FPS"]

    T --> D --> C --> U --> P --> S --> B --> E --> T
```

---

## Protocolo TCP Custom

La capa de red no depende de JSON ni de framing de texto. Los mensajes son **paquetes binarios compactos** con **bytes de tipo explícito** y **campos numéricos de tamaño fijo**.

### Cliente a Servidor

- **Mensajes de lobby**: crear partida, unirse a partida, iniciar partida, cantidad de jugadores locales, ID de partida opcional
- **Mensajes de juego**: ID de acción más selector de jugador local

### Servidor a Cliente

- **Mensajes de respuesta**: ID de partida, flag de inicio, cantidad de jugadores conectados, colores de pato asignados, string de error opcional
- **Snapshots del juego**: flags de ronda/set/juego, ID de fondo, estados de patos, segmentos de balas, estados de items, bloques de terreno, spawners, cajas y explosiones

La abstracción de socket garantiza la **transferencia completa del mensaje** iterando hasta que se hayan enviado o recibido la cantidad de bytes solicitada. Los campos numéricos se convierten con `htons`, `htonl`, `ntohs` y `ntohl`, manteniendo estable el **formato en la red** entre hosts.

El layout completo de los paquetes está documentado en la [documentación técnica](documentation/documentacion-tecnica.md).

```mermaid
%%{init: {
  "flowchart": { "rankSpacing": 25, "nodeSpacing": 20, "htmlLabels": true },
  "themeVariables": { "fontSize": "14px" }
}}%%
graph TD
    CM["ClientMessage"]
    DEC["ReceiveProtocol<br/>decodificación binaria tipada"]
    CMD["CommandFactory<br/>input a objeto comando"]
    GAME["GameController"]
    STATUS["GameStatus"]
    ENC["SendProtocol<br/>codificación binaria tipada"]
    SNAP["Snapshot del Cliente"]

    CM --> DEC --> CMD --> GAME --> STATUS --> ENC --> SNAP
```

---

## Diseño de la Simulación del Juego

### Árbol de GameObjects

La simulación interna está organizada como un **árbol de nodos `GameObject`**. El **`GameController`** raíz posee los jugadores y el **`Level`** actual. Las entidades con alcance de nivel son hijos del nodo de nivel, por lo que iniciar una nueva ronda puede reemplazar el subárbol del nivel sin destruir el estado persistente de los jugadores.

Los **eventos de entrada/salida del árbol** se usan para registrar y desregistrar objetos de colisión automáticamente. Esto mantiene la contabilidad de física cerca de los eventos de ciclo de vida en lugar de dispersar llamadas de registro por todo el código de gameplay.

<p align="center">
  <img src="documentation/img/GameTreeExample.svg" alt="game-object-tree" width="760"/><br>
  <em style="color: #6a737d; font-size: 18px;">Estructura del árbol de GameObjects usada para resetear el estado del nivel entre rondas.</em>
</p>

### Colisiones y Física

La simulación incluye un sistema de colisiones custom:

- Ray casts para balas e interacciones hit-scan
- Resolución de colisiones estilo AABB para objetos rectangulares en movimiento
- Filtrado por capas para items, jugadores, terreno y áreas de interacción
- Despacho de eventos cuando los objetos colisionan, entran o salen del árbol

Esto mantiene al servidor capaz de producir snapshots de estado autoritativos sin depender del renderer del cliente.

---

## Patrones y Decisiones de Ingeniería

- **Patrón Command**: los inputs del jugador se decodifican en objetos comando antes de mutar el estado del juego
- **Patrón Monitor**: las operaciones del registro de partidas se sincronizan a través de `GameMapMonitor`
- **Colas productor/consumidor**: los threads receptor, sender y game loop se comunican a través de blocking queues
- **Propiedad RAII de recursos**: sockets, threads, objetos del juego y loops de partidas se limpian a través de destructores y flujos explícitos de stop/join
- **Eventos estilo Observer**: los eventos de ciclo de vida del árbol y colisiones desacoplan el registro de objetos de su comportamiento
- **Patrón Factory**: armas, items, comandos y objetos equipables se construyen a través de factories dedicadas
- **Configuración por archivos**: mapas, física, reglas de partida, armaduras, patos y armas se cargan desde archivos YAML

---

## Estructura del Repositorio

```text
server/          Servidor dedicado, resolución de lobby, monitor de partidas, game loop, comandos, física
client/          Cliente SDL2, renderizado, manejo de input, menús, threads de comunicación
common/          Sockets compartidos, protocolos, mensajes, abstracciones de threads, math, contenedores sincronizados
editor/          Editor de niveles en Qt
config/          Configuración de gameplay en YAML
maps/            Definiciones de niveles en YAML
assets/          Sprites, fuentes, sonidos, fondos, assets de HUD
documentation/   Documentación técnica y diagramas de arquitectura
tests/           Target de GoogleTest
```

---

## Build

El proyecto apunta a APIs Linux/POSIX y usa CMake.

Para detalles de instalación, argumentos de ejecución, formatos de archivos de configuración, uso del editor y controles de gameplay, ver el [manual de usuario](documentation/manual-de-usuario.md).

```bash
cmake -S . -B build
cmake --build build
```

Flags de build opcionales:

```bash
cmake -S . -B build -DCLIENT=ON -DSERVER=ON -DEDITOR=ON -DTESTS=ON
cmake --build build --target DuckGameDedicatedServer
cmake --build build --target DuckGame
cmake --build build --target DuckGameLevelEditor
cmake --build build --target DuckGameTests
```

---

## Estado

Proyecto académico de sistemas multijugador. El repositorio incluye el servidor dedicado, cliente SDL2, editor de niveles en Qt, capa compartida de protocolo/socket, mapas, configuración, assets, tests y documentación técnica.
