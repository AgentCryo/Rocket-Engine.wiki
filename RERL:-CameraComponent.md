# CameraComponent
#### Updated for v0.1.0

CameraComponent is an RCS component that controls a RERL `Camera`.  
It automatically syncs the camera’s position and rotation with the entity’s `Transform`,  
and updates the camera’s view matrix every frame.

This is how you attach a camera to an entity in the Rocket Engine.

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `Camera` | [`GetCamera()`](#camera-getcamera) | Gets the internal RERL camera. |
| `void` | [`SetProjectionFovYInDegrees(float, float, float, float)`](#void-setprojectionfovyindegreesfloat-aspect-near-far) | Sets projection using vertical FOV. |
| `void` | [`SetProjectionFovXInDegrees(float, float, float, float)`](#void-setprojectionfovxindegreesfloat-aspect-near-far) | Sets projection using horizontal FOV. |
| `CameraComponent` | [`SetPosition(Vector3)`](#cameracomponent-setpositionvector3-position) | Sets the camera position. |
| `CameraComponent` | [`SetRotation(Vector3)`](#cameracomponent-setrotationvector3-rotation) | Sets the camera rotation (Euler). |
| `void` | [`Load()`](#void-load) | Called when the component is added. |
| `void` | [`Update(float)`](#void-updatefloat-deltatime) | Updates the camera from the Transform. |
| `void` | [`OnAdd()`](#void-onadd) | Called when attached to an entity. |

---

# Methods

## `Camera GetCamera()`
Gets the internal RERL camera used for rendering.

**Parameters:**  
None  

**Returns:**  
The `Camera` instance.  

---

## `void SetProjectionFovYInDegrees(float fovY, float aspect, float near, float far)`
Sets the projection matrix using a **vertical** field of view.

**Parameters:**  
- `fovY` — Vertical field of view in degrees  
- `aspect` — Screen aspect ratio  
- `near` — Near clipping plane  
- `far` — Far clipping plane  

**Returns:**  
Nothing  

---

## `void SetProjectionFovXInDegrees(float fovX, float aspect, float near, float far)`
Sets the projection matrix using a **horizontal** field of view.

**Parameters:**  
- `fovX` — Horizontal field of view in degrees  
- `aspect` — Screen aspect ratio  
- `near` — Near clipping plane  
- `far` — Far clipping plane  

**Returns:**  
Nothing  

---

## `CameraComponent SetPosition(Vector3 position)`
Sets the camera’s world position.

**Parameters:**  
- `position` — The new camera position  

**Returns:**  
The same `CameraComponent` for chaining.  

---

## `CameraComponent SetRotation(Vector3 rotation)`
Sets the camera’s rotation using Euler angles.

**Parameters:**  
- `rotation` — Euler rotation in radians  

**Returns:**  
The same `CameraComponent` for chaining.  

---

## `void Load()`
Called when the component is added to an entity.

**Parameters:**  
None  

**Returns:**  
Nothing  

---

## `void Update(float deltaTime)`
Updates the camera to match the entity’s `Transform`.

Steps:
1. Reads the entity’s position  
2. Reads the entity’s rotation  
3. Updates the camera’s view matrix  

**Parameters:**  
- `deltaTime` — Time since last frame  

**Returns:**  
Nothing  

---

## `void OnAdd()`
Called when the component is attached to an entity.

**Parameters:**  
None  

**Returns:**  
Nothing  
