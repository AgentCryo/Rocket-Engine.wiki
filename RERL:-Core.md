# RERL_Core
#### Updated for v0.1.0

The **Rocket Engine Rendering Layer (RERL)** provides the low‑level rendering backend for Rocket Engine.  
`RERL_Core` manages shaders, renderables, batching, G‑Buffer creation, and the main render loop.

---

## Members

| Type | Member | Description |
|------|--------|-------------|
| `struct Vertex` | [`Vertex`](#vertex) | A single vertex containing position, normal, and UV. |
| `struct Mesh` | [`Mesh`](#mesh) | A mesh containing vertices and indices. |
| `struct GBuffer` | [`GBuffer`](#gbuffer) | Deferred rendering buffer with color, normal, and depth. |
| `Shader` | [`GetDefaultShader()`](#shader-getdefaultshader) | Returns the default shader. |
| `void` | [`Load()`](#void-load) | Initializes OpenGL, shaders, and the G‑Buffer. |
| `void` | [`RenderFrame(FrameEventArgs)`](#void-renderframeframeeventargs) | Renders a full frame. |
| `void` | [`RegisterRenderable(MeshRenderer)`](#void-registerrenderablemeshrenderer) | Adds a renderable to the system. |
| `void` | [`UnregisterRenderable(MeshRenderer)`](#void-unregisterrenderablemeshrenderer) | Removes a renderable. |
| `void` | [`RegisterPostProcess(PostProcess)`](#void-registerpostprocesspostprocess) | Adds a post‑processing effect. |
| `void` | [`UnregisterPostProcess(PostProcess)`](#void-unregisterpostprocesspostprocess) | Removes a post‑processing effect. |
| `void` | [`RegisterShader(Shader)`](#void-registershadershader) | Registers a shader and auto‑uniforms. |
| `void` | [`UnregisterShader(Shader)`](#void-unregistershadershader) | Removes a shader. |

---

# Structs

---

## Vertex
Represents a single vertex used in mesh geometry.

### Fields
| Type | Name | Description |
|------|------|-------------|
| `Vector3` | `Position` | The vertex position in 3D space. |
| `Vector3` | `Normal` | The vertex normal vector. |
| `Vector2` | `UV` | The UV texture coordinates. |

### Constructor
#### `Vertex(Vector3 position, Vector3 normal, Vector2 uv)`
Creates a new vertex with position, normal, and UV.

---

## Mesh
A mesh containing vertices and indices used for rendering.

### Fields
| Type | Name | Description |
|------|------|-------------|
| `Vertex[]` | `Vertices` | The vertex array for the mesh. |
| `uint[]` | `Indices` | The index buffer for the mesh. |

### Constructor
#### `Mesh(Vertex[] vertices, uint[] indices)`
Creates a new mesh from vertex and index arrays.

---

## GBuffer
A deferred rendering buffer containing color, normal, and depth textures.

### Fields
| Type | Name | Description |
|------|------|-------------|
| `int` | `Color` | The color texture attachment. |
| `int` | `Normal` | The normal texture attachment. |
| `int` | `Depth` | The depth texture attachment. |
| `int` | `FBO` | The framebuffer object handle. |

### Methods
| Return Type | Method | Description |
|-------------|--------|-------------|
| `int` | `GetColor()` | Returns the color texture handle. |
| `int` | `GetNormal()` | Returns the normal texture handle. |
| `int` | `GetDepth()` | Returns the depth texture handle. |
| `int` | `GetFBO()` | Returns the framebuffer object handle. |
| `void` | `Clear()` | Clears all G‑Buffer attachments. |

### Constructor
#### `GBuffer(Vector2i screenSize)`
Creates a new G‑Buffer with color, normal, and depth attachments sized to the screen.

---

# Methods

## `Shader GetDefaultShader()`
Returns the default shader used by RERL.

---

## `void Load()`
Initializes OpenGL state, loads shaders, and creates the G‑Buffer.

---

## `void RenderFrame(FrameEventArgs args)`
Renders all geometry, applies post‑processing, and swaps buffers.

---

## `void RegisterRenderable(MeshRenderer renderable)`
Adds a renderable to the batch rendering system.

---

## `void UnregisterRenderable(MeshRenderer renderable)`
Removes a renderable from the system.

---

## `void RegisterPostProcess(PostProcess postProcess)`
Adds a post‑processing effect.

---

## `void UnregisterPostProcess(PostProcess postProcess)`
Removes a post‑processing effect.

---

## `void RegisterShader(Shader shader)`
Registers a shader and assigns automatic uniforms (`uView`, `uProjection`).

---

## `void UnregisterShader(Shader shader)`
Removes a shader from the system.
