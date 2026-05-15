# Project Manual

## Work Organization

Following the reviewers' recommendation, the project was initially divided into four major work areas:

- Lobby and level editor development using Qt: Tomas Hevia.
- SDL client interface development, including animations, camera behavior, and input events: Camilo Sassone.
- Protocols, threads, and testing: Andres Eduardo Colina Madrid.
- Server-side game logic: Valentin Bersi.

This structure guided most of the project. As development progressed, some team members helped outside their initial area because several parts of the project became more complex than expected. Eventually, the server responsibilities were split further, while the two graphical clients remained more isolated from each other.

## Tools, Technologies, and References

- CLion was used as the main IDE because it provides strong support for C and C++ development. Visual Studio Code was also used as a flexible alternative thanks to its extension ecosystem and configuration options.
- `cpplint` and `cppcheck` were used through pre-commit hooks. Both were useful, although they also produced false positives that sometimes slowed development.
- Clang Format was used to keep the project readable and consistently formatted.
- Debugging was done with CLion's built-in debugger and a GDB-based Visual Studio Code setup.
- The main C++ references were [cppreference](https://en.cppreference.com/) and [cplusplus.com](https://cplusplus.com/). For graphical libraries, the team used the [Qt documentation](https://doc.qt.io/) and the [libSDL2pp tutorial](https://github.com/libSDL2pp/libSDL2pp-tutorial).

## Difficulties

### Game Physics

The team had no previous experience building a physics system, so this became one of the largest challenges. The original goal was to design something close to a small physics engine, but the final implementation prioritized a functional and maintainable scope: rectangle collisions and ray casting.

### Graphical Client Camera

Early camera prototypes worked well. As more objects were added to the game, the camera needed repeated adjustments so that every rendered object remained visible and framed correctly.

### Installer

The first installer worked on newer Ubuntu versions, but it was not compatible with the Ubuntu version required by the course. This caused delays because the installation environment had issues outside the core scope of the game itself.

## Course Feedback

The course was intense but enjoyable. Some topics felt slightly outdated; for example, inheritance and polymorphism had already been covered in earlier programming courses. The team would have liked to see more design patterns, because they are especially useful when working on larger projects like this one.

The team also recommended that future editions of the assignment target a more recent operating system version, since older distributions can introduce compatibility problems that are unrelated to the learning goals of the project.
