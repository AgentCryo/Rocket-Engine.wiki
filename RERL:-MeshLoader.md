# RERL: MeshLoader
#### Updated for v0.1.1

`MeshLoader` is a static utility class responsible for loading mesh data from OBJ files and converting them into `RERL_Core.Mesh` instances.  
It also provides built‑in paths and convenience accessors for common primitive meshes.

---

## Members

| Return Type | Member | Description |
|-------------|--------|-------------|
| `string` | `Cube` | File path to the default cube OBJ model. |
| `string` | `Icosahedron` | File path to the default icosahedron OBJ model. |
| `string` | `UVSphere` | File path to the default UV sphere OBJ model. |
| `Mesh` | [`CubeMesh`](#mesh-cubemesh) | Loads and returns the cube mesh. |
| `Mesh` | [`IcosahedronMesh`](#mesh-icosahedronmesh) | Loads and returns the icosahedron mesh. |
| `Mesh` | [`UVSphereMesh`](#mesh-uvspheremesh) | Loads and returns the UV sphere mesh. |
| `Mesh` | [`ParseMesh(string)`](#mesh-parsemeshstring-filename) | Parses a mesh file based on extension. |
| `Mesh` | [`ParseObj(string)`](#mesh-parseobjstring-objfilepath) | Parses an OBJ file into a mesh. |

---

# Methods

## `Mesh CubeMesh`
Loads and returns the cube mesh.

**Returns:**  
A new `Mesh` instance parsed from the cube OBJ file.

---

## `Mesh IcosahedronMesh`
Loads and returns the icosahedron mesh.

**Returns:**  
A new `Mesh` instance parsed from the icosahedron OBJ file.

---

## `Mesh UVSphereMesh`
Loads and returns the UV sphere mesh.

**Returns:**  
A new `Mesh` instance parsed from the UV sphere OBJ file.

---

## `Mesh ParseMesh(string filename)`
Parses a mesh file based on its extension.

**Parameters:**  
- `filename` — The file path to load.

**Returns:**  
A new `Mesh` instance.

**Exceptions:**  
- Thrown if the file extension is unsupported.

---

## `Mesh ParseObj(string objFilePath)`
Parses an OBJ file into a mesh.

Steps performed:
1. Reads vertex positions  
2. Reads vertex normals  
3. Reads UV coordinates  
4. Reads face definitions  
5. Builds vertex and index buffers  
6. Returns a new `Mesh` instance  

**Parameters:**  
- `objFilePath` — Path to the OBJ file.

**Returns:**  
A new `Mesh` instance containing parsed vertex and index data.

**Exceptions:**  
- Thrown if the OBJ file contains invalid or incomplete face data.  
- Thrown if the file cannot be read.
