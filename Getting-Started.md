# Getting Started
## Updated for v0.1.1

## Requirements
- .NET 9.0
- OpenTK (included through RERL)
- A GPU that supports OpenGL 3.3+

## Installation

Install via .NET CLI:
`dotnet add package RocketEngine.RCS --version 0.1.1`
`dotnet add package RocketEngine.RERL --version 0.1.1`

Install via NuGet Package Manager:
`RocketEngine.RCS Version 0.1.1`
`RocketEngine.RERL Version 0.1.1`

Or download the `.nupkg` files from the release page.

## Creating Your First Game

### Found bug with temp fix: Copy the shader and model folders into `.\bin\Debug\net9.0`. This should be fixed in the next version.

Now this is just a basic setup, just to get you familiar with Rocket Engine. This code isn't super optimized.

Create a new class; this will be the main manager of everything. Call it whatever, but I will be calling it `Game`.
Now go back to your `Program.cs`, we need to create the window, and entitle `Game` to be the manager.
```csharp
using OpenTK.Windowing.Common;
using OpenTK.Windowing.Desktop;

static void Main(string[] args)
{
    var nativeSettings = new NativeWindowSettings
    {
        Title = "Rocket Engine Dev Test",
        WindowState = WindowState.Fullscreen
    };
    using var game = new Game(GameWindowSettings.Default, nativeSettings);
    game.Run();
}
```

Back in `Game.cs`, we need to instance `GameWindow`.
And you'll want to override `OnLoad()`, `OnUpdateFrame()`, `OnRenderFrame()`, and `OnResize()`.
```csharp
public class Game(GameWindowSettings gameWindowSettings, NativeWindowSettings nativeWindowSettings)
    : GameWindow(gameWindowSettings, nativeWindowSettings)
{
    protected override void OnLoad()
    {
        base.OnLoad();
    }

    protected override void OnUpdateFrame(FrameEventArgs args)
    {
        base.OnUpdateFrame(args);
    }

    protected override void OnRenderFrame(FrameEventArgs args)
    {
        base.OnRenderFrame(args);
    }

    protected override void OnResize(ResizeEventArgs e)
    {
        base.OnResize(e);
    }
}
```

## Creating and rendering an entity:

There is both a [CameraComponent](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-CameraComponent) that you can add to an entity, and a simple [Camera](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-Camera) class, for now to keep it simple I will be using the component.

First, we need to init the RERL core: let's create a camera object (we will assign a value to it later) and assign it to the RERL core, next assign this window class to RERL. After all that call `RERL_Core.Load()` this needs to be called before handling mesh renderers.
We will also want a variable to store our entity.

```csharp
    Entity _cameraBody;
    Camera _camera;
    Entity _coolNewObject;

    protected override void OnLoad()
    {
        base.OnLoad();
        RERL_Core.SetCamera(_camera);
        RERL_Core.SetGameWindow(this);
        RERL_Core.Load();
    }
```

### Adding Components:

Now, let's create the object and assign a few components. [Components](https://github.com/AgentCryo/Rocket-Engine/wiki/RCS:-IComponent) make the entities do stuff; the entity object itself is just a hull, or in better terms, a component container.

Before we create our renderable object, we need a camera in the scene.
Since we’re using the camera component, we can simply attach it to an entity and grab the camera from it so we don't have to look it up every time:

```csharp
// In OnLoad()
        _cameraBody = new Entity("Camera")
            .AddComponent<CameraComponent>();
        _camera = _cameraBody.GetComponent<CameraComponent>().GetCamera();

       // RERL Init.
```

And in OnResize() we need to set the FOV (I prefer using horizontal FOV).

```csharp
protected override void OnResize(ResizeEventArgs e)
{
    base.OnResize(e);
    _camera.SetProjectionFovXInDegrees(90, Size.X / (float)Size.Y, 0.1f, 100f);
}
```

