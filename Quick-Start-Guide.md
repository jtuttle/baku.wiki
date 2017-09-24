This example walks you through creating a simple Gosu game window with a single Entity that can be moved with the keyboard and has a sprite that is drawn to the screen.

## Installing Gosu and Baku

If you haven't already, you can install Gosu and Baku with bundler by adding them both to your `Gemfile` and running `bundle` or by simply running:

```
gem install gosu
gem install baku
```

## Create the Game Window

Create an empty Gosu game window in a file called `quick_start.rb` by extending `Gosu::Window` and implementing the `initialize`, `update`, and `draw` methods. Make sure to require both `gosu` and `baku` at the top.

```
require 'gosu'
require 'baku'

class QuickStart < Gosu::Window
  def initialize
    super 640, 480
    self.caption = "Quick Start"
    
  end
  
  def update

  end
  
  def draw

  end
end

QuickStart.new.show
```

Before continuing, open your terminal and make sure your empty game window loads by navigating to the folder with `quick_start.rb` and running:

```
$ ruby quick_start.rb
```
You should see a black 640 x 480 window pop up with the title "Quick Start".

## Creating the World

In your `initialize` method, create a Baku::World instance.

```
def initialize
  ...

  @world = Baku::World.new
end
```

Now call `@world.update` in your `update` method and `@world.draw` in your `draw` method:

```
def update
  @world.update
end

def draw
  @world.draw
end
```

## Creating an Entity

Now that we have a World object, we can use it to create our first Entity by calling `World#create_entity`:

```
def initialize
  ...

  @world = Baku::World.new
  entity = @world.create_entity
end
```

This is a completely empty Entity object. Right now it has no Components and we have not yet created any Systems to process it. Let's create our Components first.

## Creating Components

Components store the data that defines the behavior of an Entity. To create a Component, we need to override `Baku::Component`. First, create `transform_component.rb` to store the position of your Entity in 2D space:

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

Next, create a `SpriteComponent` in `sprite_component.rb` to store the sprite of your Entity so that it can be drawn to the screen:

```
class SpriteComponent < Baku::Component
  attr_accessor :texture

  def initialize(texture)
    super()

    @texture = texture
  end
end
```

Let's go back and add these components to our Entity. First, you'll need to make sure you require them in `quick_start.rb`:

```
require_relative 'transform_component.rb'
require_relative 'sprite_component.rb'
```

Now add the `TransformComponent` and give our Entity x and y coordinates of `(100, 100)`:

```
def initialize
  ...
  entity = @world.create_entity
  entity.add_component(TransformComponent.new(100, 100))
end
```

Add the `SpriteComponent` and give it any image you want. [OpenGameArt](https://opengameart.org/) is a great place to find a sprite if you don't have anything handy.

```
def initialize
  ...
  entity = @world.create_entity
  entity.add_component(TransformComponent.new(100, 100))
  entity.add_component(SpriteComponent.new(Gosu::Image.new("my_sprite.png"),))
end
```

More coming soon...