# RERL (Rocket Engine Rendering Library)
### Updated for v0.1.0

The Rocket Engine Rendering Library (RERL) provides the rendering systems used by the Rocket Engine.
It includes cameras, shaders, mesh rendering, post‑processing, and the core rendering pipeline.

Use the tables below to navigate the RERL API.

---

## Core Classes

| Page | Description |
|-------|-------------|
| [RERL_Core](RERL%3A-Core) | Central rendering pipeline, G‑Buffer, batching, and frame rendering. |
| [Camera](RERL%3A-Camera) | A 3D camera with position, rotation, and view/projection matrices. |
| [Shader](RERL%3A-Shader) | Manages GLSL shader programs, uniforms, and auto‑uniforms. |
| [PostProcess](RERL%3A-PostProcess) | Manages post‑processing passes and shader uniform automation. |

---

## Components
 
| Page | Description |
|-------|-------------|
| [MeshRenderer](RERL%3A-MeshRenderer) | Renders a mesh using a shader, handling VAO/VBO/IBO creation and instanced drawing. |
| [CameraComponent](RERL%3A-CameraComponent) | Syncs a RERL camera with an entity’s Transform and updates its view matrix. |