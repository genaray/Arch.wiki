# Manual component registration

Unfortunately, C# has some limitations when it comes to determining byte sizes of generic or managed structs and classes. Therefore it can often happen that an error is thrown when trying to use a component.

To work around such errors, the user can register components himself.

```csharp
public struct ManagedStruct{ public List<int> SomeInts{ get; set; } }

// Register
var componentType = new ComponentType(ComponentRegistry.Size-1, typeof(ManagedStruct), 8, false); // 8 = Size in bytes of the managed struct.
ComponentRegistry.Add(componentType);

// Or
ComponentRegistry.Add<ManagedStruct>();

// Use
var entity = world.Create(new ManagedStruct());
```

# Non-Generic API

Almost every generic API has a type-based alternative. This can be used in cases where the types are not known at compile time. However, these APIS are somewhat slower than their generic variant and might also generate garbage. The different variants can be mixed as well. All the `Entity`-API is also mirrored by the `World`. 

```csharp
// Create an entity by an array of components instead of generics
var archetype = new ComponentType[]{ typeof(Position), typeof(Velocity), ... };
var entity = world.Create(archetype);

entity.Add(in object cmp);                             // Adds a component to an entity, non generic
entity.AddRange(in object[] components);               // Adds a list of components to an entity
entity.AddRange(in List<object> components);           // Adds a list of components to an entity
entity.Remove(in Type cmpType);                        // Remove a component
entity.RemoveRange(in Type[] componentTypes);          // Remove a list of components
entity.RemoveRange(in List<Type> componentTypes);      // Remove a list of components
entity.Get(in Type cmpType);                           // Get ref to a component
entity.GetRange(in Type[] componenTypes);              // Get ref to a list of components
entity.GetRange(in List<Type> componenTypes);          // Get ref to a list of components
entity.Set(in object cmp);                             // Set component
entity.SetRange(in object[] components);               // Set multiple components
entity.SetRange(in List<object> components);           // Set multiple components
entity.Has(in Type cmpType);                           // Checks if type of component exists on the entity
entity.HasRange(in Type[] componentTypes);             // Checks if types exists on entity
entity.HasRange(in List<Type> componentTypes);         // Checks if types exists on entity
```
> [!NOTE]
> The generic variants are faster and more efficient, you should favor those whenever possible!

# Entity References

In some cases, you may want to reference entities among themselves.
Instead of an `Entity` you should refer to an `EntityReference` instead. This references an entity and also stores a version to check if the original entity still exists. 

```csharp
using var world = World.Create();

var entity = world.Create(_entityGroup);
var reference = world.Reference(entity);  // This should be stored in your component ( entity.Reference() is also available. )

// Checks if the entity is the same as before by comparing the version and its id
if(reference.IsAlive()) {
    var cmps = reference.Entity.Get(...);
}     
```    

# Events

Events are awesome, you can easily and efficiently hack into the API and execute logic when an entity is created, destroyed or modified. Arch supports this, but since not everyone wants this (because it affects efficiency somewhat), it is hidden behind a preprocessor flag.
You can enable events with the "#define EVENTS" flag and an Arch fork.

```csharp
#define EVENTS

world.SubscribeEntityCreated((in Entity entity) => ...);    // Listen for entity creation events
world.SubscribeEntityDestroyed((in Entity entity) => ...);  // Listen for entity destruction events

world.SubscribeComponentAdded((in Entity entity, ref Position _) => ...);    // Listen for newly added components
world.SubscribeComponentSet((in Entity entity, ref Position _) => ...);      // Listen for newly set components
world.SubscribeComponentRemoved((in Entity entity, ref Position _) => ...);  // Listen for newly removed components
```

# Command Buffers

Entity creation, deletion, and structural changes can potentially happen during a query or entity iteration. 
However, one must be careful about this, changes to entities during a query can easily lead to unexpected behavior. A destruction or structural change leads to a copy to another archetype and the current slot is replaced by another entity. This must always be expected. Depending on when and how you perform these operations in a query, this can lead to problems or not be noticed at all.

The are several ways to bypass the problem mentioned above, like [custom enumeration or source-generated querys](https://github.com/genaray/Arch/wiki/Query-techniques#custom-enumeration).
Sometimes, it makes sense to record operations and later transfer them to the world.   
For this reason, command buffers exist.

```csharp
var entity = world.Create<Transform, Rotation, int>();                                                               // Entity in world.
var bufferedEntity = commandBuffer.Create(new ComponentType[] {typeof(Transform), typeof(Rotation), typeof(int) });  // Later also generic overloads to get rid of arrays. 
        
// Records operations on the existing entity.
commandBuffer.Set(entity, new Transform{ X = 20, Y = 20});
commandBuffer.Add(entity, new Ai());
        
// Records operations on the buffered entity. 
commandBuffer.Set(bufferedEntity, new Transform{ X = 20, Y = 20});
commandBuffer.Add(bufferedEntity, new Ai());

// Transfers them into the world and deletes all recorded commands afterwards. 
commandBuffer.Playback(world, dispose = true);
```

Buffers are threadsafe and very fast, perfect for such scenarios. They can and should always be reused! :) 