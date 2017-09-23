## Quick Start

Create Components to hold the data that represents an entity by overriding `Baku::Component` and calling `super()` in the constructor. In a pure ECS approach, Components should contain only data. The example Component below stores the x and y coordinates of an entity in a 2D space. See the [[Components]] section for more details.

```
class TransformComponent < Baku::Component
  attr_accessor :x, :y

  def initialize(x, y)
    super()

    @x = x
    @y = y
  end
end
```

Create systems to contain your game logic by overriding `Baku::System` and calling `super()` to specify the Components that an entity must possess in order for it to be processed by the System. The example System below will only operate on entities that possess both a `TransformComponent` and a `VelocityComponent`. You will also need to specify whether the System should be run during the `:update` or `:draw` loop. See the [[Systems]] section for more details.

```
class MovementSystem < Baku::System
  def initialize
    super([TransformComponent, VelocityComponent], :update)
  end

  def process_entity(entity, transform, velocity)
    transform.x += velocity.x
    transform.y += velocity.y
  end
end
```

In your game initialization logic, create a `Baku::World` instance and register any systems you want to use. In the below example, we register our example `MovementSystem` from above and create an Entity with the Components that will cause it to be processed by the system. See the [[World]] section for more details.

```
def game_initialization
  @world = Baku::World.new
  @world.add_system(MovementSystem.new)

  entity = @world.create_entity
  entity.add_component(TransformComponent)
  entity.add_component(VelocityComponent)
end
```

In your game's update and draw loops, call the `Baku::World` instance's `#update` and `#draw` methods. If possible, you'll likely want to keep track of the milliseconds between frames and pass that to the `#update` method if you're planning to use the ECS for anything that needs it, such as sprite animation frame timing.

```
def game_update_loop
  @world.update(delta_ms)
end

def game_draw_loop
  @world.draw
end
```