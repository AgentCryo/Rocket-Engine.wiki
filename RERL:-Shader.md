# Shader
#### Updated for v0.1.0

A Shader is a small program that runs on the GPU.  
It tells the graphics card how to draw things.  
This class loads shader files, compiles them, links them, and lets you send values (uniforms) to them.

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `void` | [`Use()`](#void-use) | Makes this shader the active shader. |
| `int` | [`GetHandle()`](#int-gethandle) | Gets the OpenGL program ID. |
| `Shader` | [`AttachShader(string, string)`](#shader-attachshaderstring-vertexpath-string-fragmentpath) | Loads and builds the shader from two files. |
| `bool` | [`ApplyUniform(string, object?, bool)`](#bool-applyuniformstring-name-object-value-bool-silence) | Sends a value to a uniform in the shader. |
| `bool` | [`RegisterAutoUniform(string, Func<object?>, bool)`](#bool-registerautouniformstring-name-funcobject-getter-bool-silence) | Registers a uniform that updates automatically. |
| `void` | [`ApplyAutoUniforms()`](#void-applyautouniforms) | Updates all auto‑uniforms. |

---

# Methods

## `void Use()`
Makes this shader the active shader so OpenGL uses it.

**Parameters:**  
None  

**Returns:**  
Nothing  

---

## `int GetHandle()`
Gets the OpenGL program ID for this shader.

**Parameters:**  
None  

**Returns:**  
The integer ID OpenGL uses to refer to this shader.  

---

## `Shader AttachShader(string vertexPath, string fragmentPath)`
Loads, compiles, and links a vertex shader and a fragment shader.  
Replaces any previously loaded program.

**Parameters:**  
- `vertexPath` — File path to the vertex shader source  
- `fragmentPath` — File path to the fragment shader source  

**Returns:**  
The same Shader object, allowing method chaining.  

---

## `bool ApplyUniform(string name, object? value, bool silence = false)`
Sends a value to a uniform variable inside the shader.

**Parameters:**  
- `name` — The uniform name inside the GLSL shader  
- `value` — The value to send (float, int, Vector2, Vector3, Vector4, Matrix4, Quaternion, etc.)  
- `silence` — If true, missing uniforms will not throw an error  

**Returns:**  
- `true` if the uniform was set  
- `false` if it failed and `silence` was true  

---

## `bool RegisterAutoUniform(string name, Func<object?> getter, bool silence = false)`
Registers a uniform that updates automatically every frame.

**Parameters:**  
- `name` — The uniform name  
- `getter` — A function that returns the value to assign  
- `silence` — Ignore missing uniforms if true  

**Returns:**  
- `true` if the uniform was registered  
- `false` if it failed and `silence` was true  

---

## `void ApplyAutoUniforms()`
Updates all auto‑uniforms by calling their getter functions and sending the values to the shader.

**Parameters:**  
None  

**Returns:**  
Nothing  
