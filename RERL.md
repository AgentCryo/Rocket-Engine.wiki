# RERL API Documentation

## MeshRenderer

### `BuildMeshBuffers(bool rebuild)`
The mesh will not update if this is not called.  
`AttachMesh(...)` has a boolean that allows this to be automatically called unless explicitly told not to.

---

## PostProcess

### `ApplyUniform(string name, object value, bool silence)`
Assigns a value to a uniform variable in the shader program.  
The shader must be bound using `Use` before calling this.

**Parameters**
- **name** — The uniform name in the GLSL shader  
- **value** — The value to upload to the GPU  
- **silence** — If true, missing uniforms are ignored instead of throwing  

**Returns**
- `true` if the uniform was successfully applied

---

### `RegisterAutoUniform(string name, Func<object> getter, bool silence)`
Registers a uniform whose value is supplied automatically each frame.  
The provided getter function is invoked whenever `ApplyAutoUniforms` is called.

**Parameters**
- **name** — The uniform name in the GLSL shader  
- **getter** — A function that returns the value to assign  
- **silence** — If true, missing uniforms are ignored  

**Returns**
- `true` if the uniform was registered successfully

---

### `ApplyAutoUniforms()`
Applies all automatically registered uniforms by invoking their getter functions and uploading the resulting values to the GPU.

---

## Shader

### `AttachShader(string vertexPath, string fragmentPath)`
Loads, compiles, and links a vertex and fragment shader into this shader.  
Any previous program stored in this instance is replaced.

**Parameters**
- **vertexPath** — Path to the vertex shader source file  
- **fragmentPath** — Path to the fragment shader source file  

**Returns**
- The current `Shader` instance for chaining

---

### `ApplyUniform(string name, object value, bool silence)`
Assigns a value to a uniform variable in the shader program.  
The shader must be bound using `Use` before calling this.

**Parameters**
- **name** — The uniform name in the GLSL shader  
- **value** — The value to upload to the GPU  
- **silence** — If true, missing uniforms are ignored instead of throwing  

**Returns**
- `true` if the uniform was successfully applied

---

### `RegisterAutoUniform(string name, Func<object> getter, bool silence)`
Registers a uniform whose value is supplied automatically each frame.  
The provided getter function is invoked whenever `ApplyAutoUniforms` is called.

**Parameters**
- **name** — The uniform name in the GLSL shader  
- **getter** — A function that returns the value to assign  
- **silence** — If true, missing uniforms are ignored  

**Returns**
- `true` if the uniform was registered successfully

---

### `ApplyAutoUniforms()`
Applies all automatically registered uniforms by invoking their getter functions and uploading the resulting values to the GPU.

---

## RERL_Core

### `Load()`
Call this before adding any renderables.