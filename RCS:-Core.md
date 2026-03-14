# RCS_Core  <sub>_Updated for v0.1.0_</sub>

Static class for managing scenes and the active scene.

---

## Members

| Member | Description |
|--------|-------------|
| [`Scene GetActiveScene()`](#scene-getactivescene) | Returns the active scene. |
| [`void SetActiveScene(string name)`](#void-setactivescenestring-name) | Sets the active scene. |
| [`void AddScene(Scene scene)`](#void-addscenescene-scene) | Adds a scene. |
| [`void RemoveScene(Scene scene)`](#void-removescenescene-scene) | Removes a scene by instance. |
| [`void RemoveScene(string name)`](#void-removescenestring-name) | Removes a scene by name. |
| [`void LoadActiveScene()`](#void-loadactivescene) | Loads the active scene. |
| [`void UpdateActiveScene(double deltaTime)`](#void-updateactivescenedouble-deltatime) | Updates the active scene. |

---

# Methods

## `Scene GetActiveScene()`
Returns the active scene.

**Exceptions**
- Thrown if no active scene is set.

---

## `void SetActiveScene(string name)`
Sets the active scene.

**Parameters**
- `name` — The scene name.

**Exceptions**
- Thrown if the scene does not exist.

---

## `void AddScene(Scene scene)`
Adds a scene to the engine.

**Parameters**
- `scene` — The scene to add.

**Exceptions**
- Thrown if a scene with the same name already exists.

---

## `void RemoveScene(Scene scene)`
Removes a scene by instance.

**Exceptions**
- Thrown if the scene does not exist.

---

## `void RemoveScene(string name)`
Removes a scene by name.

**Parameters**
- `name` — The scene name.

**Exceptions**
- Thrown if the scene does not exist.

---

## `void LoadActiveScene()`
Loads the active scene.

**Exceptions**
- Thrown if no active scene is set.

---

## `void UpdateActiveScene(double deltaTime)`
Updates the active scene.

**Parameters**
- `deltaTime` — Time elapsed since last update.

**Exceptions**
- Thrown if no active scene is set.
