# Scene
#### Updated for v0.1.0

Represents a scene containing entities and providing update/load behavior.

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `void` | [`Scene(string name)`](#scenestring-name) | Creates a new scene. |
| `string` | [`GetName()`](#string-getname) | Returns the scene name. |
| `Scene` | [`AddEntity(Entity entity)`](#scene-addentityentity-entity) | Adds an entity to the scene. |
| `void` | [`RemoveEntity(Entity entity)`](#void-removeentityentity-entity) | Removes an entity by instance. |
| `void` | [`RemoveEntity(string name)`](#void-removeentitystring-name) | Removes an entity by name. |
| `void` | [`RemoveAllEntities()`](#void-removeallentities) | Removes all entities. |
| `void` | [`GetEntity(string name, out Entity entity)`](#void-getentitystring-name-out-entity-entity) | Retrieves an entity (out parameter). |
| `Entity` | [`GetEntity(string name)`](#entity-getentitystring-name) | Retrieves an entity by name. |
| `T` | [`GetComponentFromEntity<T>(string name)`](#t-getcomponentfromentitytstring-name) | Gets a component from an entity. |
| `void` | [`Load()`](#void-load) | Calls `Load()` on all entities. |
| `void` | [`Update(double deltaTime)`](#void-updatedouble-deltatime) | Updates all entities. |

---

# Constructor

## `void Scene(string name)`

Creates a new scene.

**Parameter**
- `name` — The name of the scene.

---

# Methods

## `string GetName()`

**Returns:**<br> The scene name.

---

## `Scene AddEntity(Entity entity)`

Adds an entity to the scene.

**Parameters**
- `entity` — The entity to add.

**Returns:**<br>The scene instance for chaining.

**Exceptions**
- Thrown if an entity with the same name already exists.

---

## `void RemoveEntity(Entity entity)`

Removes an entity by instance.

**Exceptions**
- Thrown if the entity does not exist.

---

## `void RemoveEntity(string name)`

Removes an entity by name.

**Parameters**
- `name` — The entity name.

**Exceptions**
- Thrown if the entity does not exist.

---

## `void RemoveAllEntities()`
Removes all entities from the scene.

---

## `void GetEntity(string name, out Entity entity)`

Attempts to retrieve an entity.

**Parameters**
- `name` — The entity name.  
- `entity` — The retrieved entity.

**Exceptions**
- Thrown if the entity does not exist.

---

## `Entity GetEntity(string name)`

**Parameters:**
- `name` — the name of the entity you want to get.

**Returns:**<br> Entity instance by name.

**Exceptions**
- Thrown if the entity does not exist.

---

## `T GetComponentFromEntity<T>(string name)`

Retrieves a component of type `T` from an entity.

**Type Parameters**
- `T` — Component type implementing `IComponent`.

**Parameters**
- `name` — The entity name.

---

## `void Load()`

Calls `Load()` on all entities in the scene.

---

## `void Update(double deltaTime)`

Updates all entities in the scene.

**Parameters**
- `deltaTime` — Time elapsed since last update.