Arch is an archetype ecs. An archetype ecs groups entities with the same set of components in tightly packed arrays for the fastest possible iteration performance. 
This has no direct effect on its API useage or the way you develop your game. But understanding the internal structure can help you to improve your game performance even more. 
However it has an big impact on the internal structures being used and is the secret to its incredible performance. 

# Archetype

An archetype manages all entities with a common set of components. Like the world is used to manage ALL entities, the archetype is only used to manage a specific set of entities... all entities with the same component structure. The world stores those archetypes and acesses them to iterate, create, update and remove entities. 

```csharp
// Creates one entity, one archetype where all entities with Position and Velocity will be stored
var archetype = new []{ typeof(Position), typeof(Velocity) };
var entity = world.Create(archetype);                            

// Creates another entity, another archetype where all entities with Position, Velocity AND Rotation will be stored
var secondArchetype = new []{ typeof(Position), typeof(Velocity), typeof(Rotation) } ; 
var secondEntity = world.Create(secondArchetype);
```

You may probably now ask : `"Why do this create two seperate archtypes ? Both entities share position and velocity, so they could be stored together."`... Shared subsets of component do NOT matter... all what matters is the exact structure of an entity. Why is that ? Because this way we can utilize the cache during iterations, however explaining this would probably break the scope of this documentation. 

# Chunks

Chunks are where the entities and their components are stored. They utilize dense packed contiguous arrays ( [SoA](https://www.wikiwand.com/en/AoS_and_SoA#:~:text=Structure%20of%20arrays%20(SoA)%20is,one%20parallel%20array%20per%20field.) ) to store and acess entities with the same group of components. Its internal arrays are always 16KB in total, this is intended since 16kb fits perfectly into the L1 CPU Cache which gives us insane iteration speeds. 

The internal structure simplified looks like this...
```
Chunk
[
    [Entity, Entity, Entity],
    [Position, Position, Position],
    [Velocity, Velocity, Velocity]
    ...
]
```

This way they are fast to (de)allocate which also reduces memory useage to a minimum. 
Each archetype contains multiple chunks and will create and destroy chunks based on worlds need. 

# Archetype and Chunk usage

Arch gives you acess to the internal structures aswell. You will mostly do not need this feature, however it can be usefull to leverage the performance, writing custom queries or add new features. 

```csharp
var archetypes = world.Archetypes;  // Returns direct acess to all archetypes of the world
var chunks = archetypes[0].Chunks   // Returns direct acess to all chunks of a archetype
 
world.GetArchetypes(in queryDescription, myArchetypeList);  // Fills all archetypes fitting the query description into the passed list
world.GetChunks(in queryDescription, myChunkList);          // Fills all chunks fitting the query description into the passed list

var query = world.Query(in queryDescription);               // Creates a query
query.GetArchetypeIterator();                               // Returns iterator, iterating over only valid archetypes fitting the query
query.GetChunkIterator();                                   // Returns iterator, iterating over only valid chunks fitting the query
```

Acessing or using those methods, you will have the power to extend the features of this lib and acess its underlaying foundation. It can be used for e.g. : 
- Writing custom queries
- Implementing different iteration techniques
- Serialisation
- Multithreading 
- SIMD
- Code generation


Lets take a look at how the `world.Query` methods are implemented using that raw acess of archetypes and chunks.

```csharp
// Inside the world
[MethodImpl(MethodImplOptions.AggressiveInlining)]
public void Query(in QueryDescription queryDescription, ForEach forEntity)
{
    var query = Query(in queryDescription);
    foreach (ref var chunk in query.GetChunkIterator())
    {
        var chunkSize = chunk.Size;
        ref var entityFirstElement = ref ArrayExtensions.DangerousGetReference(chunk.Entities);

        for (var entityIndex = 0; entityIndex < chunkSize; entityIndex++)
        {
            ref readonly var entity = ref Unsafe.Add(ref entityFirstElement, entityIndex);
            forEntity(entity);
        }
    }
}
```

With the power of acessing `Archetype` and `Chunk` directly from the world, you could easily write such high performance queries yourself. Great ! Isnt it ? :)  
Lets look at an small example of how you could utilize those features. 

Lets say we want to iterate over every second entity with a `Position` component, since we dont wanna update ALL of them every tick. Well, you could do this easily like this e.g.

```csharp
var queryDesc = new QueryDescription{ All = { typeof(Position) }};
var query = world.Query(in queryDesc); // Get all chunks for entities with a position component

foreach(ref var chunk in query.GetChunkIterator()){

    // Acess the position component array and loop over each position
    var positions = chunk.GetArray<Position>();
    for (var entityIndex = 0; entityIndex < chunk.Size; entityIndex+=2){ // <- Always skip one entity
    
        ref var pos = ref positions[entityIndex];
        pos.x++;
        pos.y++;

        Console.WriteLine($"{pos.x}/{pos.y}");
    }
}
```

# How to avoid pitfalls

Since `Archetype` and `Chunk` do give you raw acess to the underlaying memory and foundation, there are some actions which should be avoided.
- Adding/Removing entities directly to `Archetype` and `Chunk`, use always the `World` for this 
- Trimming or moving the internal arrays and hashmaps