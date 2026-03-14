# MeshRenderer
#### Updated for v0.1.0

MeshRenderer is an RCS component that draws a mesh using a shader.  
It handles VAO/VBO/IBO creation, batching, uniforms, and instanced rendering.  
Every MeshRenderer must have a `Transform` on the same entity.

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `MeshRenderer` | [`SetAutoRegister(bool)`](#meshrenderer-setautoregisterbool-autoregister) | Enables or disables automatic registration. |
| `MeshRenderer` | [`AttachMesh(RERL_Core.Mesh)`](#meshrenderer-attachmeshrerl_coremesh-mesh) | Assigns a mesh. |
| `MeshRenderer` | [`AttachShader(Shader, bool)`](#meshrenderer-attachshadershader-shader-bool-buildmeshbuffers) | Assigns a shader. |
| `RERL_Core.Mesh?` | [`GetMesh()`](#rerl_coremesh-getmesh) | Gets the mesh. |
| `Shader?` | [`GetShader()`](#shader-getshader) | Gets the shader. |
| `bool` | [`BuildMeshBuffers(bool)`](#bool-buildmeshbuffersbool-silence) | Builds VAO/VBO/IBO for the mesh. |
| `void` | [`Render(int)`](#void-renderint-instancecount) | Renders the mesh. |
| `void` | [`DisposeBuffers()`](#void-disposebuffers) | Deletes GPU buffers. |
| `void` | [`OnAdd()`](#void-onadd) | Called when added to an entity. |
| `void` | [`Load()`](#void-load) | Component load callback. |
| `void` | [`Update(float)`](#void-updatefloat-deltatime) | Component update callback. |

---

# Methods

## `MeshRenderer SetAutoRegister(bool autoRegister)`
Enables or disables automatic registration with RERL_Core.

**Parameters:**  
- `autoRegister` — If true, registers automatically on add  

**Returns:**  
The same `MeshRenderer` for chaining.  

---

## `MeshRenderer AttachMesh(RERL_Core.Mesh mesh)`
Assigns a mesh to this renderer.

**Parameters:**  
- `mesh` — The mesh to attach  

**Returns:**  
The same `MeshRenderer` for chaining.  

---

## `MeshRenderer AttachShader(Shader shader, bool buildMeshBuffers = true)`
Assigns a shader to this renderer.

**Parameters:**  
- `shader` — The shader to use  
- `buildMeshBuffers` — If true, builds buffers immediately  

**Returns:**  
The same `MeshRenderer` for chaining.  

---

## `RERL_Core.Mesh? GetMesh()`
Gets the attached mesh.

**Parameters:**  
None  

**Returns:**  
The mesh, or null if none is attached.  

---

## `Shader? GetShader()`
Gets the attached shader.

**Parameters:**  
None  

**Returns:**  
The shader, or null if none is attached.  

---

## `bool BuildMeshBuffers(bool silence = false)`
Builds the VAO, VBO, and IBO for the mesh.

**Parameters:**  
- `silence` — If true, missing mesh errors are ignored  

**Returns:**  
- `true` if buffers were built  
- `false` if mesh was missing and `silence` was true  

---

## `void Render(int instanceCount = 1)`
Renders the mesh using the attached shader and the entity’s Transform.

**Parameters:**  
- `instanceCount` — Number of instances to draw  

**Returns:**  
Nothing  

---

## `void DisposeBuffers()`
Deletes the VAO, VBO, and IBO.

**Parameters:**  
None  

**Returns:**  
Nothing  

---

## `void OnAdd()`
Called when the component is added to an entity.  
If `AutoRegister` is true, the renderer is registered with RERL_Core.

**Parameters:**  
None  

**Returns:**  
Nothing  

---

## `void Load()`
Component load callback.

**Parameters:**  
None  

**Returns:**  
Nothing  

---

## `void Update(float deltaTime)`
Component update callback.  
(Currently unused.)

**Parameters:**  
- `deltaTime` — Time since last frame  

**Returns:**  
Nothing  
