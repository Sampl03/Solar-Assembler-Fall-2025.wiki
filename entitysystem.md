# The Entity System

The Entity System was engineered to solve the problem of framework elements holding direct references to other items. Such references are only known to their holders, making it difficult to update a node if referred to by a large amount of nodes, or by an unknown node type. Any extension which does not expose its references would therefore cause trouble.

References are instead modelled as edges in a directed graph through the `EntityHandle` class, with nodes being descendants of `ModelEntity`, both registered within an `EntityManager` instance which itself belongs to an `IContext` instance.

The system is implemented in the `Solar.EntitySystem` library (`sentsys.dll`) and makes use of `internal` properties and methods to keep implementing classes reasonably locked into the system.

## Context Interface

The `IContext` interface (`IContext.cs`) does not define any members, and is simpler an interface that indicates a class is meant to hold one or more entity managers.

Entities are able to refer to their context via their reference to their owning manager.

In the framework, the `Program` class implements the `IContext` class, and entities expect their context to be a Program.

---

## Classes

### `ModelEntity`

This abstract class must be inherited from to participate in the entity system, and it is therefore the parent class of all data model entities.

#### Life Cycle

A `ModelEntity` first starts in an uninitialised state, where it does not belong to a manager yet (called its **owning table**).\
This state can also be referred to as the "template" state, which is relevant to the concept of [unique entities](#iuniqueentity)

To be used within the entity system, the entity must be initialised within a manager through the `bool Initialise(EntityManager)` method. 
This method will return false if the entity is not in the "uninitialised" state.

Finally, when it is no longer needed, the entity should call `bool Invalidate()`

#### Validity Checking
The validity of the entity can be verified via its `bool GuardValidity(bool)` method, which will automatically verify the entity state and call `bool OnValidityGuard()`.

`GuardValidity` must not be overridden by subclasses, as the `EntityManager` will not use derived implementations.\
Additional validation behaviour should be added by overriding `OnValidityGuard` instead

#### Invalidation
A model entity can invalidate itself or be invalidated by the entity manager when there no longer are any handles pointing to it.

It is the responsibility of the programmer handling handle exchanges to make sure that an entity that does not expect to be invalidated is not invalidated by its handle count dropping to zero.\
However, most such behaviour is already handled by internal framework code.

Calling `bool Invalidate()` will invalidate the entity if and only if it's in the "initialised" state, returning `false` otherwise. It will also call `void OnInvalidated()`

Just like `GuardValidity`, `Invalidate` should not be overriden by subclasses, as the `EntityManager` will not use derived implementations.\
Any cleanup code (e.g. expressions invalidating subexpressions, fragments releasing chunks, etc.) should be added by overriding `OnInvalidated` instead.

#### Model Entity Extension Methods

An entity is not directly aware of its handles. Behaviour linking the two is implemented by the entity manager through extensions classes in `EntityExtensions` in `EntityManager.cs`.

These methods perform validity checks and wraps onto internal manager methods:
| Extension Method | Manager Method |
|---|---|
| `EntityHandle<THandle> GetHandle<THandle>()` | `bool TryCreateHandle<THandle>(ModelEntity, out EntityHandle<THandle>?)` |
| `int GetHandleCount()` | `int GetHandleCount(ModelEntity)` |
| `bool GetEntityMaximalReplacementType(ModelEntity, out Type)` | `bool GetEntityMaximalReplacementType(ModelEntity, out Type)` |
| `bool CanReplaceWith<TOld, TNew>(TNew)` | `bool CanReplaceEntityWith(ModelEntity, ModelEntity)` |
| `bool ReplaceWith<TOld, TNew>(TNew)` | `bool ReplaceEntity(ModelEntity, ModelEntity)` |

---

### `EntityHandle`

This sealed class represents a typed entity handle (i.e. graph edge), and inherits from `EntityHandleBase` (for non-generic handle).

It should be used for any references to model entities that are not meant to be temporary (such as parameter passing).

Entities should be disposed of by calling `void Dispose()`, which may also called by the destructor if an entity was not properly disposed of and no longer is pointed to by anything

A handle has a maximal type and can hold any referent which is at most the maximal type (e.g. an `EntityHandle<Expression<T>>` can hold a `LiteralExpr<T>` reference, but not a `Section` reference).

When `ReplaceWith` is called on an entity, all handles pointing to it will be modified to point to the new entity instead, via the `ReplaceReferent` method, **provided that they are compatible**.\
If an entity is replaced with another and at least one handle cannot hold such a reference, this is an error.

---

### `EntityManager`
This class is the core of the entity system, acting as the central repository gluing entities and their handles.

#### Maximal Type
An entity manager is created with a maximal type it can store, which is checked dynamically against entities when they are registered with the manager.

An entity manager may merge with another compatible manager. Entities that inherit from [`IUniqueEntity`](#iuniqueentity) will be merged on equivalence, instead of throwing a uniqueness error.

#### Public API
The manager exposes public functions mainly centered around entity search, and can also return its containing `IContext` instance and maximal type

| Search Function | Description |
|---|---|
| `int GetEntityCount()` | Returns the number of valid entities registered to this table |
| `IEnumerable<TEntity> SearchEntities<TEntity>(Func<TEntity, bool>?)` | Returns all valid entities of type `TEntity` where the predicate parameter returns true |
| `IEnumerable<ModelEntity> SearchEntities(Func<ModelEntity, bool>?)` | Non-generic version of the above which does not narrow the search by type |
| `IUniqueEntity? FindEquivalentEntity(IUniqueEntity template)` | Searches for an entity equivalent to the specified template, returning it if it exists |

`EntityManager` inherits from [`IMergeable`](#imergeable)

### Internal API
Every other feature of the manager API is internal, revolving around
- Entity (de)registration
- Entity replacement
- Handle creation and removal
- Cleanup

There is also the `int GetHandleCount(ModelEntity)` function, which is called by `ModelEntity.GetHandleCount`

#### Entity Registration and Deregistration
Registration is done through `bool RegisterEntity(ModelEntity)`, which is called by `ModelEntity.Initialise`.

It verifies that the entity is compatible with the maximal type, that it doesn't already belong to the manager, as well as verifying uniqueness for [`IUniqueEntity`](#iuniqueentity) entities.

Deregistration is done through `bool UnregisterEntity(ModelEntity)` which is called by `ModelEntity.Invalidate`.

It verifies that the entity belongs to the manager, and throws an exception if there are still valid handles pointing to the entity.

#### Entity Replacement
Replacement is the process of swapping one entity with another.

The method `bool GetEntityMaximalReplacementType(ModelEntity, out Type?)`, called from `ModelEntity.GetMaximalReplacementType`, finds the type of the most specific handle, which is the most generic type an entity may be replaced by.\
If the maximal replacement type is not compatible to the manager's maximal type, or the entity does not belong to the manager, it returns `false`

The method `bool CanReplaceEntityWith(ModelEntity, ModelEntity)`, called from `ModelEntity.CanReplaceWith(ModelEntity)`, returns `true` only if the follow conditions are met:
- Both entities and valid and registered
- Both entities belong to the same manager
- The old entity is not marked [irreplaceable](#iireplaceableentity)
- The new entity is compatible with every handle (using `GetEntityMaximalReplacementType`)

The method `bool ReplaceEntity(ModelEntity, ModelEntity)` does the actual replacement by calling `ReplaceReferent` on all of the old entity's valid handles.

#### Handle Creation and Removal

The method `bool TryCreateHandle<THandle>(THandle, out EntityHandle<THandle>?)`, called by `ModelEntity.GetHandle`, attempts to create a handle of the specified type to the entity passed to it, registering it in its handles list.\
It returns `false` if the entity passed to it is not managed by the manager.

Note that `THandle` should be the largest type the handle expects to refer to, to avoid locking down an entity too much.

`THandle` type can be any type from the entity's actual type to the maximum of `ModelEntity`.

The method `bool RemoveEntityHandle(EntityHandleBase)`, called by `EntityHandle.Dispose`, removes the specified entity handle from its internal list.\
It returns `false` if the entity handle does not belong to the manager\
It throws an exception if the entity handle wasn't valid, since that scenario should not occur in normal execution.

#### Cleanup

It is important for disposed handles to be cleaned up. While this is normally done by disposing of handles, the system periodically checks and removes invalid handles that may still be tracked of to avoid errors.

The method `void CleanupHandles(ModelEntity)` cleans up invalid handles for a specific entity, and `void CleanupAllHandles()` calls this function on all entities, cleaning up all invalid handles.

---

## Behaviours

### `IIrreplaceableEntity`

This tells the entity manager that instance of the implementing entity must not be replaceable. This is used by unique, static values such as `LiteralExpr` instances.

Note that if an entity also implements as [`IUniqueEntity`](#iuniqueentity), it may be 'replaced' by an existing equivalent entity when merging by transferring its handles to the existing instance.

For example, if two programs define the literal '1' and merge, the existing '1' will be keep with the incoming program's '1's handles being transferred.

### `IMergeable`

This interface represents a class whose instances can be merged together. It does not need to be an entity, as entity managers and programs are both examples of non-entity but mergeable classes.

Note that it is the task of an incoming mergeable to determine whether it can merge into an existing one, and how to merge.

It defines two methods:
| Method       | Description |
|--------------|---|
| CanMergeInto | Returns whether or not the instance can merge into an already existing one |
| MergeInto    | Merges the instance into an existing one, throwing an exception if the merge is impossible |

### `IUniqueEntity`

This interface indicates that there cannot be multiple equivalent instances of an entity within the manager, i.e. that its instances should be unique.\
Equivalent entities in two managers collapse into one when merging those managers.

Due to the uniqueness constraint, these entities are usually not directly initialised, and should go through methods that search for a pre-existing equivalent instance matching the template or initialise the template, such as `TUnique UniqueEntity.Make<TUnique>(EntityManager, TUnique)`

Templates are uninitialised entities that nevertheless can hold values. They're crucial to unique entities, in that they allow the programmer to search for equivalent entities before initialising the template, which would throw a uniqueness constraint exception.

A `IUniqueEntity` is also an [`IMergeable`](#imergeable) but defines two new test methods:
| Method | Description |
|---|---|
| int EntityHash() | Returns a hash code for the entity. Entities which are equivalent MUST return the same hash, but entities with the same hash code are not necessarily equivalent by necessity. This is used as a quick way to filter out non-matches |
| bool EntityEquivalent(ModelEntity) | Returns true if two entities are truly equivalent. This is usually used to fine-tune entities that have the same hash. |