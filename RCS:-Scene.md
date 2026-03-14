# Scene <sub>_Updated for v0.1.0_</sub>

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

## `Scene(string name)`
**Return Type:** `void`

Creates a new scene.

**Parameter**
- `name` — The name of the scene.

---

# Methods

## `string GetName()`
**Return Type:** `string`

Returns the scene name.

---

## `Scene AddEntity(Entity entity)`
**Return Type:** `Scene`

Adds an entity to the scene.

**Parameters**
- `entity` — The entity to add.

**Exceptions**
- Thrown if an entity with the same name already exists.

---

## `void RemoveEntity(Entity entity)`
**Return Type:** `void`

Removes an entity by instance.

**Exceptions**
- Thrown if the entity does not exist.

---

## `void RemoveEntity(string name)`
**Return Type:** `void`

Removes an entity by name.

**Parameters**
- `name` — The entity name.

**Exceptions**
- Thrown if the entity does not exist.

---

## `void RemoveAllEntities()`
**Return Type:** `void`

Removes all entities from the scene.

---

## `void GetEntity(string name, out Entity entity)`
**Return Type:** `void`

Attempts to retrieve an entity.

**Parameters**
- `name` — The entity name.  
- `entity` — The retrieved entity.

**Exceptions**
- Thrown if the entity does not exist.

---

## `Entity GetEntity(string name)`
**Return Type:** `Entity`

Retrieves an entity by name.

**Returns**
- The entity instance.

**Exceptions**
- Thrown if the entity does not exist.

---

## `T GetComponentFromEntity<T>(string name)`
**Return Type:** `T`

Retrieves a component of type `T` from an entity.

**Type Parameters**
- `T` — Component type implementing `IComponent`.

**Parameters**
- `name` — The entity name.

---

## `void Load()`
**Return Type:** `void`

Calls `Load()` on all entities in the scene.

---

## `void Update(double deltaTime)`
**Return Type:** `void`

Updates all entities in the scene.

**Parameters**
- `deltaTime` — Time elapsed since last update.