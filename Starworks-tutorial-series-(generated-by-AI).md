# 🎮 StarWorks Complete Tutorial Series

**StarWorks** (built on MoonWorks) is a modern cross-platform game development framework that provides high-performance C# tooling. This tutorial series covers everything from beginner to advanced topics.

---

## 📚 Tutorial Contents

### Part 1: Foundations
1. [Environment Setup and Project Creation](#environment-setup-and-project-creation)
2. [Game Class Basics](#game-class-basics)
3. [Your First Triangle](#your-first-triangle)
4. [Understanding the Game Loop](#understanding-the-game-loop)

### Part 2: Graphics System
5. [Vertex Buffers and Indices](#vertex-buffers-and-indices)
6. [Texture System Basics](#texture-system-basics)
7. [Shader Programming](#shader-programming)
8. [Pipeline State Management](#pipeline-state-management)
9. [2D Sprite Rendering](#2d-sprite-rendering)

### Part 3: Advanced Graphics
10. [3D Geometry Rendering](#3d-geometry-rendering)
11. [Depth Testing and Stencil Buffer](#depth-testing-and-stencil-buffer)
12. [Multisample Anti-Aliasing (MSAA)](#multisample-anti-aliasing-msaa)
13. [Compute Shaders](#compute-shaders)
14. [Render Targets](#render-targets)

### Part 4: Interaction and Input
15. [Keyboard Input Handling](#keyboard-input-handling)
16. [Mouse and Gamepad](#mouse-and-gamepad)
17. [Virtual Button System](#virtual-button-system)

### Part 5: Audio and Video
18. [Audio System Basics](#audio-system-basics)
19. [3D Spatial Audio](#3d-spatial-audio)
20. [Video Playback and Decoding](#video-playback-and-decoding)

### Part 6: Advanced Topics
21. [Multi-Window Management](#multi-window-management)
22. [File Storage System](#file-storage-system)
23. [Performance Optimization](#performance-optimization)
24. [Cross-Platform Deployment](#cross-platform-deployment)

---

## Part 1: Foundations

### Environment Setup and Project Creation

#### System Requirements
- **.NET SDK**: 9.0 or higher
- **Operating System**: Windows, Linux, macOS, iOS, Android
- **IDE**: Visual Studio, Visual Studio Code, or JetBrains Rider

#### Create a New Project

```bash
# Clone or get the StarWorks framework
git clone https://github.com/AstralPlaneGames/StarWorks.git

# Create a new console app project
dotnet new console -n MyGameProject
cd MyGameProject

# Add the StarWorks NuGet package (if available)
# Or add a direct project reference
```

#### Project File Configuration (.csproj)

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net9.0</TargetFramework>
    <StartupObject>MyGame.Program</StartupObject>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="../StarWorks/StarWorks.csproj" />
  </ItemGroup>
</Project>
```

---

### Game Class Basics

#### Understanding the Game Base Class

In StarWorks, every game must inherit from the `Game` class. It is the main entry point of your game.

```csharp
using MoonWorks;
using MoonWorks.Graphics;

namespace MyGame;

class MyFirstGame : Game
{
    public MyFirstGame() : base(
        new WindowCreateInfo
        {
            WindowWidth = 1280,
            WindowHeight = 720,
            WindowTitle = "StarWorks Game",
            ScreenMode = ScreenMode.Windowed,
            PresentMode = PresentMode.Mailbox  // or Immediate, Fifo
        },
        AudioDeviceCreateInfo.Default(),
        frameLimiterSettings: new FramePacingSettings()
    )
    {
    }

    public override void Init()
    {
        // Initialize resources: shaders, textures, buffers, etc.
        Window.SetTitle("My First Game");
    }

    public override void Update(TimeSpan delta)
    {
        // Update game logic
    }

    public override void Draw(double alpha)
    {
        // Draw game: submit render commands
    }

    public override void Destroy()
    {
        // Clean up resources
    }

    static void Main(string[] args)
    {
        var game = new MyFirstGame();
        game.Run();
    }
}
```

#### Core Properties of Game

| Property | Type | Purpose |
|------|------|------|
| `GraphicsDevice` | GraphicsDevice | Manages graphics resources and rendering operations |
| `AudioDevice` | AudioDevice | Audio playback device |
| `VideoDevice` | VideoDevice | Video decoding device |
| `Inputs` | Inputs | Input management (keyboard, mouse, gamepad) |
| `MainWindow` | Window | Main game window |
| `RootTitleStorage` | TitleStorage | Application directory (read-only assets) |
| `UserStorage` | UserStorage | User documents directory (read/write) |

---

### Your First Triangle

#### Minimal Rendering Example

To render a triangle, you need:
1. Shader programs (vertex + fragment)
2. A graphics pipeline
3. Vertex data or buffers

#### Writing Shaders

**Vertex Shader** (triangle.vert, HLSL):
```hlsl
cbuffer MatrixBlock : register(b0)
{
    float4x4 ViewProjection;
};

struct VS_INPUT
{
    float3 Position : POSITION;
    float4 Color : COLOR;
};

struct VS_OUTPUT
{
    float4 Position : SV_POSITION;
    float4 Color : COLOR;
};

VS_OUTPUT main(VS_INPUT input)
{
    VS_OUTPUT output;
    output.Position = mul(float4(input.Position, 1.0), ViewProjection);
    output.Color = input.Color;
    return output;
}
```

**Fragment Shader** (triangle.frag):
```hlsl
struct PS_INPUT
{
    float4 Position : SV_POSITION;
    float4 Color : COLOR;
};

float4 main(PS_INPUT input) : SV_TARGET
{
    return input.Color;
}
```

#### C# Implementation

```csharp
using MoonWorks;
using MoonWorks.Graphics;
using System.Numerics;

class TriangleGame : Game
{
    GraphicsPipeline Pipeline;
    Buffer VertexBuffer;
    Buffer IndexBuffer;

    struct PositionColorVertex
    {
        public Vector3 Position;
        public Color Color;

        public static VertexElementDescription[] VertexElements => new VertexElementDescription[]
        {
            new VertexElementDescription
            {
                Slot = 0,
                Format = VertexElementFormat.Vector3,
                Name = "POSITION",
                Offset = 0
            },
            new VertexElementDescription
            {
                Slot = 0,
                Format = VertexElementFormat.Color,
                Name = "COLOR",
                Offset = 12
            }
        };
    }

    public override void Init()
    {
        // Load shaders
        Shader vertShader = Shader.Create(
            GraphicsDevice,
            RootTitleStorage,
            "triangle.vert",
            ShaderStage.Vertex,
            ShaderCross.ShaderFormat.HLSL
        );

        Shader fragShader = Shader.Create(
            GraphicsDevice,
            RootTitleStorage,
            "triangle.frag",
            ShaderStage.Fragment,
            ShaderCross.ShaderFormat.HLSL
        );

        // Create pipeline
        GraphicsPipelineCreateInfo pipelineInfo = new GraphicsPipelineCreateInfo
        {
            AttachmentInfo = new GraphicsAttachmentInfo(Window.SwapchainFormat),
            VertexShader = vertShader,
            FragmentShader = fragShader,
            VertexInputState = new VertexInputState(
                PositionColorVertex.VertexElements
            ),
            TopologyState = new GraphicsPipelineTopologyStateCreateInfo
            {
                Topology = Topology.TriangleList,
            }
        };

        Pipeline = GraphicsPipeline.Create(GraphicsDevice, pipelineInfo);

        // Create vertex data
        PositionColorVertex[] vertices = new PositionColorVertex[]
        {
            new PositionColorVertex
            {
                Position = new Vector3(0, -0.5f, 0),
                Color = Color.Red
            },
            new PositionColorVertex
            {
                Position = new Vector3(0.5f, 0.5f, 0),
                Color = Color.Green
            },
            new PositionColorVertex
            {
                Position = new Vector3(-0.5f, 0.5f, 0),
                Color = Color.Blue
            }
        };

        // Upload vertex data to GPU
        VertexBuffer = Buffer.Create<PositionColorVertex>(
            GraphicsDevice,
            BufferUsageFlags.Vertex,
            3
        );

        var uploadBuffer = TransferBuffer.Create<PositionColorVertex>(
            GraphicsDevice,
            TransferBufferUsage.Upload,
            3
        );

        var span = uploadBuffer.Map<PositionColorVertex>(false);
        vertices.CopyTo(span);
        uploadBuffer.Unmap();

        var cmdbuf = GraphicsDevice.AcquireCommandBuffer();
        var copyPass = cmdbuf.BeginCopyPass();
        copyPass.UploadToBuffer(uploadBuffer, VertexBuffer, false);
        cmdbuf.EndCopyPass(copyPass);
        GraphicsDevice.Submit(cmdbuf);

        uploadBuffer.Dispose();

        // Index buffer
        uint[] indices = new uint[] { 0, 1, 2 };
        IndexBuffer = Buffer.Create<uint>(
            GraphicsDevice,
            BufferUsageFlags.Index,
            3
        );

        // Upload index data (same process)
        // Omitted for brevity...
    }

    public override void Update(TimeSpan delta)
    {
    }

    public override void Draw(double alpha)
    {
        Matrix4x4 viewProj = Matrix4x4.CreateOrthographicOffCenter(
            -1, 1, -1, 1, 0, -1
        );

        CommandBuffer cmdbuf = GraphicsDevice.AcquireCommandBuffer();
        Texture swapchainTexture = cmdbuf.AcquireSwapchainTexture(MainWindow);

        if (swapchainTexture != null)
        {
            RenderPass renderPass = cmdbuf.BeginRenderPass(
                new ColorTargetInfo(swapchainTexture, Color.Black)
            );

            renderPass.BindGraphicsPipeline(Pipeline);
            renderPass.BindVertexBuffers(VertexBuffer);
            renderPass.BindIndexBuffer(IndexBuffer, IndexElementSize.ThirtyTwo);
            cmdbuf.PushVertexUniformData(viewProj);
            renderPass.DrawIndexedPrimitives(3, 1, 0, 0, 0);

            cmdbuf.EndRenderPass(renderPass);
        }

        GraphicsDevice.Submit(cmdbuf);
    }

    public override void Destroy()
    {
        Pipeline.Dispose();
        VertexBuffer.Dispose();
        IndexBuffer.Dispose();
    }
}
```

---

### Understanding the Game Loop

In StarWorks, the game loop is managed by the `Run()` method.

```
Run()
  ├─ Init() - called once for initialization
  └─ Loop:
      ├─ IsRunning check
      ├─ Update(deltaTime) - update game logic
      ├─ Draw(alpha) - render
      └─ frame sync (via PresentMode)
```

#### Key Parameters

**PresentMode** - frame presentation mode:
- `Mailbox`: no vertical sync wait, lowest latency (recommended for full-screen games)
- `Fifo`: locked to refresh rate (60Hz, 120Hz, etc.)
- `Immediate`: present immediately, may tear (useful for benchmarks)

**FrameLimiterSettings** - framerate cap:
```csharp
new FramePacingSettings
{
    Mode = FramePacingMode.Capped,
    TargetFrameRate = 60  // cap at 60 FPS
}
```

---

## Part 2: Graphics System

### Vertex Buffers and Indices

#### Why Buffers Are Needed

For GPU rendering, vertex data must live in GPU memory rather than CPU memory. Buffers are the abstraction of GPU memory resources.

#### Vertex Structure Definition

```csharp
using System.Numerics;

struct PositionColorVertex
{
    public Vector3 Position;      // position
    public Vector4 Color;         // RGBA color

    public static VertexElementDescription[] Layout => new VertexElementDescription[]
    {
        new VertexElementDescription
        {
            Slot = 0,
            Location = 0,
            Format = VertexElementFormat.Vector3,
            Name = "POSITION",
            Offset = 0
        },
        new VertexElementDescription
        {
            Slot = 0,
            Location = 1,
            Format = VertexElementFormat.Vector4,
            Name = "COLOR",
            Offset = 12
        }
    };
}
```

#### Creating a Vertex Buffer

```csharp
// Define vertex data
PositionColorVertex[] vertices = new PositionColorVertex[]
{
    new() { Position = new Vector3(0, 1, 0), Color = new Vector4(1, 0, 0, 1) },
    new() { Position = new Vector3(1, -1, 0), Color = new Vector4(0, 1, 0, 1) },
    new() { Position = new Vector3(-1, -1, 0), Color = new Vector4(0, 0, 1, 1) }
};

// Step 1: Create TransferBuffer (CPU->GPU staging)
TransferBuffer uploadBuffer = TransferBuffer.Create<PositionColorVertex>(
    GraphicsDevice,
    TransferBufferUsage.Upload,
    vertices.Length
);

// Step 2: Map memory and copy data
var span = uploadBuffer.Map<PositionColorVertex>(false);
vertices.CopyTo(span);
uploadBuffer.Unmap();

// Step 3: Create actual GPU buffer
Buffer vertexBuffer = Buffer.Create<PositionColorVertex>(
    GraphicsDevice,
    BufferUsageFlags.Vertex,
    vertices.Length
);

// Step 4: Submit copy command to GPU
CommandBuffer cmdbuf = GraphicsDevice.AcquireCommandBuffer();
CopyPass copyPass = cmdbuf.BeginCopyPass();
copyPass.UploadToBuffer(uploadBuffer, vertexBuffer, false);
cmdbuf.EndCopyPass(copyPass);
GraphicsDevice.Submit(cmdbuf);

uploadBuffer.Dispose();
```

#### Index Buffer

Index buffers allow vertex reuse and reduce memory usage.

```csharp
// A cube typically defined with 24 unique vertices
PositionColorVertex[] cubeVertices = new PositionColorVertex[24];

// Indices: 6 faces, each face has 2 triangles (6 indices)
uint[] cubeIndices = new uint[]
{
    // Front
    0, 1, 2,    2, 3, 0,
    // Back
    4, 6, 5,    6, 7, 5,
    // Left
    8, 9, 10,   10, 11, 8,
    // Right
    12, 14, 13, 14, 15, 13,
    // Top
    16, 18, 17, 18, 19, 17,
    // Bottom
    20, 21, 22, 22, 23, 20
};

// Create index buffer
Buffer indexBuffer = Buffer.Create<uint>(
    GraphicsDevice,
    BufferUsageFlags.Index,
    cubeIndices.Length
);

// Upload index data (same process as vertex buffer)
```

#### Rendering with Buffers

```csharp
RenderPass renderPass = cmdbuf.BeginRenderPass(
    new ColorTargetInfo(swapchainTexture, Color.Black)
);

renderPass.BindGraphicsPipeline(pipeline);
renderPass.BindVertexBuffers(vertexBuffer, 0);  // bind vertex buffer
renderPass.BindIndexBuffer(indexBuffer, IndexElementSize.ThirtyTwo);  // bind index buffer

// Draw command
// Parameters: (indexCount, instanceCount, firstIndex, vertexOffset, firstInstance)
renderPass.DrawIndexedPrimitives(36, 1, 0, 0, 0);

cmdbuf.EndRenderPass(renderPass);
```

---

### Texture System Basics

#### Texture Fundamentals

A texture is image data stored on the GPU, used for surface detail, shading, and more.

#### Loading Textures

```csharp
// Method 1: Load from file
ResourceUploader uploader = new ResourceUploader(GraphicsDevice);

Texture textureFromPNG = uploader.CreateTexture2DFromCompressed(
    RootTitleStorage,
    "Assets/Textures/wood.png",
    TextureFormat.R8G8B8A8Unorm,
    TextureUsageFlags.Sampler
);

uploader.Upload();
uploader.Dispose();

// Method 2: Create an empty texture
Texture renderTarget = Texture.CreateRenderTarget(
    GraphicsDevice,
    TextureFormat.R8G8B8A8Unorm,
    1024,
    768
);
```

#### Samplers

Samplers define how textures are sampled by the GPU.

```csharp
// Point sampling (nearest)
Sampler pointSampler = Sampler.Create(
    GraphicsDevice,
    SamplerCreateInfo.PointClamp
);

// Linear sampling (bilinear)
Sampler linearSampler = Sampler.Create(
    GraphicsDevice,
    SamplerCreateInfo.LinearClamp
);

// Anisotropic sampling
Sampler anisotropicSampler = Sampler.Create(
    GraphicsDevice,
    new SamplerCreateInfo
    {
        AddressModeU = SamplerAddressMode.Clamp,
        AddressModeV = SamplerAddressMode.Clamp,
        Filter = Filter.Linear,
        AnisotropyEnable = true,
        MaxAnisotropy = 16
    }
);
```

#### Binding Textures and Samplers

```csharp
// In render pass
renderPass.BindFragmentSamplers(
    new TextureSamplerBinding(myTexture, mySampler)
);
```

#### Texture Address Modes

```csharp
// Common address modes
SamplerAddressMode.Clamp,        // clamp to edge
SamplerAddressMode.Wrap,         // repeat
SamplerAddressMode.MirroredWrap, // mirrored repeat
SamplerAddressMode.ClampToEdge,  // edge clamp behavior
```

---

### Shader Programming

#### Shader Types

StarWorks supports GLSL (SPIR-V) and HLSL shader workflows.

#### Basic Vertex Shader

```glsl
// Vertex shader example (GLSL)
#version 450

layout(location = 0) in vec3 Position;
layout(location = 1) in vec2 TexCoord;

layout(set = 0, binding = 0, std140) uniform UBO
{
    mat4 ViewProj;
};

layout(location = 0) out vec2 outTexCoord;

void main()
{
    gl_Position = ViewProj * vec4(Position, 1.0);
    outTexCoord = TexCoord;
}
```

#### Basic Fragment Shader

```glsl
// Fragment shader example
#version 450

layout(location = 0) in vec2 inTexCoord;
layout(set = 1, binding = 0) uniform sampler2D MainTexture;

layout(location = 0) out vec4 FragColor;

void main()
{
    FragColor = texture(MainTexture, inTexCoord);
}
```

#### Loading Shaders

```csharp
Shader vertShader = Shader.Create(
    GraphicsDevice,
    RootTitleStorage,
    "BasicTexturedQuad.vert",  // file path
    "main",                     // entry point
    ShaderCross.ShaderFormat.SPIRV,
    ShaderStage.Vertex
);

Shader fragShader = Shader.Create(
    GraphicsDevice,
    RootTitleStorage,
    "BasicTexturedQuad.frag",
    "main",
    ShaderCross.ShaderFormat.SPIRV,
    ShaderStage.Fragment
);
```

#### Passing Uniform Data

```csharp
// Vertex shader uniform
Matrix4x4 viewOrthogonal = Matrix4x4.CreateOrthographicOffCenter(
    0, 1280, 720, 0, 0, -1
);

RenderPass renderPass = cmdbuf.BeginRenderPass(...);
renderPass.BindGraphicsPipeline(pipeline);
cmdbuf.PushVertexUniformData(viewOrthogonal);  // push data
renderPass.DrawPrimitives(3, 1, 0, 0);

// Fragment shader uniform requires the appropriate binding slot setup
```

---

### Pipeline State Management

#### Creating a GraphicsPipeline

```csharp
GraphicsPipelineCreateInfo pipelineInfo = new GraphicsPipelineCreateInfo
{
    // Output attachment formats
    AttachmentInfo = new GraphicsAttachmentInfo(
        colorFormat: Window.SwapchainFormat,
        depthStencilFormat: TextureFormat.D32Float
    ),

    // Shaders
    VertexShader = vertShader,
    FragmentShader = fragShader,

    // Vertex input layout
    VertexInputState = new VertexInputState(
        PositionColorVertex.VertexElements
    ),

    // Topology
    TopologyState = new GraphicsPipelineTopologyStateCreateInfo
    {
        Topology = Topology.TriangleList,
        PrimitiveRestartEnable = false
    },

    // Rasterization
    RasterizerState = new GraphicsPipelineRasterizerStateCreateInfo
    {
        CullMode = CullMode.Back,              // back-face culling
        CCWFrontFace = true,                   // counter-clockwise is front
        FillMode = FillMode.Fill,              // fill mode
        DepthOffsetEnable = false
    },

    // Depth/stencil
    DepthStencilState = new GraphicsPipelineDepthStencilStateCreateInfo
    {
        DepthTestEnable = true,
        DepthWriteEnable = true,
        CompareOp = CompareOp.LessOrEqual
    },

    // Color blending
    ColorBlendState = new GraphicsPipelineColorBlendStateCreateInfo(
        new ColorBlendAttachmentState()
    ),

    // Multisampling
    MultisampleState = new GraphicsPipelineMultisampleStateCreateInfo
    {
        Samples = SampleCount.One,
        SampleMask = 0xffffffff
    }
};

GraphicsPipeline pipeline = GraphicsPipeline.Create(
    GraphicsDevice,
    pipelineInfo
);
```

#### Common Pipeline Configurations

```csharp
// Opaque pipeline
var opaquePipelineInfo = new GraphicsPipelineCreateInfo
{
    RasterizerState = new GraphicsPipelineRasterizerStateCreateInfo
    {
        CullMode = CullMode.Back,
        FillMode = FillMode.Fill
    },
    DepthStencilState = new GraphicsPipelineDepthStencilStateCreateInfo
    {
        DepthTestEnable = true,
        DepthWriteEnable = true,
        CompareOp = CompareOp.LessOrEqual
    },
    // ...
};

// Transparent pipeline (disable depth write)
var transparentPipelineInfo = new GraphicsPipelineCreateInfo
{
    DepthStencilState = new GraphicsPipelineDepthStencilStateCreateInfo
    {
        DepthTestEnable = true,
        DepthWriteEnable = false,
        CompareOp = CompareOp.LessOrEqual
    },
    ColorBlendState = new GraphicsPipelineColorBlendStateCreateInfo(
        new ColorBlendAttachmentState
        {
            BlendEnable = true,
            ColorBlendOp = BlendOp.Add,
            SrcColorBlendFactor = BlendFactor.SrcAlpha,
            DstColorBlendFactor = BlendFactor.OneMinusSrcAlpha,
            // ...
        }
    ),
    // ...
};
```

---

### 2D Sprite Rendering

#### Sprite Structure

```csharp
struct Sprite
{
    public Vector2 Position;
    public float Rotation;
    public Vector2 Scale;
    public Vector4 Color;
    public Rectangle SourceRect;  // texture coordinates
}
```

#### CPU Sprite Batching

This is the most flexible but also the slowest method. See `CPUSpriteBatchExample.cs`.

```csharp
const int SPRITE_COUNT = 8192;

struct SpriteInstanceData
{
    public Vector3 Position;
    public float Rotation;
    public Vector2 Size;
    public Vector4 Color;
}

SpriteInstanceData[] spriteData = new SpriteInstanceData[SPRITE_COUNT];

// In Draw each frame:
for (int i = 0; i < SPRITE_COUNT; i++)
{
    // Build sprite transform
    Matrix4x4 transform =
        Matrix4x4.CreateScale(spriteData[i].Size.X, spriteData[i].Size.Y, 1) *
        Matrix4x4.CreateRotationZ(spriteData[i].Rotation) *
        Matrix4x4.CreateTranslation(spriteData[i].Position);

    // Generate vertices from transform
    // ...
}
```

#### GPU Sprite Batching (Compute Shader)

A more efficient approach is to use compute shaders. See `ComputeSpriteBatchExample.cs`.

```csharp
// Use ComputePipeline to process sprite transforms on GPU
ComputePipeline computePipeline = ComputePipeline.Create(...)
ComputePass computePass = cmdbuf.BeginComputePass();
computePass.BindComputePipeline(computePipeline);
// Bind data and dispatch...
cmdbuf.EndComputePass(computePass);
```

---

## Part 3: Advanced Graphics

### 3D Geometry Rendering

#### Cube Generation

```csharp
void GenerateCubeVertices(
    out PositionColorVertex[] vertices,
    out uint[] indices)
{
    vertices = new PositionColorVertex[24];
    indices = new uint[36];

    // Front (z=1)
    vertices[0] = new PositionColorVertex(-1, -1, 1);
    vertices[1] = new PositionColorVertex(1, -1, 1);
    vertices[2] = new PositionColorVertex(1, 1, 1);
    vertices[3] = new PositionColorVertex(-1, 1, 1);

    // Back (z=-1)
    vertices[4] = new PositionColorVertex(-1, -1, -1);
    vertices[5] = new PositionColorVertex(-1, 1, -1);
    vertices[6] = new PositionColorVertex(1, 1, -1);
    vertices[7] = new PositionColorVertex(1, -1, -1);

    // ... other 4 faces

    // Triangle indices
    indices = new uint[]
    {
        // Front
        0, 1, 2, 2, 3, 0,
        // Back
        4, 6, 5, 6, 7, 4,
        // ... other faces
    };
}
```

#### Matrix Transformations

```csharp
// Model matrix (model space -> world space)
Matrix4x4 modelMatrix = Matrix4x4.CreateTranslation(new Vector3(0, 0, 5)) *
                        Matrix4x4.CreateRotationY((float)gameTime.TotalGameTime.TotalSeconds);

// View matrix (world space -> camera space)
Vector3 cameraPosition = new Vector3(0, 2, -5);
Vector3 targetPosition = Vector3.Zero;
Vector3 upDirection = Vector3.UnitY;
Matrix4x4 viewMatrix = Matrix4x4.CreateLookAt(
    cameraPosition,
    targetPosition,
    upDirection
);

// Projection matrix (camera space -> clip space)
float fov = MathHelper.PiOver4;
float aspectRatio = 1280f / 720f;
Matrix4x4 projMatrix = Matrix4x4.CreatePerspectiveFieldOfView(
    fov,
    aspectRatio,
    0.1f,
    1000f
);

// Combine to ViewProj
Matrix4x4 viewProj = modelMatrix * viewMatrix * projMatrix;
cmdbuf.PushVertexUniformData(viewProj);
```

#### Cubemaps (Including Skyboxes)

```csharp
// Load cubemap texture
Texture cubemap = resourceUploader.CreateTextureCubeFromCompressed(
    RootTitleStorage,
    "Assets/Textures/skybox",  // contains posx.png, negx.png, posy.png, etc.
    TextureFormat.R8G8B8A8Unorm,
    TextureUsageFlags.Sampler
);

// Sample in fragment shader
// vec3 direction = normalize(vertexPosition);
// vec4 color = texture(cubemapSampler, direction);
```

---

### Depth Testing and Stencil Buffer

#### Depth Buffer

```csharp
// Create a depth render target
Texture depthTexture = Texture.CreateRenderTarget(
    GraphicsDevice,
    TextureFormat.D32Float,
    1280,
    720
);

// Specify depth format in pipeline
GraphicsPipelineCreateInfo pipelineInfo = new GraphicsPipelineCreateInfo
{
    AttachmentInfo = new GraphicsAttachmentInfo(
        Window.SwapchainFormat,
        depthTexture.Format
    ),
    DepthStencilState = new GraphicsPipelineDepthStencilStateCreateInfo
    {
        DepthTestEnable = true,
        DepthWriteEnable = true,
        CompareOp = CompareOp.LessOrEqual
    }
};

// Bind depth attachment in render pass
RenderPass renderPass = cmdbuf.BeginRenderPass(
    colorTargetInfo: new ColorTargetInfo(swapchainTexture, Color.Black),
    depthStencilTargetInfo: new DepthStencilTargetInfo(depthTexture)
);
```

#### Stencil Testing

Stencil buffers are useful for shadows, silhouettes, and masking effects.

```csharp
// Enable stencil operations in pipeline
DepthStencilState = new GraphicsPipelineDepthStencilStateCreateInfo
{
    StencilTestEnable = true,
    FrontStencilState = new StencilOpState
    {
        CompareOp = CompareOp.Always,
        PassOp = StencilOp.Replace,
        FailOp = StencilOp.Keep,
        DepthFailOp = StencilOp.Keep
    },
    BackStencilState = new StencilOpState
    {
        CompareOp = CompareOp.Always,
        PassOp = StencilOp.Replace,
        FailOp = StencilOp.Keep,
        DepthFailOp = StencilOp.Keep
    },
    CompareMask = 0xff,
    WriteMask = 0xff
}
```

#### Depth Sampling

Reading depth in shaders:

```glsl
#version 450

layout(set = 1, binding = 0) uniform sampler2D DepthTexture;

void main()
{
    float depth = texture(DepthTexture, uv).r;
    // use depth value for post-processing
}
```

---

### Multisample Anti-Aliasing (MSAA)

#### MSAA Configuration

```csharp
// MSAA texture
Texture msaaTexture = Texture.CreateRenderTarget(
    GraphicsDevice,
    TextureFormat.R8G8B8A8Unorm,
    1280,
    720,
    sampleCount: SampleCount.Eight
);

// Pipeline configuration
GraphicsPipelineCreateInfo pipelineInfo = new GraphicsPipelineCreateInfo
{
    MultisampleState = new GraphicsPipelineMultisampleStateCreateInfo
    {
        Samples = SampleCount.Eight,
        SampleMask = 0xffffffff
    },
    // ...
};

// Render
RenderPass renderPass = cmdbuf.BeginRenderPass(
    new ColorTargetInfo(msaaTexture, ...)
);
```

#### MSAA with Depth

```csharp
Texture msaaDepthTexture = Texture.CreateRenderTarget(
    GraphicsDevice,
    TextureFormat.D32Float,
    1280,
    720,
    sampleCount: SampleCount.Eight
);

RenderPass renderPass = cmdbuf.BeginRenderPass(
    colorTargetInfo: new ColorTargetInfo(msaaTexture, ...),
    depthStencilTargetInfo: new DepthStencilTargetInfo(msaaDepthTexture)
);
```

Reference example: `DepthMSAAExample.cs`

---

### Compute Shaders

#### Compute Pipeline Basics

Compute shaders run parallel workloads on the GPU.

```glsl
#version 450

layout(local_size_x = 16, local_size_y = 16) in;

layout(set = 0, binding = 0, rgba8) uniform image2D TargetTexture;

void main()
{
    ivec2 pixelCoord = ivec2(gl_GlobalInvocationID.xy);
    vec4 pixelColor = vec4(1.0, 0.0, 0.0, 1.0);  // red
    imageStore(TargetTexture, pixelCoord, pixelColor);
}
```

#### Creating a Compute Pipeline in C#

```csharp
Shader computeShader = Shader.Create(
    GraphicsDevice,
    RootTitleStorage,
    "ComputeShader.comp",
    "main",
    ShaderCross.ShaderFormat.SPIRV,
    ShaderStage.Compute
);

ComputePipeline computePipeline = ComputePipeline.Create(
    GraphicsDevice,
    computeShader
);

// Create target texture
Texture targetTexture = Texture.CreateRenderTarget(
    GraphicsDevice,
    TextureFormat.R8G8B8A8Unorm,
    1024,
    1024
);

// Dispatch compute work
CommandBuffer cmdbuf = GraphicsDevice.AcquireCommandBuffer();
ComputePass computePass = cmdbuf.BeginComputePass();

computePass.BindComputePipeline(computePipeline);
computePass.BindComputeTextures(new Texture[] { targetTexture });
computePass.Dispatch(1024 / 16, 1024 / 16, 1);

cmdbuf.EndComputePass(computePass);
GraphicsDevice.Submit(cmdbuf);
```

Reference examples: `BasicComputeExample.cs`, `ComputeSpriteBatchExample.cs`

---

### Render Targets

#### Off-Screen Rendering

```csharp
// Create a 2D render texture
Texture renderTexture2D = Texture.CreateRenderTarget(
    GraphicsDevice,
    TextureFormat.R8G8B8A8Unorm,
    512,
    512
);

// Render into texture
RenderPass renderPass = cmdbuf.BeginRenderPass(
    colorTargetInfo: new ColorTargetInfo(renderTexture2D, Color.Black)
);

renderPass.BindGraphicsPipeline(pipeline);
renderPass.DrawPrimitives(3, 1, 0, 0);

cmdbuf.EndRenderPass(renderPass);

// Then sample renderTexture2D as a regular texture
```

#### Cubemap Render Targets

Generate procedural cubemaps (for example, environment maps):

```csharp
// Create cubemap render target
Texture cubemap = Texture.CreateRenderTarget(
    GraphicsDevice,
    TextureFormat.R8G8B8A8Unorm,
    512,
    512,
    isCube: true
);

// Render each of the 6 cubemap faces
for (int i = 0; i < 6; i++)
{
    RenderPass renderPass = cmdbuf.BeginRenderPass(
        colorTargetInfo: new ColorTargetInfo(cubemap, Color.Black),
        cubeFace: (CubeFace)i
    );
    // Render this face...
    cmdbuf.EndRenderPass(renderPass);
}
```

Reference example: `RenderTextureCubeExample.cs`

---

## Part 4: Interaction and Input

### Keyboard Input Handling

#### Basic Key Polling

```csharp
public override void Update(TimeSpan delta)
{
    // Get currently pressed keys
    KeyCode[] pressedKeys = Inputs.Keyboard.GetPressedKeys();

    // Check specific keys
    if (Inputs.Keyboard.IsPressed(KeyCode.Escape))
    {
        Exit();
    }

    // WASD movement
    if (Inputs.Keyboard.IsPressed(KeyCode.W))
    {
        cameraPosition += Vector3.UnitZ * moveSpeed * (float)delta.TotalSeconds;
    }
    if (Inputs.Keyboard.IsPressed(KeyCode.S))
    {
        cameraPosition -= Vector3.UnitZ * moveSpeed * (float)delta.TotalSeconds;
    }
    if (Inputs.Keyboard.IsPressed(KeyCode.A))
    {
        cameraPosition -= Vector3.UnitX * moveSpeed * (float)delta.TotalSeconds;
    }
    if (Inputs.Keyboard.IsPressed(KeyCode.D))
    {
        cameraPosition += Vector3.UnitX * moveSpeed * (float)delta.TotalSeconds;
    }
}
```

#### Keyboard Events

```csharp
public override void Init()
{
    // Subscribe keyboard events
    Inputs.Keyboard.KeyDown += OnKeyDown;
    Inputs.Keyboard.KeyUp += OnKeyUp;
    Inputs.Keyboard.TextInput += OnTextInput;
}

private void OnKeyDown(KeyCode key)
{
    Logger.LogInfo($"Key pressed: {key}");
}

private void OnKeyUp(KeyCode key)
{
    Logger.LogInfo($"Key released: {key}");
}

private void OnTextInput(char inputChar)
{
    Logger.LogInfo($"Text input: {inputChar}");
}

public override void Destroy()
{
    Inputs.Keyboard.KeyDown -= OnKeyDown;
    Inputs.Keyboard.KeyUp -= OnKeyUp;
    Inputs.Keyboard.TextInput -= OnTextInput;
}
```

---

### Mouse and Gamepad

#### Mouse Input

```csharp
public override void Update(TimeSpan delta)
{
    // Mouse position (relative to window)
    (int x, int y) = Inputs.Mouse.Position;

    // Wheel
    int wheelDelta = Inputs.Mouse.WheelDelta;
    if (wheelDelta > 0)
    {
        cameraDistance -= zoomSpeed * (float)delta.TotalSeconds;
    }
    else if (wheelDelta < 0)
    {
        cameraDistance += zoomSpeed * (float)delta.TotalSeconds;
    }

    // Buttons
    if (Inputs.Mouse.IsPressed(MouseButton.Left))
    {
        // Left button pressed
    }

    if (Inputs.Mouse.IsPressed(MouseButton.Right))
    {
        // Right button pressed
    }

    // Relative mouse mode (FPS style)
    Window.SetRelativeMouseMode(true);
    (int relX, int relY) = Inputs.Mouse.RelativePosition;
}
```

#### Gamepad Input

```csharp
public override void Update(TimeSpan delta)
{
    // Check connected gamepad
    if (!Inputs.Gamepad.IsConnected(0))
    {
        return;
    }

    // Sticks
    float leftStickX = Inputs.Gamepad.GetAxis(0, GamepadAxis.LeftX);
    float leftStickY = Inputs.Gamepad.GetAxis(0, GamepadAxis.LeftY);

    // Apply deadzone
    if (MathF.Abs(leftStickX) < 0.1f) leftStickX = 0;
    if (MathF.Abs(leftStickY) < 0.1f) leftStickY = 0;

    // Triggers
    float leftTrigger = Inputs.Gamepad.GetAxis(0, GamepadAxis.LeftTrigger);
    float rightTrigger = Inputs.Gamepad.GetAxis(0, GamepadAxis.RightTrigger);

    // Buttons
    if (Inputs.Gamepad.IsPressed(0, GamepadButton.Start))
    {
        PauseGame();
    }

    if (Inputs.Gamepad.IsPressed(0, GamepadButton.A))
    {
        Jump();
    }
}
```

---

### Virtual Button System

Virtual buttons allow keyboard, mouse, and gamepad mapping to logical actions.

```csharp
public class InputManager
{
    private Dictionary<string, VirtualButtons> virtualButtons;

    public InputManager(Inputs inputs)
    {
        virtualButtons = new Dictionary<string, VirtualButtons>
        {
            { "Move_Forward", new VirtualButtons(new KeyCode[] { KeyCode.W }) },
            { "Move_Backward", new VirtualButtons(new KeyCode[] { KeyCode.S }) },
            { "Move_Left", new VirtualButtons(new KeyCode[] { KeyCode.A }) },
            { "Move_Right", new VirtualButtons(new KeyCode[] { KeyCode.D }) },
            { "Jump", new VirtualButtons(
                new KeyCode[] { KeyCode.Space },
                new GamepadButton[] { GamepadButton.A }
            )},
        };
    }

    public bool IsPressed(string actionName)
    {
        return virtualButtons[actionName].IsPressed;
    }

    public void Update()
    {
        foreach (var vButton in virtualButtons.Values)
        {
            vButton.Update();
        }
    }
}

// Usage
public override void Update(TimeSpan delta)
{
    inputManager.Update();

    if (inputManager.IsPressed("Move_Forward"))
    {
        MoveForward();
    }

    if (inputManager.IsPressed("Jump"))
    {
        Jump();
    }
}
```

---

## Part 5: Audio and Video

### Audio System Basics

#### Audio Initialization

```csharp
class MyGame : Game
{
    public MyGame() : base(
        new WindowCreateInfo { /* ... */ },
        AudioDeviceCreateInfo.Default(),
        // ...
    ) { }
}
```

#### Loading and Playing Sound

```csharp
// Load sound file
AudioBuffer soundEffect = new AudioBuffer(
    AudioDevice,
    RootTitleStorage,
    "Assets/Sounds/jump.ogg"
);

// Create source voice and play
SourceVoice sourceVoice = AudioDevice.CreateSourceVoice(soundEffect);
sourceVoice.Play();
```

#### Audio Buffers and Streaming Playback

```csharp
// Background music (streaming)
SourceVoice musicVoice = AudioDevice.CreateSourceVoice(
    AudioFormat.Stereo, 44100
);

// Load OGG music
AudioBuffer musicBuffer = new AudioBuffer(
    AudioDevice,
    RootTitleStorage,
    "Assets/Music/background.ogg",
    isStream: true
);

musicVoice.SubmitBuffer(musicBuffer);
musicVoice.Play();

// Volume control
musicVoice.Volume = 0.8f;  // 0-1 range
```

#### Audio Mixing

```csharp
// Create submix bus
SubmixVoice effectsSubmix = AudioDevice.CreateSubmixVoice();
effectsSubmix.Volume = 0.7f;

// Route sound category
SourceVoice jumpSFX = AudioDevice.CreateSourceVoice();
jumpSFX.SetOutputVoices(new SendDescriptor[]
{
    new SendDescriptor { SubmixVoice = effectsSubmix }
});
```

#### Audio Fade In/Out

```csharp
// Create audio tween
AudioTween volumeTween = new AudioTween(
    sourceVoice,
    AudioTween.Property.Volume,
    startValue: 0f,
    endValue: 1f,
    duration: 2f,
    easing: EasingType.Linear
);

// Update tween
public override void Update(TimeSpan delta)
{
    if (volumeTween.Update((float)delta.TotalSeconds))
    {
        // tween finished
    }
}
```

---

### 3D Spatial Audio

#### AudioListener and AudioEmitter

```csharp
// Create listener (player/camera)
AudioListener listener = new AudioListener
{
    Position = cameraPosition,
    Forward = cameraForward,
    Up = Vector3.UnitY,
    Velocity = cameraVelocity
};

// Create emitter (object in world)
AudioEmitter emitter = new AudioEmitter
{
    Position = enemyPosition,
    Forward = Vector3.UnitZ,
    Up = Vector3.UnitY,
    Velocity = enemyVelocity
};

// Compute 3D audio parameters
SourceVoice enemySound = AudioDevice.CreateSourceVoice(...);
AudioListener.CalculateEffectiveParameters(
    listener,
    emitter,
    out var outputMatrix
);
enemySound.SetOutputMatrix(outputMatrix);
```

---

### Video Playback and Decoding

#### Ogg Theora Video

```csharp
// Load video file
VideoAV1 video = new VideoAV1(
    VideoDevice,
    RootTitleStorage,
    "Assets/Videos/intro.ogv"
);

// Get video frame
YUVFramebuffer yuvFramebuffer = video.GetFrame();

// Create render texture for YUV frame
Texture yuvTexture = Texture.CreateRenderTarget(
    GraphicsDevice,
    TextureFormat.R8G8B8A8Unorm,
    yuvFramebuffer.Width,
    yuvFramebuffer.Height
);
```

#### Video Sync

```csharp
private double videoTime = 0;
private VideoAV1 video;

public override void Update(TimeSpan delta)
{
    videoTime += delta.TotalSeconds;

    // Track video time
    video.UpdateFrame(videoTime);

    if (video.IsFinished)
    {
        // video finished
    }
}
```

---

## Part 6: Advanced Topics

### Multi-Window Management

#### Claiming and Releasing Windows

```csharp
// Create additional windows in app
Window primaryWindow;
Window secondaryWindow;

public override void Init()
{
    primaryWindow = MainWindow;

    // Claim extra window
    secondaryWindow = Window.ClaimWindow(
        new WindowCreateInfo
        {
            WindowWidth = 800,
            WindowHeight = 600,
            WindowTitle = "Editor Window",
            ScreenMode = ScreenMode.Windowed
        }
    );
}

public override void Draw(double alpha)
{
    // Render to main window
    CommandBuffer cmdbuf1 = GraphicsDevice.AcquireCommandBuffer();
    Texture swapchain1 = cmdbuf1.AcquireSwapchainTexture(primaryWindow);
    // render...
    GraphicsDevice.Submit(cmdbuf1);

    // Render to secondary window
    CommandBuffer cmdbuf2 = GraphicsDevice.AcquireCommandBuffer();
    Texture swapchain2 = cmdbuf2.AcquireSwapchainTexture(secondaryWindow);
    // render...
    GraphicsDevice.Submit(cmdbuf2);
}

public override void Destroy()
{
    // Release claimed window
    Window.UnclaimWindow(secondaryWindow);
}
```

---

### File Storage System

#### TitleStorage and UserStorage

```csharp
// TitleStorage: application assets directory (read-only)
var files = RootTitleStorage.GetFilesInDirectory("Assets/Textures");
foreach (string file in files)
{
    Logger.LogInfo($"Found texture: {file}");
}

// Read content
byte[] fileData = RootTitleStorage.ReadAllBytes("Assets/Shaders/basic.vert");

// UserStorage: user data directory (read/write)
// Save game
byte[] saveGameData = SerializeSaveGame();
UserStorage.WriteAllBytes("SaveGames/game_slot_1.sav", saveGameData);

// Load game
byte[] loadedData = UserStorage.ReadAllBytes("SaveGames/game_slot_1.sav");
LoadGame(loadedData);
```

#### Asynchronous File Operations

```csharp
// Async read/write
ResultToken readToken = UserStorage.ReadAllBytesAsync("SaveGames/game.sav");

public override void Update(TimeSpan delta)
{
    if (readToken.IsComplete)
    {
        byte[] data = readToken.GetResult<byte[]>();
        LoadGameData(data);
    }
}
```

---

### Performance Optimization

#### Batching

Minimize draw calls:

```csharp
// Not ideal: one draw call per object
foreach (var obj in gameObjects)
{
    renderPass.BindGraphicsPipeline(pipeline);
    renderPass.BindVertexBuffers(obj.VertexBuffer);
    renderPass.DrawPrimitives(...);
}

// Better: instancing or batching
List<Matrix4x4> transforms = new();
foreach (var obj in gameObjects)
{
    transforms.Add(obj.Transform);
}

// Use instanceCount > 1 with shared geometry
renderPass.DrawPrimitives(vertexCount, instanceCount: transforms.Count, ...)
```

#### Buffer Reuse

```csharp
// Use a pool to reduce allocations
public class BufferPool
{
    private Stack<Buffer> availableBuffers;

    public Buffer AcquireBuffer(uint size)
    {
        if (availableBuffers.Count > 0)
        {
            return availableBuffers.Pop();
        }
        return Buffer.Create<byte>(GraphicsDevice, BufferUsageFlags.Vertex, size);
    }

    public void ReleaseBuffer(Buffer buffer)
    {
        availableBuffers.Push(buffer);
    }
}
```

#### GPU Command Optimization

```csharp
// Minimize command buffer submits
instead of:
  cmdbuf1.Submit();
  cmdbuf2.Submit();
  cmdbuf3.Submit();

do:
  CommandBuffer cmdbuf = GraphicsDevice.AcquireCommandBuffer();
  // all operations
  GraphicsDevice.Submit(cmdbuf);  // single submit
```

---

### Cross-Platform Deployment

#### Windows Deployment

```bash
# Publish release
dotnet publish -c Release -r win-x64

# Output path: bin/Release/net9.0/win-x64/publish/
```

#### Other Platforms

StarWorks includes platform-specific projects for:

- **Android**: `StarWorks.GraphicsTests.Android`
- **iOS**: `StarWorks.GraphicsTests.iOS`
- **UWP**: `StarWorks.GraphicsTests.Uwp`

#### Platform-Specific Configuration

```csharp
#if DEBUG
    const bool IsDebug = true;
#else
    const bool IsDebug = false;
#endif

#if ANDROID
    public class AndroidSpecificCode
    {
        // Android specific implementation
    }
#elif IOS
    public class iOSSpecificCode
    {
        // iOS specific implementation
    }
#endif
```

---

## Appendix A: Common Class Quick Reference

| Class | Purpose |
|----|------|
| `Game` | Base game class |
| `GraphicsDevice` | Graphics device management |
| `CommandBuffer` | GPU command buffer |
| `RenderPass` / `ComputePass` | Render/compute pass |
| `Shader` | Shader program |
| `GraphicsPipeline` | Graphics pipeline state |
| `Texture` | Texture resource |
| `Buffer` | GPU buffer |
| `Sampler` | Texture sampler |
| `Window` | Window management |
| `AudioDevice` | Audio device |
| `SourceVoice` / `SubmixVoice` | Sound source and mixing |
| `Inputs` | Input management |
| `VideoDevice` | Video decode device |
| `TitleStorage` / `UserStorage` | File storage |

---

## Appendix B: Example Code References

This tutorial is based on the following example files:

- **ClearScreenExample** - basic window and clear
- **BasicTriangleExample** - first triangle
- **TexturedQuadExample** - textures and sampling
- **CubeExample** - 3D geometry and depth
- **BasicStencilExample** - stencil buffer
- **ComputeSpriteBatchExample** - compute shader application
- **CPUSpriteBatchExample** - CPU-side sprite batching
- **VideoPlayerExample** - video playback
- **FontExample** - text rendering

---

## Appendix C: FAQ

### Q1: How can I improve rendering performance?
**A:**
- Use instancing instead of many draw calls
- Enable back-face culling
- Move heavy CPU-side work to compute shaders
- Refer to the Performance Optimization section

### Q2: How do I access textures in shaders?
**A:** Use `sampler2D` (2D) or `samplerCube` (cube map) with `texture()`:
```glsl
vec4 color = texture(MainTexture, uv);
```

### Q3: How do I handle window resize?
**A:** Listen to window events or check `Window.Width` and `Window.Height` each frame.

### Q4: What audio formats does StarWorks support?
**A:** OGG (Vorbis), WAV, QOA, and streaming audio paths.

### Q5: How do I save and load game data?
**A:** Use `UserStorage` for file read/write operations.

---

**Last Updated**: April 2, 2026
**Version**: 1.0
**Maintainer**: StarWorks Community
