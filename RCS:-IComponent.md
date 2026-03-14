# IComponent <sub>_Updated for v0.1.0_</sub>

Defines the base behavior for all components in the Rocket Component System (RCS).  
Every component attached to an `Entity` must implement this interface.

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `Entity` | [`Owner`](#entity-owner) | The entity that owns this component. |
| `void` | [`Load()`](#void-load) | Called when the component is initialized. |
| `void` | [`Update(float deltaTime)`](#void-updatefloat-deltatime) | Called every frame. |
| `void` | [`OnAdd()`](#void-onadd) | Called immediately after the component is added to an entity. |

---

# Properties

## `Entity Owner`
The entity that owns this component.  
Set automatically when the component is added to an entity.

---

# Methods

## `void Load()`
Called when the component is first loaded.  
Use this to initialize state, load resources, or set up references.

---

## `void Update(float deltaTime)`
Called every frame by the owning entity.

**Parameters**  
- `deltaTime` — Time elapsed since the last frame.

---

## `void OnAdd()`
Called immediately after the component is added to an entity.  
Use this for setup that depends on the entity or other components.
