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

### `EntityManager`

---

## Behaviours

### `IIrreplaceableEntity`

### `IMergeable`

### `IUniqueEntity`