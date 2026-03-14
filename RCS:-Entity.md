# Entity <sub>_Updated for v0.1.0_</sub>

Represents an object in the RCS system that can contain and manage components.

---

## Members

| Return Type | Member | Description |
|------------|--------|-------------|
| `string` | [`GetName()`](#string-getname) | Gets the entity's name. |
| `Entity` | [`AddComponent(IComponent component)`](#entity-addcomponenticomponent-component) | Adds an existing component. |
| `Entity` | [`AddComponent<T>()`](#entity-addcomponentt) | Creates and adds a new component of type `T`. |
| `T` | [`GetComponent<T>()`](#t-getcomponentt) | Gets a component of type `T`. |
| `bool` | [`TryGetComponent<T>(out T component)`](#bool-trygetcomponentt-out-t-component) | Attempts to get a component of type `T`. |
| `void` | [`RemoveAllComponents()`](#void-removeallcomponents) | Removes all components. |
| `void` | [`RemoveComponent(IComponent component)`](#void-removecomponenticomponent-component) | Removes a specific component. |
| `void` | [`Load()`](#void-load) | Calls `Load()` on all components. |
| `void` | [`Update(float deltaTime)`](#void-updatefloat-deltatime) | Calls `Update()` on all components. |

---

# Methods

## `string GetName()`
Returns the name of the entity.

---

## `Entity AddComponent(IComponent component)`
Adds an existing component instance to the entity.

**Parameters**
- `component` — The component to add.

**Returns**
- The current `Entity` instance.

---

## `Entity AddComponent<T>()`
Creates and adds a new component of type `T`.

**Type Parameters**
- `T` — Must implement `IComponent` and have a parameterless constructor.

**Returns**
- The current `Entity` instance.

---

## `T GetComponent<T>()`
Gets a component of type `T`.

**Returns**
- The component instance.

**Exceptions**
- Thrown if the component does not exist.

---

## `bool TryGetComponent<T>(out T component)`
Attempts to retrieve a component of type `T`.

**Returns**
- `true` if found, otherwise `false`.

---

## `void RemoveAllComponents()`
Removes all components from the entity.

---

## `void RemoveComponent(IComponent component)`
Removes a specific component instance.

---

## `void Load()`
Calls `Load()` on all components.

---

## `void Update(float deltaTime)`
Calls `Update()` on all components.

**Parameters**
- `deltaTime` — Time elapsed since the last update.
