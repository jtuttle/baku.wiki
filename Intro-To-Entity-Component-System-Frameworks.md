## Motivation

A common pattern in game development is having a piece of data that needs to operated on by a variety of different systems. For instance, the position of the player may be used for input handling, calculating AI behavior, determining collision, rendering the player sprite, and more in a single iteration of the game loop. You could handle this by putting the logic that performs these operations in the same place and passing the player position around, but this could easily lead to coupling between pieces of your game logic that don't need to know about one another.

ECS frameworks provide a very natural way to delineate these boundaries and decouple a game's data from the logic that operates on it. In Baku (and many other ECS frameworks), the state of your game world is entirely contained in Components. These Components are attached to Entities, which represent objects in your game and are essentially only necessary to bundle sets of Components together. The logic of the game is placed in Systems, which will perform their operations on any Entity that possesses a particular set of Components.

## Advantages 

### Composition Over Inheritance

ECS frameworks are built around the software engineering principle of favoring [Composition Over Inheritance](https://en.wikipedia.org/wiki/Composition_over_inheritance). This means that behavior can be assigned to an Entity by adding the desired set of modular Components rather than having it inherit from the correct parent class. This is a much more flexible approach because it completely sidesteps situations where you might end up in the ["deadly diamond of death"](https://en.wikipedia.org/wiki/Multiple_inheritance#The_diamond_problem) situation that can happen with multiple-inheritance.

### Serialization

Coming soon...

### Single Responsibility Principle

Coming soon...

### Concurrency

Coming soon...

## Drawbacks

Coming soon...

