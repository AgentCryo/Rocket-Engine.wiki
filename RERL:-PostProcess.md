# PostProcess
#### Updated for v0.1.0

A PostProcess is a shader that runs **after** the main geometry pass.  
It takes the G‑Buffer textures (color, normal, depth) and renders a full‑screen pass using its own shader.

This is how effects like bloom, color grading, outlines, and screen‑space effects are implemented —  
but each PostProcess is its **own shader**, not an “effect.”

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `PostProcess` | [`AttachPostProcessShader(string, GameWindow)`](#postprocess-attachpostprocessshaderstring-postprocessfragmentpath-gamewindow-window) | Loads the post‑processing shader and creates its internal G‑Buffer. |
| `RERL_Core.GBuffer` | [`RenderPostProcess(RERL_Core.GBuffer, int, bool)`](#rerl_coregbuffer-renderpostprocessrerl_coregbuffer-gbuffer-int-vao-bool-rendertoscreen) | Runs the post‑processing shader. |
| `bool` | [`ApplyUniform(string, object?, bool)`](#bool-applyuniformstring-name-object-value-bool-silence) | Sends a value to the post‑processing shader. |
| `bool` | [`RegisterAutoUniform(string, Func<object?>, bool)`](#bool-registerautouniformstring-name-funcobject-getter-bool-silence) | Registers a uniform that updates automatically. |
| `void` | [`ApplyAutoUniforms()`](#void-applyautouniforms) | Applies all auto‑uniforms. |

---

# Methods

## `PostProcess AttachPostProcessShader(string postProcessFragmentPath, GameWindow window)`
Loads the post‑processing shader and creates an internal G‑Buffer for this pass.

**Parameters:**  
- `postProcessFragmentPath` — Path to the fragment shader used for post‑processing  
- `window` — Used to size the internal G‑Buffer  

**Returns:**  
The same `PostProcess` instance for chaining.  

---

## `RERL_Core.GBuffer RenderPostProcess(RERL_Core.GBuffer gbuffer, int VAO, bool renderToScreen)`
Runs the post‑processing shader using the input G‑Buffer.

**Parameters:**  
- `gbuffer` — The G‑Buffer from the geometry pass  
- `VAO` — A VAO containing a full‑screen triangle  
- `renderToScreen` — If true, also draws the result to the screen  

**Returns:**  
The internal G‑Buffer containing the post‑processed output.  

---

## `bool ApplyUniform(string name, object? value, bool silence = false)`
Sends a value to the post‑processing shader.

**Parameters:**  
- `name` — The uniform name  
- `value` — The value to send  
- `silence` — Ignore missing uniforms if true  

**Returns:**  
- `true` if the uniform was set  
- `false` if it failed and `silence` was true  

---

## `bool RegisterAutoUniform(string name, Func<object?> getter, bool silence = false)`
Registers a uniform that updates automatically every frame.

**Parameters:**  
- `name` — The uniform name  
- `getter` — A function that returns the value  
- `silence` — Ignore missing uniforms if true  

**Returns:**  
- `true` if the uniform was registered  
- `false` if it failed and `silence` was true  

---

## `void ApplyAutoUniforms()`
Updates all auto‑uniforms by calling their getter functions.

**Parameters:**  
None  

**Returns:**  
Nothing  
