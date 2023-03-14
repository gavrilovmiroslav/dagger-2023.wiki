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

    Pong pong; // << important!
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
When you run the game now, try out your controls. They should lead to player movements!

## Ball Movement

Our ball needs to hold a 2D vector representing its speed.

```cpp
struct Ball
{
    geometry::Vec2 speed;
};
```
We can directly move onto our `BallMovementSystem`, where we're doing the same thing as above but instead of `Player` and `KeyBindings`, we're using `Ball`:

```cpp
struct BallMovementSystem
	: public ecs::System
	, public MutAccessGroupStorage<Ball, Position>
{
	void on_tick() override
	{
		for (auto&& [entity, ball, pos] : access_storage().each())
		{
			pos.xy += ball.speed * Time::delta_time();
		}
	}
};
```
We need to now fix two things: first, we need to actually add the `Ball` parameters to the spawned entity:

```cpp
auto ball = spawn()
    .with<Sprite>(ecs::no_entity)
    .with<SpriteAnimation>(Spritesheet::get_by_name("pong/ball"))
    .with<Position>(geometry::Vec2{ 300, 100 })
    .with<Visibility>(true)
    .with<Ball>(geometry::Vec2{ 100, 0 })        // NEW!
    .done();
```
Secondly, let's add the `BallMovementSystem` to the `Pong` constructor:

```cpp
Pong()
{
    auto& engine = Engine::get_instance();
    engine.use<PlayerControlsSystem>();
    engine.use<BallMovementSystem>();
}
```
Running now, we should see the ball (slowly) move towards the right. It will, however, pass through everything and exit the screen. We need some...

## Physics

With physics, we will be using signal dispatching, but first we need to add the component that will serve as our signals:

```cpp
struct PadCollisionSignal {};     // EMPTY FOR NOW!
```
The system dealing with this has it in its signature:

```cpp
struct PhysicsSystem
	: public ecs::System
	, public AccessGroupStorage<Player, Position>
	, public AccessGroupStorage<Ball, Position>
	, public SignalEmitter<PadCollisionSignal>      // NEW!
{
	using QueryPlayers = AccessGroupStorage<Player, Position>;
	using QueryBalls = AccessGroupStorage<Ball, Position>;
}
```
We will need a method to intersect our pad and our ball, meaning that we want to look into [AABB collisions](https://en.wikipedia.org/wiki/Minimum_bounding_box#Axis-aligned_minimum_bounding_box). Here's a simple implementation of such a method:

```cpp
Bool intersects(const geometry::Vec2& pad_center, const geometry::Vec2& ball_center)
{
    static constexpr const int pad_width = 11;
    static constexpr const int pad_height = 32;
    static constexpr const int ball_radius = 16;

    const geometry::Vec2 circle_distance{
        abs(ball_center.x - pad_center.x),
        abs(ball_center.y - pad_center.y)
    };

    if (circle_distance.x > (pad_width + ball_radius)) { return false; }
    if (circle_distance.y > (pad_height + ball_radius)) { return false; }

    if (circle_distance.x <= pad_width) { return true; }
    if (circle_distance.y <= pad_height) { return true; }

    const auto dx = circle_distance.x - pad_width;
    const auto dy = circle_distance.y - pad_height;
    const auto corner_distance = dx * dx + dy * dy;

    return corner_distance <= ball_radius * ball_radius;
}
```
With that, we can write our `on_tick` too:

```cpp
void on_tick() override
{
    for (auto&& [ball_entity, ball, pos] : QueryBalls::access_storage().each())
    {
        for (auto&& [player_entity, pad] : QueryPlayers::access_storage().each())
        {
            if (intersects(pad.xy, pos.xy))
            {
                emit(PadCollisionSignal{});
            }
        }
    }
}
```
If we add a quick `printf`, we can make sure that the system actually works, and our collisions are happening! Great, now we need to reflect the balls back. This is a part of their movement, so we should put it in that system. We'll make it aware of the `PadCollisionSignal` by making the system a `SignalProcessor`. It has a virtual member function `virtual void process_signal(T& signal)` that we will fill in.

```cpp
struct BallMovementSystem
    : public ecs::System
    , public MutAccessGroupStorage<Ball, Position>
    , public SignalProcessor<PadCollisionSignal>       // NEW!
{
    virtual void process_signal(PadCollisionSignal& signal)
    {}
    
    // REST HERE
}
```
When we receive an event, our system doesn't really have a way to react to a single ball (given that we queried all the components!). We need that entity in the signal, so let's add it:

```cpp
struct PadCollisionSignal {
    ecs::Entity ball;      // NEW
    ecs::Entity pad;       // NEW
};
```
When we dispatch a new signal, we need to feed this info in now, so let's go to the `PhysicsSystem` and make it so:

```cpp
if (intersects(pad.xy, pos.xy, 16))
{
    emit(PadCollisionSignal{ player_entity, ball_entity });
}
```
With that done, we have to now fetch our component by id, which has its own accessor, and then we can finish the BallMovementSystem.

```cpp
struct BallMovementSystem
    : public ecs::System
    , public MutAccessGroupStorage<Ball, Position>
    , public MutAccessComponentById<Ball>             // NEW!
    , public SignalProcessor<PadCollisionSignal>
{
    virtual void process_signal(PadCollisionSignal& signal)
    {
        auto& ball = MutAccessComponentById<Ball>::get(signal.ball);
        ball.speed.x *= -1;
    }

    void on_tick() override
    {
        for (auto&& [entity, ball, pos] : access_storage().each())
        {
            pos.xy += ball.speed * Time::delta_time();
        }
    }
};
```
The basics of the game are now there! The pads work, but the ball is quite boring. Let's see what we can do about that...