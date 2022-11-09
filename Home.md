# What is this ?
Arch is a C# based Archetype [Entity Component System](https://www.wikiwand.com/en/Entity_component_system) (ECS).  

Each Archetype stores their entities within 16KB sized chunks perfectly fitting into L1 Caches for maximum iteration performance.  
This technique has two main advantages, first of all it provides an great entity allocation speed and second it lowers the cache misses to the best possible minimum. 
Its incredible fast, especially for well architectured component structures. 

Supports .NetStandard 2.1, .Net Core 6 and 7.  
Since .NetStandard is supported, you may also use it with Unity. 

# Code Sample

Enough spoken, lets take a look at some code. Arch is bare minimum, easy to use and efficient. 
Lets say we want to create some game entities and make them move based on their velocity, sounds complicated ?  

Its not ! Arch does everything for you, you only need to define the entities and the logic.

```csharp
public class Game {

    public struct Position { public float x, y; }
    public struct Velocity { public float dx, dy; }
    
    // The entity structure and or filter/query
    public static Type[] archetype = { typeof(Position), typeof(Velocity) };
    
    public static void Main(string[] args) {
        
        var world = World.Create();
        var query = new QueryDescription{ All = archetype };  // Query all entities with Position AND Velocity components

        // Create entities
        for (var index = 0; index < 1000; index++) {

            var entity = world.Create(archetype);
            entity.Set(new Position{ x = 0, y = 0});
            entity.Set(new Velocity{ dx = 1, dy = 1});
        }

        // Query and modify entities 
        world.Query(in query, (ref Position pos, ref Velocity vel) => {
            pos.x += vel.dx;
            pos.y += vel.dy;
        });
    }
}
```

# Whats next ? 

Just start with the quickstart guide to get an first insight into the API, from there you can freely decide where to move next :) 
- https://github.com/genaray/Arch/wiki/Quickstart
- https://github.com/genaray/Arch/wiki/Performance-tipps
- https://github.com/genaray/Arch/wiki/Advanced-usage

# Roadmap

Theres still a lot to come ! 
https://github.com/users/genaray/projects/1

- Multithreaded Queries
- Pooled JobScheduler
- Structural changes
- Templates
...