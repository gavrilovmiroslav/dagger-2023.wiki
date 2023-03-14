Let's create a simple game to get started. We're going to write a simple **pong** game. Just for the sake of simplicity, we'll do it all in one file, although this is a practice that won't scale well for larger projects. It works great for a "hello world" example.

## Start with Components

We want to make a two-player game. The keyword here is "player". As soon as we realize we need something specific, we'll make a rule out of making a structure from it, even if it ends up being empty.

```cpp
struct Player {};
```
We know that we'll have to have a "ball" in the game, so let's create one for that as well.

```cpp
struct Ball {};
```
Our players will play the game on the keyboard, and have two keys each. This means we'll have to have some sort of "key binding" for their specific up and down keys.

```cpp
struct KeyBindings
{
    KeyCode up;
    KeyCode down;
};
```
Now we can go and start out crafting our (very static) game:

```cpp
struct Pong : public Game 
{
    Pong()
    {
        auto& engine = Engine::get_instance();
    }

    void on_start() override
    {
    }
};
``` 
We need to set this struct up in the `main` function:

```cpp
int main(int argc, char* argv[])
{
    auto& engine = Engine::get_instance();
    engine.configure("dagger.ini", argc, argv);
    engine.setup<Default2D>();

    // we only need to create an object here for it to connect to the game instance
    Pong pong;
    engine.run();

    return 0;
}
```

## Startup and Data

We should now fill up the `on_start` member function of the `Pong` class. It needs to setup our starting scene and state.

```cpp
void on_start() override
{
    auto player_left = spawn()
        .with<Player>()
        .with<KeyBindings>(KeyCode::KEY_W, KeyCode::KEY_S)
        .done();

    auto player_right = spawn()
        .with<Player>()
        .with<KeyBindings>(KeyCode::KEY_W, KeyCode::KEY_S)
        .done();

    auto ball = spawn()
        .with<Ball>()
        .done();
}
```
If you run the game now, nothing will be changed compared to before adding this, so let's change that. Let's look at our data now.

First off, in `textures.yaml`, we'll include our two pictures (already in the `data/pong` folder):

```yaml
- pong/pad.png
- pong/ball.png
```
Then we add spritesheets (even though they have only a single sprite in this one) in `spritesheets.yaml`:

```yaml
- pong/ball.png.spritesheet.yaml
- pong/pad.png.spritesheet.yaml
```
Lastly, let's fill those two files out. First, the `ball.png.spritesheet.yaml`:

```yaml
texture: pong/ball.png
dimensions: [1, 1]
sprites:
    - clip: [0, 0, 32, 32]
      pivot: [0.5, 0.5]
      scale: [1, 1]
```

Afterwards, we can do the `pad.png.spritesheet.yaml`:

```yaml
texture: pong/pad.png
dimensions: [1, 1]
sprites:
    - clip: [0, 0, 22, 64]
      pivot: [0.5, 0.5]
      scale: [1, 1]
```
We have all of our data setup now, so we can reach for it from the code:

```cpp
    auto player_left = spawn()
        .with<Player>()
        .with<Sprite>(ecs::no_entity)
        .with<SpriteAnimation>(Spritesheet::get_by_name("pong/pad"))
        .with<Position>(geometry::Vec2{ 50, 300 })
        .with<Visibility>(true)
        .with<KeyBindings>(KeyCode::KEY_W, KeyCode::KEY_S)
        .done();

    auto player_right = spawn()
        .with<Player>()
        .with<Sprite>(ecs::no_entity)
        .with<SpriteAnimation>(Spritesheet::get_by_name("pong/pad"))
        .with<Position>(geometry::Vec2{ 750, 300 })
        .with<Visibility>(true)
        .with<KeyBindings>(KeyCode::KEY_UP, KeyCode::KEY_DOWN)
        .done();

    auto ball = spawn()
        .with<Sprite>(ecs::no_entity)
        .with<SpriteAnimation>(Spritesheet::get_by_name("pong/ball"))
        .with<Position>(geometry::Vec2{ 300, 100 })
        .with<Visibility>(true)
        .done();
```
Running the game now, you should see something like this:

![First Pong Screenshot](https://user-images.githubusercontent.com/2606844/225073066-93adad3e-11e2-4bc8-bfba-6e663a5827ec.png)

## Why does this render?

We never issued a render call, so what happened to change our output?

The engine already has a number of systems working in the background, just waiting for your data to be packed in a proper way. For example, the sprite rendering system is waiting for any object that has a `Position`, `Sprite`, and `Visibility` component. As soon as all three are present, the camera is rolling!

## Player Controls

```cpp
struct PlayerControlsSystem
	: public ecs::System
{};
```
To get the player controls to work, we need to work at the intersection of `Players`, `KeyBindings` that they use and the `Position` of their pads. We need to add that **access** to our system:

```cpp
struct PlayerControlsSystem
	: public ecs::System
        , public MutAccessGroupStorage<Player, KeyBindings, Position>
{};
```
We will be checking for whether the keys are pressed _every frame_, for which the systems have a useful method to fill, called `on_tick`. We need to fetch the current `KeyState`, and then loop through all the queried tuples:

```cpp
void on_tick() override
{
    const auto& keys = KeyState::get();
    for (auto&& [entity, bindings, pos] : access_storage().each())
    {
    }
}
```
Inside the loop, we'll take care of checking for the player's up and down key, and moving the pad around:

```cpp
void on_tick() override
{
    const auto& keys = KeyState::get();
    for (auto&& [entity, bindings, pos] : access_storage().each())
    {
        auto dy = 200.0f * Time::delta_time();
        if (keys.is_down(bindings.up))
	{
	    pos.xy.y -= dy;
	}
	else if (keys.is_down(bindings.down))
	{
	    pos.xy.y += dy;
	}
    }
}
```
With systems, all the logic we have is working _for all entities_ that satisfy some criteria, and this simplifies the logic greatly! Let's add this system in, in the constructor of `Pong`:

```cpp
Pong()
{
    auto& engine = Engine::get_instance();
    engine.use<PlayerControlsSystem>();
}
```
When you run the game now, try out your controls. I think they should lead to player movements!