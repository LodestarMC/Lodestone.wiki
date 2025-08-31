# Overview

A post processing shader is a type of shader applied after minecraft renders the scene, but before the final image is displayed. This allows you to modify the final screen output in many ways, such as applying tints, pixelation, or other various effects. You can read up on Minecraft shaders [here](https://docs.google.com/document/d/15TOAOVLgSNEoHGzpNlkez5cryH3hFF3awXL5Py81EMk/edit).

# Basic Post Processing Shaders
## The `PostProcessor` Class
Lodestone introduces the `PostProcessor` class, which makes incorporating post processing shaders much simpler.

In this guide, we'll create a shader that will tint your screen pink.

## Setup
To begin, create a new class extending `PostProcessor`:
```java
import com.mojang.blaze3d.vertex.PoseStack;  
import net.minecraft.resources.ResourceLocation;  
import team.lodestar.lodestone.systems.postprocess.PostProcessor;  
  
public class TintPostProcessor extends PostProcessor {  
  public static final TintPostProcessor INSTANCE = new TintPostProcessor();  

  @Override  
  public ResourceLocation getPostChainLocation() {  
        return new ResourceLocation(MOD_ID, "tint_post");
  }  
  
  @Override  
  public void beforeProcess(PoseStack poseStack) {  
  
  }  
  
  @Override  
  public void afterProcess() {  
  
  }  
}
```
## Registering the Processor
Register your new post processor inside `FMLClientSetupEvent` using `PostProcessorHandler`:
```java
@Mod.EventBusSubscriber(modid = MOD_ID, bus = Mod.EventBusSubscriber.Bus.MOD, value = Dist.CLIENT)  
public class ClientModEvents  
{  
    @SubscribeEvent  
    public static void onClientSetup(FMLClientSetupEvent event) {   
        PostProcessHandler.addInstance(TintPostProcessor.INSTANCE);  
    }  
}
```
## Create your "Post" JSON file
Now that your TintPostProcessor is registered, it still needs a Post JSON definition so Minecraft knows how to use it.

Every processor references a ResourceLocation (e.g. namespace:tint_post). This points to a JSON file located at: `assets/namespace/shaders/post/tint_post.json
`
```json
{
	"targets": [
		"final"
	],
	"passes": [
		{
			"name": "namespace:tint",
			"intarget": "minecraft:main",
			"outtarget": "final"
		},
		{
			"name": "blit",
			"intarget": "final",
			"outtarget": "minecraft:main"
		}
	]
}
```
How it works:

* **"targets"** lists the render buffers we’ll work with. Here we only care about the game’s main output (`minecraft:main`).

* **"passes"** defines each processing step.

* **"name"** is the shader program to run (in this case, our `namespace:tint` program).

* **"intarget"** is where the input comes from (`minecraft:main`).

* **"outtarget"** is where the result is written. Here we overwrite `minecraft:main`, so the tinted image replaces the original.

## Shader Programs
Programs live in `assets/namespace/shaders/program/`.
Create `tint.json`:
```json
{
    "blend": {
        "func": "add",
        "srcrgb": "srcalpha",
        "dstrgb": "1-srcalpha"
  },
    "vertex": "blit",
    "fragment": "namespace:tint",
    "attributes": [ "Position" ],
    "samplers": [
        { "name": "DiffuseSampler" }
    ],
    "uniforms": [
        { "name": "ProjMat", "type": "matrix4x4", "count": 16, "values": [ 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0 ] },
        { "name": "InSize", "type": "float", "count": 2,  "values": [ 1.0, 1.0 ] },
        { "name": "OutSize", "type": "float", "count": 2,  "values": [ 1.0, 1.0 ] }
    ]
}
```
### Fragment Shader:
Create `tint.fsh` in the same folder:
```glsl
#version 150
// The game's render output
uniform sampler2D DiffuseSampler;
// The texture coordinate represented as a 2D vector (x,y)
in vec2 texCoord;
// The output color of each pixel represented as a 4D vector (r,g,b,a)
out vec4 fragColor;

void main() {
	// Extract the original color of the pixel from the DiffuseSampler
	vec4 original = texture(DiffuseSampler, texCoord);
	// Pink!
	vec3 tintColor = vec3(1.0,0.0,1.0);
	// Multiply each rgba value by the tint color.
	vec4 result = original * vec4(tintColor, 1.0);
	
	// Set the fragColor output as the result
	fragColor = result;
}
```
## Tips
If you want to be able to turn your shader on and off you can use
```java
// Enable/disable
TintPostProcessor.INSTANCE.setActive(boolean);

// Toggle
TintPostProcessor.INSTANCE.setActive(!TintPostProcessor.INSTANCE.isActive());
```
And if you'd like it disabled by default:
```java
static {
    INSTANCE.setActive(false);
}
```
That’s it — you now have a working pink screen tint!
# Multi-Instance Post Processing Shaders
Sometimes you don’t just want a single full-screen effect (like a tint) — you want multiple little effects that can exist at once.
That’s where multi-instance post-processing comes in.

Lodestone provides the MultiInstancePostProcessor class, which lets you spawn many independent effects on screen.
Think of them like “mini shaders” that all get drawn together.

For this example you will need to utilize the Depth Buffer, found at the bottom of this page.

## Setup

### Create DynamicShaderFxInstance

This class defines one “copy” of your effect. In our case: a glowing light defined by its center and color.

```java
import org.joml.Vector3f;
import team.lodestar.lodestone.systems.postprocess.DynamicShaderFxInstance;
import java.util.function.BiConsumer;

public class LightingFx extends DynamicShaderFxInstance {
    public Vector3f center;
    public Vector3f color;

    public LightingFx(Vector3f center, Vector3f color) {
        this.center = center;
        this.color = color;
    }

    @Override
    public void writeDataToBuffer(BiConsumer<Integer, Float> writer) {
        writer.accept(0, center.x());
        writer.accept(1, center.y());
        writer.accept(2, center.z());
        writer.accept(3, color.x());
        writer.accept(4, color.y());
        writer.accept(5, color.z());
    }
}

```

### Create MultiInstancePostProcessor

This class controls the shader itself and collects all the instance data into a buffer.

```java
import com.mojang.blaze3d.vertex.PoseStack;
import team.lodestar.lodestone.systems.postprocess.MultiInstancePostProcessor;
import net.minecraft.client.renderer.EffectInstance;
import net.minecraft.resources.ResourceLocation;

public class GlowPostProcessor extends MultiInstancePostProcessor<LightingFx> {
    public static final GlowPostProcessor INSTANCE = new GlowPostProcessor();
    private EffectInstance effectGlow;

    @Override
    public ResourceLocation getPostChainLocation() {
        return new ResourceLocation(MOD_ID, "glow");
    }

    @Override
    protected int getMaxInstances() {
        return 16; // maximum number of lights at once
    }

    @Override
    protected int getDataSizePerInstance() {
        return 6; // must match writeDataToBuffer() or it will crash
    }

    @Override
    public void init() {
        super.init();
        if (postChain != null) {
            effectGlow = effects[0];
        }
    }

    @Override
    public void beforeProcess(PoseStack viewModelStack) {
        super.beforeProcess(viewModelStack);
        setDataBufferUniform(effectGlow, "DataBuffer", "InstanceCount");
    }
}
```

### Register Your MultiInstancePostProcessor
```java
@Mod.EventBusSubscriber(modid = MOD_ID, bus = Mod.EventBusSubscriber.Bus.MOD, value = Dist.CLIENT)
public class ClientModEvents {
    @SubscribeEvent
    public static void onClientSetup(FMLClientSetupEvent event) {
        PostProcessHandler.addInstance(GlowPostProcessor.INSTANCE);
    }
}
```

### Retrieving Uniforms in Shader
Your `glow.json` file should define 2 new uniforms, a DataBuffer and InstanceCount both as `"type": "int"` 
```json
{
  "blend": {
    "func": "add",
    "srcrgb": "srcalpha",
    "dstrgb": "1-srcalpha"
  },
  "vertex": "blit",
  "fragment": "namespace:glow",
  "attributes": [ "Position" ],
  "samplers": [
    { "name": "DiffuseSampler" }, 
    { "name": "MainDepthSampler" }
  ],
  "uniforms": [
    { "name": "DataBuffer", "type": "int", "count": 1, "values": [ 0 ] }, 
    { "name": "InstanceCount", "type": "int", "count": 1, "values": [ 0 ] }, 
    { "name": "ProjMat", "type": "matrix4x4", "count": 16, "values": [ 1,0,0,0, 0,1,0,0, 0,0,1,0, 0,0,0,1 ] },
    { "name": "invProjMat", "type": "matrix4x4", "count": 16, "values": [ 1,0,0,0, 0,1,0,0, 0,0,1,0, 0,0,0,1 ] },
    { "name": "invViewMat", "type": "matrix4x4", "count": 16, "values": [ 1,0,0,0, 0,1,0,0, 0,0,1,0, 0,0,0,1 ] },
    { "name": "cameraPos", "type": "float", "count": 3, "values": [ 0,0,0 ] },
    { "name": "InSize", "type": "float", "count": 2, "values": [ 1,1 ] }, 
    { "name": "OutSize", "type": "float", "count": 2, "values": [ 1,1 ] }
  ]
}

```
Now your `glow.fsh` and/or `glow.vsh` files should be able to access the DataBuffer and InstanceCount uniforms.
Its important to note that the data buffer stores the data for all instances of the shader, so you will need to retrieve it using texelFetch.
![](https://i.gyazo.com/d690184cc2faa24af91acd2fdea8b276.png)
The diagram above is an example of how our `DataBuffer` is structured with two instances of our shader effect.

The first 6 values are the data for the first instance, and the next 6 values are the data for the second instance.

In each instance the first 3 values are the center of the effect, and the next 3 values are the color of the effect.

Knowing this we can define a for loop in our fragment shader to loop through all instances of the effect.
```glsl
#version 150

#moj_import <lodestone:common_math.glsl>

// Samplers
uniform sampler2D DiffuseSampler;
uniform sampler2D MainDepthSampler;
// Multi-Instance uniforms
uniform samplerBuffer DataBuffer;
uniform int InstanceCount;
// Matrices needed for world position calculation
uniform mat4 invProjMat;
uniform mat4 invViewMat;
uniform vec3 cameraPos;

in vec2 texCoord;
out vec4 fragColor;

void main() {
    vec4 diffuseColor = texture(DiffuseSampler, texCoord);
    vec3 worldPos = getWorldPos(MainDepthSampler, texCoord, invProjMat, invViewMat, cameraPos);
    // Its important to set the fragColor to the diffuseColor before applying the effect!
    fragColor = diffuseColor;

    float radius = 10.0; // Change this value to modify the falloff of the light, or make it a uniform
    for (int instance = 0; instance < InstanceCount; instance++) {
        int index = instance * 6;// Each instance has 6 values
        // 0-2: center, 3-5: color
        vec3 center = fetch3(DataBuffer, index);
        vec3 color = fetch3(DataBuffer, index + 3);

        float distance = length(worldPos - center);
        if (distance <= radius) {
            float falloff = 1.0 - clamp(distance / radius, 0.0, 1.0);
            fragColor.rgb *= (color * falloff + 1.0);
        }
    }
}
```
Its important that you import Lodestone's [common functions](https://github.com/LodestarMC/Lodestone/blob/1.20/src/main/resources/assets/lodestone/shaders/include/common_math.glsl) in your shader file or else fetch3 and getWorldPos will not work.
```glsl
#moj_import <lodestone:common_math.glsl>
```


### Example Usage
Finally, spawn a glow effect in the world:
```java
Vector3f center = new Vector3f(0, 0, 0);
Vector3f color = new Vector3f(1, 0, 1);
GlowPostProcessor.INSTANCE.addInstance(new LightingFx(center, color));
```
Congratulations! You have made your first Multi-Instance Post Processing Shader with Lodestone!

# Accessing the Depth Buffer
A Depth Buffer stores the depth of each pixel in the screen. This is useful for post processing shaders as it allows you to create effects such as depth of field, fog, or anything else that reacts to distance.

![](https://i.imgur.com/kV4nqnE.png)

Lodestone automatically handles copying the Depth Buffer for you so you can utilize it inside your post processing shaders. To allow your shader program to access the depth buffer you must add "depthMain" to the targets in your "Post" JSON file.

You will also need to add an auxtarget pointed at depthMain:depth in your "Post" JSON file.
```json
{
    "targets": [
        "final",
        "depthMain"
    ],
    "passes": [
        {
            "name": "namespace:glow",
            "intarget": "minecraft:main",
            "outtarget": "final",
            "auxtargets": [
                {
                    "name": "MainDepthSampler",
                    "id": "depthMain:depth"
                }
            ],
            "uniforms": [
            ]
        },
        {
            "name": "blit",
            "intarget": "final",
            "outtarget": "minecraft:main"
        }
    ]
}

```
Next, in your Program JSON, add a sampler with the same name as the Depth Sampler (`MainDepthSampler` in this example):
```json
{
  "blend": {
    "func": "add",
    "srcrgb": "srcalpha",
    "dstrgb": "1-srcalpha"
  },
  "vertex": "blit",
  "fragment": "namespace:glow",
  "attributes": [ "Position" ],
  "samplers": [
      { "name": "DiffuseSampler" }, 
      { "name": "MainDepthSampler" }
  ],
  "uniforms": [
      { "name": "InSize", "type": "float", "count": 2, "values": [ 1.0, 1.0 ] }, 
      { "name": "OutSize", "type": "float", "count": 2, "values": [ 1.0, 1.0 ] }
  ]
}
```
Finally, in your vertex or fragment shader, you can now reference the depth buffer:
```glsl
uniform sampler2D MainDepthSampler;
```
Now you can use the depth buffer in your shader to create effects such as depth of field, fog, and more!