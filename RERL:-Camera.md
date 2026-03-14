# Camera
#### Updated for v0.1.0

Represents a 3D camera with position, rotation, and view/projection matrices.  
Used by RERL to render scenes from a specific viewpoint.

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `Matrix4` | [`GetProjection()`](#matrix4-getprojection) | Returns the current projection matrix. |
| `Matrix4` | [`GetView()`](#matrix4-getview) | Returns the current view matrix. |
| `void` | [`SetProjectionFovYInDegrees(float, float, float, float)`](#void-setprojectionfovyindegreesfloat-aspect-near-far) | Sets projection using vertical FOV. |
| `void` | [`SetProjectionFovXInDegrees(float, float, float, float)`](#void-setprojectionfovxindegreesfloat-aspect-near-far) | Sets projection using horizontal FOV. |
| `void` | [`UpdateViewMatrix()`](#void-updateviewmatrix) | Recalculates the view matrix. |
| `void` | [`SetPosition(Vector3)`](#void-setpositionvector3-position) | Sets the camera position. |
| `void` | [`SetRotation(Quaternion)`](#void-setrotationquaternion-rotation) | Sets the camera rotation. |

---

# Methods

## `Matrix4 GetProjection()`
Returns the current projection matrix.

---

## `Matrix4 GetView()`
Returns the current view matrix.

---

## `void SetProjectionFovYInDegrees(float fovY, float aspect, float near, float far)`
Sets the projection matrix using a **vertical** field of view (in degrees).

---

## `void SetProjectionFovXInDegrees(float fovX, float aspect, float near, float far)`
Sets the projection matrix using a **horizontal** field of view (in degrees).  
Automatically converts FOV‑X to FOV‑Y internally.

---

## `void UpdateViewMatrix()`
Recalculates the view matrix based on:

- Camera position  
- Camera rotation  
- Forward vector (`-Z`)  
- Up vector (`+Y`)  

---

## `void SetPosition(Vector3 position)`
Sets the camera position.

---

## `void SetRotation(Quaternion rotation)`
Sets the camera rotation.
