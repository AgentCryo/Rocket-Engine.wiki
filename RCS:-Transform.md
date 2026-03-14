# Transform <sub>_Updated for v0.1.0_</sub>

A built‑in component that provides position, rotation, scale, hierarchical parenting, and world/local matrix calculations.

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `Entity` | [`Owner`](#entity-owner) | The entity that owns this component. |
| `Vector3` | [`Position`](#vector3-position) | The local position of the transform. |
| `Vector3` | [`Rotation`](#vector3-rotation) | The local rotation of the transform, in Euler degrees. |
| `Vector3` | [`Scale`](#vector3-scale) | The local scale of the transform. |
| `Transform?` | [`Parent`](#transform-parent) | The parent transform, or `null` if root. |
| `List<Transform>` | [`Children`](#listtransform-children) | The list of child transforms. |
| `Transform` | [`Identity`](#transform-identity) | A default transform with zero position/rotation and scale one. |
| `Transform` | [`SetPosition(Vector3)`](#transform-setpositionvector3-position) | Sets the local position. |
| `Transform` | [`SetRotation(Vector3)`](#transform-setrotationvector3-rotation) | Sets the local rotation, in Euler degrees. |
| `Transform` | [`SetScale(Vector3)`](#transform-setscalevector3-scale) | Sets the local scale. |
| `Vector3` | [`Forward`](#vector3-forward) | The forward direction of the transform. |
| `Transform` | [`AddChild(Transform)`](#transform-addchildtransform-child) | Adds a child transform. |
| `Matrix4` | [`LocalMatrix`](#matrix4-localmatrix) | The local transformation matrix. |
| `Matrix4` | [`WorldMatrix`](#matrix4-worldmatrix) | The world transformation matrix. |
| `void` | [`Load()`](#void-load) | Called when the component is initialized. |
| `void` | [`Update(float)`](#void-updatefloat-deltatime) | Called every frame. |
| `void` | [`OnAdd()`](#void-onadd) | Called when the component is added to an entity. |

---

# Properties

## `Entity Owner`
The entity that owns this component.

---

## `Vector3 Position`
The local position of the transform.

---

## `Vector3 Rotation`
The local rotation of the transform, in Euler degrees.

---

## `Vector3 Scale`
The local scale of the transform.

---

## `Transform? Parent`
The parent transform in the hierarchy.

---

## `List<Transform> Children`
The list of child transforms.

---

## `Transform Identity`
A default transform with zero position, zero rotation, and scale one.

---

# Methods

## `Transform SetPosition(Vector3 position)`
Sets the local position.

---

## `Transform SetRotation(Vector3 rotation)`
Sets the local rotation, in Euler degrees.

---

## `Transform SetScale(Vector3 scale)`
Sets the local scale.

---

## `Vector3 Forward`
The forward direction of the transform in world space.

---

## `Transform AddChild(Transform child)`
Adds a child transform to this transform.

---

## `Matrix4 LocalMatrix`
The local transformation matrix.

---

## `Matrix4 WorldMatrix`
The world transformation matrix, including parent transforms.

---

## `void Load()`
Called when the component is first initialized.

---

## `void Update(float deltaTime)`
Called once per frame.

---

## `void OnAdd()`
Called immediately after the component is added to an entity.
