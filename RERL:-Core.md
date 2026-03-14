# RERL_Core
#### Updated for v0.1.0

RERL_Core is the main rendering system for the Rocket Engine Rendering Layer.  
It manages shaders, renderables, batching, the G‑Buffer, post‑processing passes, and the main render loop.

---

# Structs

These structs belong to RERL_Core and do not have their own pages.

---

## Vertex
Represents a single vertex containing position, normal, and UV coordinates.

### Fields
| Type | Name | Description |
|------|------|-------------|
| `Vector3` | `Position` | The vertex position in 3D space. |
| `Vector3` | `Normal` | The vertex normal vector. |
| `Vector2` | `UV` | The UV texture coordinates. |

### Constructor
#### `Vertex(Vector3 position, Vector3 normal, Vector2 uv)`
Creates a new vertex.

**Parameters:**  
- `position` — Vertex position  
- `normal` — Vertex normal  
- `uv` — Texture coordinates  

**Returns:**  
Nothing  

---

## Mesh
Represents a mesh containing vertices and indices.

### Fields
| Type | Name | Description |
|------|------|-------------|
| `Vertex[]` | `Vertices` | The vertex array. |
| `uint[]` | `Indices` | The index buffer. |

### Constructor
#### `Mesh(Vertex[] vertices, uint[] indices)`
Creates a new mesh.

**Parameters:**  
- `vertices` — Array of vertex data  
- `indices` — Array of index values  

**Returns:**  
Nothing  

---

## GBuffer
A deferred rendering buffer containing color, normal, and depth textures.

### Fields
| Type | Name | Description |
|------|------|-------------|
| `int` | `Color` | Color texture attachment. |
| `int` | `Normal` | Normal texture attachment. |
| `int` | `Depth` | Depth texture attachment. |
| `int` | `FBO` | Framebuffer object handle. |

### Methods
| Return Type | Member | Description |
|-------------|--------|-------------|
| `int` | `GetColor()` | Gets the color texture handle. |
| `int` | `GetNormal()` | Gets the normal texture handle. |
| `int` | `GetDepth()` | Gets the depth texture handle. |
| `int` | `GetFBO()` | Gets the framebuffer handle. |
| `void` | [`Clear()`](#void-clear) | Clears all attachments. |

### Constructor
#### `GBuffer(Vector2i screenSize)`
Creates a new G‑Buffer sized to the screen.

**Parameters:**  
- `screenSize` — Width and height of the buffer  

**Returns:**  
Nothing  

---

# Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `Shader` | [`GetDefaultShader()`](#shader-getdefaultshader) | Gets the default shader. |
| `void` | [`SetCamera(Camera)`](#void-setcameracamera-camera) | Sets the active camera. |
| `void` | [`SetGameWindow(GameWindow)`](#void-setgamewindowgamewindow-window) | Sets the game window. |
| `void` | [`Load()`](#void-load) | Initializes the rendering system. |
| `void` | [`RenderFrame(FrameEventArgs)`](#void-renderframeframeeventargs-args) | Renders a single frame. |
| `void` | [`RegisterRenderable(MeshRenderer)`](#void-registerrenderablemeshrenderer-renderable) | Adds a renderable to the system. |
| `void` | [`UnregisterRenderable(MeshRenderer)`](#void-unregisterrenderablemeshrenderer-renderable) | Removes a renderable. |
| `void` | [`RegisterPostProcess(PostProcess)`](#void-registerpostprocesspostprocess-postprocess) | Adds a post‑processing shader pass. |
| `void` | [`UnregisterPostProcess(PostProcess)`](#void-unregisterpostprocesspostprocess-postprocess) | Removes a post‑processing shader pass. |
| `void` | [`RegisterShader(Shader)`](#void-registershadershader-shader) | Registers a shader. |
| `void` | [`UnregisterShader(Shader)`](#void-unregistershadershader-shader) | Removes a shader. |

---

# Methods

## `Shader GetDefaultShader()`
Gets the default shader created during initialization.

**Parameters:**  
None  

**Returns:**  
The default `Shader` instance.  

---

## `void SetCamera(Camera camera)`
Sets the active camera used for rendering.

**Parameters:**  
- `camera` — The camera to use  

**Returns:**  
Nothing  

---

## `void SetGameWindow(GameWindow window)`
Sets the game window used for buffer creation and swapping.

**Parameters:**  
- `window` — The OpenTK game window  

**Returns:**  
Nothing  

---

## `void Load()`
Initializes the rendering system.  
Loads the default shader, sets up automatic uniforms, creates the G‑Buffer, and configures OpenGL state.

**Parameters:**  
None  

**Returns:**  
Nothing  

---

## `void RenderFrame(FrameEventArgs args)`
Renders a single frame.

Steps performed:
1. Clears buffers  
2. Renders all meshes grouped by shader  
3. Runs all post‑processing shader passes  
4. Swaps the window buffers  

**Parameters:**  
- `args` — Frame timing information  

**Returns:**  
Nothing  

---

## `void RegisterRenderable(MeshRenderer renderable)`
Adds a renderable to the rendering system and batches it by shader.

**Parameters:**  
- `renderable` — The mesh renderer to add  

**Returns:**  
Nothing  

---

## `void UnregisterRenderable(MeshRenderer renderable)`
Removes a renderable from the system.

**Parameters:**  
- `renderable` — The mesh renderer to remove  

**Returns:**  
Nothing  

---

## `void RegisterPostProcess(PostProcess postProcess)`
Adds a post‑processing shader pass to the pipeline.

**Parameters:**  
- `postProcess` — The post‑processing shader  

**Returns:**  
Nothing  

---

## `void UnregisterPostProcess(PostProcess postProcess)`
Removes a post‑processing shader pass.

**Parameters:**  
- `postProcess` — The post‑processing shader  

**Returns:**  
Nothing  

---

## `void RegisterShader(Shader shader)`
Registers a shader and assigns automatic uniforms (`uView`, `uProjection`).

**Parameters:**  
- `shader` — The shader to register  

**Returns:**  
Nothing  

---

## `void UnregisterShader(Shader shader)`
Removes a shader from the system.

**Parameters:**  
- `shader` — The shader to remove  

**Returns:**  
Nothing  
