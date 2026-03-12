# Getting Started

## Requirements
- .NET 9.0
- OpenTK (included through RERL)
- A GPU that supports OpenGL 3.3+

## Installation

Install via .NET CLI:
`dotnet add package RocketEngine.RCS`
`dotnet add package RocketEngine.RERL`

Install via NuGet Package Manager:
`Install-Package RocketEngine.RCS`
`Install-Package RocketEngine.RERL`

Or download the `.nupkg` files from the release page.

## Creating Your First Game

Create a new class; this will be the main manager of everything. Call it whatever, but I will be calling it `Game`.
Now go back to your `Program.cs` we need to create the window, and entitle `Game` to be the manager.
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
And you'll want to override `OnLoad()`, `OnRenderFrame()`, and `OnResize()`.
```csharp
public class Game(GameWindowSettings gameWindowSettings, NativeWindowSettings nativeWindowSettings)
    : GameWindow(gameWindowSettings, nativeWindowSettings)
{
    protected override void OnLoad()
    {
        base.OnLoad();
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