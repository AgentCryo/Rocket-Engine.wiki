# RCS_Core
#### Updated for v0.1.0

Static class responsible for managing scenes, entities, and the active scene within the Rocket Component System (RCS).

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `Scene` | [`Scene`](RCS%3A-Scene) | The Scene class used by the engine. |
| `Scene` | [`GetActiveScene()`](#scene-getactivescene) | Returns the currently active scene. |
| `void` | [`SetActiveScene(string name)`](#void-setactivescenestring-name) | Sets the active scene by name. |
| `void` | [`AddScene(Scene scene)`](#void-addscenescene-scene) | Adds a scene to the engine. |
| `void` | [`RemoveScene(Scene scene)`](#void-removescenescene-scene) | Removes a scene by instance. |
| `void` | [`RemoveScene(string name)`](#void-removescenestring-name) | Removes a scene by name. |
| `void` | [`LoadActiveScene()`](#void-loadactivescene) | Calls `Load()` on the active scene. |
| `void` | [`UpdateActiveScene(double deltaTime)`](#void-updateactivescenedouble-deltatime) | Updates the active scene. |

---

# Methods

## `Scene GetActiveScene()`

**Returns:**<br>
The currently active scene.

**Exceptions:**
- Thrown if no active scene is set.

---

## `void SetActiveScene(string name)`
Sets the active scene by name.

**Parameters:**
- `name` — The name of the scene to activate.

**Exceptions:**
- Thrown if the scene does not exist.

---

## `void AddScene(Scene scene)`
Adds a scene to the engine.

**Parameters:**
- `scene` — The scene to add.

**Exceptions:**
- Thrown if a scene with the same name already exists.

---

## `void RemoveScene(Scene scene)`
Removes a scene by instance.

**Exceptions:**
- Thrown if the scene does not exist.

---

## `void RemoveScene(string name)`
Removes a scene by name.

**Parameters:**
- `name` — The name of the scene to remove.

**Exceptions:**
- Thrown if the scene does not exist.

---

## `void LoadActiveScene()`
Calls `Load()` on the active scene.

**Exceptions:**
- Thrown if no active scene is set.

---

## `void UpdateActiveScene(double deltaTime)`
Updates the active scene.

**Parameters:**
- `deltaTime` — Time elapsed since the last update.

**Exceptions:**
- Thrown if no active scene is set.
