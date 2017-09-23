## Baku
Baku is an Entity Component System (ECS) framework written in Ruby. It is loosely modeled after the [Artemis](https://code.google.com/archive/p/artemis-framework/) ECS framework. Baku works nicely with the [Gosu](https://www.libgosu.org/index.html) game engine, but is intended to be generic enough to be used with any project that has a game loop.

## Why ECS?
The Entity Component System approach has a number of benefits that can accelerate game development dramatically. It turns out to be a great way to model a game world, providing a great deal of flexibility and encouraging good code organization practices.

ECS frameworks are built around the software engineering principle of favoring **composition over inheritance**. In order to share behavior between different game objects in an ECS, we give them both an instance of the same specialized component rather than having them share the same inherited parent class. This is a much more flexible approach because it completely sidesteps situations where you might end up in the ["deadly diamond of death"](https://en.wikipedia.org/wiki/Multiple_inheritance#The_diamond_problem) situation that can happen with multiple-inheritance.

ECS frameworks also offer an intuitive way to **separate logic from data** that arises naturally from how ECS is structured. In general, you'll want your Components to only contain data (and maybe some helper functions to shape it), while your Systems should only contain logic.

More coming soon...