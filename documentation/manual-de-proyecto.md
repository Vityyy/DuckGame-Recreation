# Manual de proyecto

## Organización general de trabajo

Siguiendo la recomendación de los correctores, el proyecto se dividió inicialmente en cuatro grandes áreas:

- Desarrollo del lobby y del editor de niveles usando Qt: Tomás Hevia.
- Desarrollo de la interfaz del cliente usando SDL, incluyendo animaciones, cámara y eventos: Camilo Sassone.
- Desarrollo de protocolos, hilos y testing: Andrés Eduardo Colina Madrid.
- Desarrollo de la lógica del juego dentro del servidor: Valentín Bersi.

Esta estructura guió la mayor parte del proyecto. A medida que avanzó el desarrollo, algunos integrantes ayudaron fuera de su área inicial porque varias partes del proyecto se volvieron más complejas de lo esperado. Eventualmente, las responsabilidades del servidor se dividieron más, mientras que los clientes gráficos pudieron mantenerse más aislados.

## Herramientas, tecnologías y documentación usada

- CLion se usó como IDE principal por su buen soporte para C y C++. Visual Studio Code también se usó como alternativa flexible gracias a su ecosistema de extensiones y opciones de configuración.
- `cpplint` y `cppcheck` se usaron mediante hooks de pre-commit. Ambas herramientas fueron útiles, aunque también generaron falsos positivos que a veces retrasaron el desarrollo.
- Clang Format se usó para mantener el proyecto legible y con formato consistente.
- El debugging se hizo con el debugger integrado de CLion y con una configuración de Visual Studio Code basada en GDB.
- Las principales referencias de C++ fueron [cppreference](https://en.cppreference.com/) y [cplusplus.com](https://cplusplus.com/). Para las librerías gráficas se usó la [documentación de Qt](https://doc.qt.io/) y el [tutorial de libSDL2pp](https://github.com/libSDL2pp/libSDL2pp-tutorial).

## Dificultades

### Físicas del juego

El equipo no tenía experiencia previa construyendo un sistema de físicas, por lo que esta fue una de las partes más desafiantes. La idea inicial era diseñar algo similar a un pequeño motor de físicas, pero la implementación final priorizó un alcance funcional y mantenible: colisiones de rectángulos y ray casting.

### Cámara del cliente gráfico

Los prototipos iniciales de cámara funcionaron bien. Sin embargo, a medida que se agregaron más objetos al juego, fue necesario reajustar la cámara para que todos los objetos renderizados se vieran correctamente.

### Instalador

El primer instalador funcionaba en versiones más nuevas de Ubuntu, pero no era compatible con la versión requerida por la consigna. Esto generó retrasos porque el entorno de instalación tenía problemas ajenos al núcleo del juego.

## Recomendación a la cátedra

La cursada resultó intensa pero disfrutable. Algunos temas se sintieron algo desactualizados; por ejemplo, herencia y polimorfismo ya se habían visto en materias anteriores. Al equipo le habría gustado ver más patrones de diseño, porque son especialmente útiles al trabajar en proyectos grandes como este.

También se recomendó que futuras ediciones del trabajo apunten a una versión más reciente del sistema operativo, ya que las distribuciones antiguas pueden introducir problemas de compatibilidad que no están relacionados con los objetivos de aprendizaje del proyecto.
