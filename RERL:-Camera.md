# Camera
#### Updated for v0.1.0

A Camera represents the viewer’s position and direction in 3D space.  
It stores a view matrix (where the camera is looking) and a projection matrix (how the world is projected onto the screen).

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `Matrix4` | [`GetProjection()`](#matrix4-getprojection) | Gets the current projection matrix. |
| `Matrix4` | [`GetView()`](#matrix4-getview) | Gets the current view matrix. |
| `void` | [`SetProjectionFovYInDegrees(float, float, float, float)`](#void-setprojectionfovyindegreesfloat-aspect-near-far) | Sets projection using vertical FOV. |
| `void` | [`SetProjectionFovXInDegrees(float, float, float, float)`](#void-setprojectionfovxindegreesfloat-aspect-near-far) | Sets projection using horizontal FOV. |
| `void` | [`UpdateViewMatrix()`](#void-updateviewmatrix) | Recalculates the view matrix. |
| `void` | [`SetPosition(Vector3)`](#void-setpositionvector3-position) | Sets the camera position. |
| `void` | [`SetRotation(Quaternion)`](#void-setrotationquaternion-rotation) | Sets the camera rotation. |

---

# Methods

## `Matrix4 GetProjection()`
Gets the current projection matrix.

**Parameters:**  
None  

**Returns:**  
The projection matrix used to convert 3D coordinates into screen space.

---

## `Matrix4 GetView()`
Gets the current view matrix.

**Parameters:**  
None  

**Returns:**  
The view matrix representing the camera’s position and orientation.

---

## `void SetProjectionFovYInDegrees(float fovY, float aspect, float near, float far)`
Sets the projection matrix using a **vertical** field of view (in degrees).

**Parameters:**  
- `fovY` — Vertical field of view in degrees  
- `aspect` — Screen aspect ratio (width ÷ height)  
- `near` — Near clipping plane  
- `far` — Far clipping plane  

**Returns:**  
Nothing  

---

## `void SetProjectionFovXInDegrees(float fovX, float aspect, float near, float far)`
Sets the projection matrix using a **horizontal** field of view (in degrees).  
The method converts FOV‑X to FOV‑Y internally.

**Parameters:**  
- `fovX` — Horizontal field of view in degrees  
- `aspect` — Screen aspect ratio  
- `near` — Near clipping plane  
- `far` — Far clipping plane  

**Returns:**  
Nothing  

---

## `void UpdateViewMatrix()`
Recalculates the view matrix based on the camera’s position and rotation.

**Parameters:**  
None  

**Returns:**  
Nothing  

---

## `void SetPosition(Vector3 position)`
Sets the camera’s world position.

**Parameters:**  
- `position` — The new camera position  

**Returns:**  
Nothing  

---

## `void SetRotation(Quaternion rotation)`
Sets the camera’s rotation.

**Parameters:**  
- `rotation` — The new camera rotation  

**Returns:**  
Nothing  