We need two components to render our entity:<br>
A [`Transform`](https://github.com/AgentCryo/Rocket-Engine/wiki/RCS:-Transform) component, which deals with our entity's position, rotation, and scale. <br>
A [`MeshRender`](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-MeshRenderer) component, which communicates with RERL to render the mesh we give it at the transform. It requires the entity to have a transform component.<br>
We will also want to add a trasnform to our camera entity.

```csharp
// In OnLoad()
        _cameraBody = new Entity("Camera")
            .AddComponent(Transform.Identity)
            .AddComponent<CameraComponent>();

        RERL_Core.SetCamera(_camera);
        RERL_Core.SetGameWindow(this);
        RERL_Core.Load();

        //For now, each entity is required to have a name.
        _coolNewObject = new Entity("Cool New Object")
            .AddComponent(Transform.Identity)
            .AddComponent(new MeshRenderer());
```

### Attaching a Mesh and Shader:

Now the [`MeshRender`](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-MeshRenderer) isn't complete since we still need to tell it what [mesh](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-Core#mesh) to draw and what [shader](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-Shader) to use.<br>

You can use your own meshes and shaders, but for now, we'll attach the default ones included with RERL v0.1.1. To access these, we will use [MeshLoader](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-MeshLoader) and (since I will be using the all-mighty cube) call [MeshLoader.CubeMesh](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-MeshLoader#mesh-cubemesh) which returns a [mesh](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-Core#mesh). 

To attach it, [.AttachMesh(RERL_Core.Mesh mesh)](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-MeshRenderer#meshrenderer-attachmeshrerl_coremesh-mesh) is chained, with [MeshLoader.CubeMesh](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-MeshLoader#mesh-cubemesh) as input, after creating the mesh render.

We also need to attach a shader. Currently this is quite a low level engine so the default shader is just a white diffuse shader, if you want any more you will have to make your own shader. More on that in [`Making Shaders`](./Making-Shaders) Better included shaders are to come. 

For now we will just use the default shader accessed by [RERL_Core.GetDefaultShader()](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-Core#shader-getdefaultshader). You can chain [.AttachShader()](https://github.com/AgentCryo/Rocket-Engine/wiki/RERL:-MeshRenderer#meshrenderer-attachshadershader-shader-bool-buildmeshbuffers--true) as well.

```csharp
            .AddComponent(
                new MeshRenderer()
                    .AttachMesh(MeshLoader.CubeMesh)
                    .AttachShader(RERL_Core.GetDefaultShader())
)

```

### Final 100 meters:

We probably want to look at the cube from the outside, we can either move the camera backwards to leave the cube:
```csharp
        _cameraBody.GetComponent<Transform>().SetPosition((0, 0, 10));
```
Or move the cube forwards away from the camera:
```csharp
        //For now, each entity is required to have a name.
        _coolNewObject = new Entity("Cool New Object")
            .AddComponent(Transform.Identity.SetPosition((0,0,-10)))
            .AddComponent(new MeshRenderer().AttachMesh(MeshLoader.CubeMesh).AttachShader(RERL_Core.GetDefaultShader()));
```

Now only a few more steps:
```csharp
    //You need to tell RERL to render a frame in OnRenderFrame().
    protected override void OnRenderFrame(FrameEventArgs args)
    {
        base.OnRenderFrame(args);
        RERL_Core.RenderFrame(args);
    }

    //You need to update the CameraComponent, or else our positions won't apply, the camera is kinda special in this way.
    protected override void OnUpdateFrame(FrameEventArgs args)
    {
        base.OnUpdateFrame(args);
        _cameraBody.GetComponent<CameraComponent>().Update((float)args.Time);
    }
```

Run the program and you should see a lovely square, not quite the best example of three D so let's rotate the cube.
```csharp
    float _time = 0.0f;
    protected override void OnUpdateFrame(FrameEventArgs args)
    {
        base.OnUpdateFrame(args);
        _cameraBody.GetComponent<CameraComponent>().Update((float)args.Time);
        _coolNewObject.GetComponent<Transform>().SetRotation((_time++, _time, _time));
    }
```

After all that you should have gotten something like:
```csharp
using OpenTK.Windowing.Common;
using OpenTK.Windowing.Desktop;
using RCS;
using RERL;
using RERL.Loaders;
using RERL.Objects;

namespace RocketEngineWikiGuide;

public class Game(GameWindowSettings gameWindowSettings, NativeWindowSettings nativeWindowSettings)
    : GameWindow(gameWindowSettings, nativeWindowSettings)
{
    Entity _cameraBody;
    Camera _camera;
    Entity _coolNewObject;
    
    protected override void OnLoad()
    {
        base.OnLoad();
        
        //Creating a camera enity to house a Transform and CameraComponent.
        _cameraBody = new Entity("Camera")
            .AddComponent(Transform.Identity)
            .AddComponent<CameraComponent>();
        //Grabbing the camera from CameraComponent.
        _camera = _cameraBody.GetComponent<CameraComponent>().GetCamera();
        
        //Initializing RERL.
        RERL_Core.SetCamera(_camera);
        RERL_Core.SetGameWindow(this);
        RERL_Core.Load();
        
        //Setting the camera's transform position to 10.
        _cameraBody.GetComponent<Transform>().SetPosition((0, 0, 10));
        
        //Create a new entity with Transform and MeshRender Components. Setting the position of the transform to -10.
        //For now, each entity is required to have a name.
        _coolNewObject = new Entity("Cool New Object")
            .AddComponent(Transform.Identity.SetPosition((0,0,-10)))
            .AddComponent(new MeshRenderer().AttachMesh(MeshLoader.CubeMesh).AttachShader(RERL_Core.GetDefaultShader()));
    }

    float _time = 0.0f;
    protected override void OnUpdateFrame(FrameEventArgs args)
    {
        base.OnUpdateFrame(args);
        //Update the CameraComponent.
        _cameraBody.GetComponent<CameraComponent>().Update((float)args.Time);
        //Update the objects rotation every update, and increment time.
        _coolNewObject.GetComponent<Transform>().SetRotation((_time++, _time, _time));
    }

    protected override void OnRenderFrame(FrameEventArgs args)
    {
        base.OnRenderFrame(args);
        //Tell RERL to render the frame.
        RERL_Core.RenderFrame(args);
    }

    protected override void OnResize(ResizeEventArgs e)
    {
        base.OnResize(e);
        _camera.SetProjectionFovXInDegrees(90, Size.X / (float)Size.Y, 0.1f, 100f);
    }
}
```