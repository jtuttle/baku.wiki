## Motivation

A common pattern in game development is having a piece of data that needs to operated on by a variety of different systems. For instance, the position of the player may be used for input handling, determining AI behavior, handling collision, rendering the player sprite, and more in a single iteration of the game loop. You could handle this by putting the logic that performs these operations in the same place and passing the player position around, but this could easily lead to coupling between pieces of your game logic that don't need to know about one another.

ECS frameworks provide a very natural way to delineate these boundaries and decouple a game's data from the logic that operates on it. In Baku (and many other ECS frameworks), the state of your game world is entirely contained in Components. These Components are attached to Entities, which represent objects in your game and are essentially only necessary to bundle sets of Components together. The logic of the game is placed in Systems, which will perform their operations on any Entity that possesses a particular set of Components.

## Advantages 

### Composition Over Inheritance

ECS frameworks are built around the software engineering principle of favoring [Composition Over Inheritance](https://en.wikipedia.org/wiki/Composition_over_inheritance). This means that behavior can be assigned to an Entity by adding the desired set of modular Components rather than having it inherit from the correct parent class. This is a much more flexible approach because it completely sidesteps situations where you might end up in the ["deadly diamond of death"](https://en.wikipedia.org/wiki/Multiple_inheritance#The_diamond_problem) situation that can happen with multiple-inheritance.

### Serialization

Since ECS frameworks maintain a nice separation of game data from logic, it is very easy to take a snapshot of your game state by serializing Components. This is extremely useful when saving or loading a player's game and also when dealing with networking.

### Single Responsibility Principle

The separation of game logic into Systems that operate on certain subsets of Components helps enforce the [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle), another important tenet of software engineering. This simply means that classes are written to perform a single task. It helps to keep class sizes small, which makes them easier to read and maintain.

### Concurrency

Although the order in which you run your Systems is often important, there may be subsets of Systems that can operate in parallel. You could conceivably gain a performance boost by running sets of systems in parallel as long as they operate on different sets of data and don't have any ordering constraints. Baku does not implement any form of concurrency and simply runs your systems in parallel.

More coming soon...

## Drawbacks

Coming soon...

