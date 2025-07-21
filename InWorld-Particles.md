One of the most refined features in the Lodestone library is its particle system.
Lodestone particles aren't an entirely new system, but instead are built on top of Minecraft's base particle engine. They are fully configurable, far more flexible, free from hardcoded behavior, and much more elaborate. This allows you to create far richer effects.

#  Getting Started

To begin, you will need to instantiate a `WorldParticleBuilder` using `WorldParticleBuilder.create(...)`. All you need is a particle type.
```java
    var builder = WorldParticleBuilder.create(LodestoneParticleRegistry.WISP_PARTICLE)
```
From here, you'll set all of the properties you desire, and once you're ready, you'll use `.spawn(...)` to put it in the world.


### A Note on Data Types

Some particle properties use data classes to define their transitions over time. These are built using their respective 'create(...)' methods, then finalized with 'build()':
* `GenericParticleData` - Used for scale and transparency
* `ColorParticleData` - Controls color transitions
* `SpinParticleData` - Handles spin and rotation

## What You Can Set



Here's a rundown of everything `WorldParticleBuilder` lets you configure:

> **Note:** The `(...)` after method names indicates the method accepts one or more parameters.

<details> <summary><strong>Visuals</strong></summary>

* `setColorData(...)` - Controls color transitions over time
* `setTransparencyData(...)` - Alpha fade in/out
* `setScaleData(...)` - Size over time
* `setSpinData(...)` - Rotation speed and easing
* `setRenderType(...)` - Choose render style (transparent, additive, etc.)

</details>

<details> <summary><strong>Motion and Behavior</strong></summary>

* `addMotion(...)` - Apply constant velocity
* `setMotion(...)` - Override motion directly
* `setRandomMotion(...)` — Sets maximum random velocity components on spawn
* `setRandomOffset(...)` — Adds random positional offset on spawn
* `enableNoClip()` / `disableNoClip()` - Allows particles to pass through blocks or not

</details>

<details> <summary><strong>Timing</strong></summary>

* `setLifetime(...)` - How long it lasts
* `modifyLifetime(...)` / `multiplyLifetime(...)` — Adjust lifetime dynamically or proportionally
* `setLifeDelay(...)` - Spawn delay before it appears
* `modifyLifeDelay(...)` / `multiplyLifeDelay(...)` — Adjust spawn delay dynamically or proportionally

</details>

<details> <summary><strong>Spawning</strong></summary>

* `spawn(...)` — Spawns the particle at the specified position in the given world.
* `repeat(...)` — Spawns the particle `n` times at the position.
* `surroundBlock(...)` — Spawns particles around a block face or multiple faces.
* `surroundVoxelShape(...)` — Spawns particles along a voxel shape's edges.
* `spawnAtRandomFace(...)` — Spawns a particle on a random face of a block.
* `createCircle(...)` — Spawns a particle in a circular pattern.
* `createBlockOutline(...)` — Spawns particles outlining the block's shape.

> To spawn particles on an entity or player, call `spawn()` with their position coordinates.

</details>

<details> <summary><strong>Advanced</strong></summary>

* `addTickActor(...)` — Adds a function that runs each tick while the particle is alive.
* `addSpawnActor(...)` — Adds a function that runs once when the particle spawns.
* `addRenderActor(...)` — Adds a function that modifies how the particle renders each frame.

> These let you inject custom logic or animations into the particle’s lifecycle, such as dynamic behavior or frame-specific effects.

</details>

# Example Effect

The following class spawns a particle at the player's position every tick:
```java
import net.minecraft.client.*;
import net.minecraft.client.player.*;
import net.minecraft.world.level.*;
import net.minecraft.world.phys.*;
import net.minecraftforge.api.distmarker.*;
import net.minecraftforge.event.*;
import net.minecraftforge.eventbus.api.*;
import net.minecraftforge.fml.common.*;
import team.lodestar.lodestone.registry.common.particle.*;
import team.lodestar.lodestone.systems.easing.*;
import team.lodestar.lodestone.systems.particle.builder.*;
import team.lodestar.lodestone.systems.particle.data.*;
import team.lodestar.lodestone.systems.particle.data.color.*;
import team.lodestar.lodestone.systems.particle.data.spin.*;

import java.awt.Color;

@Mod.EventBusSubscriber(value = Dist.CLIENT, bus = Mod.EventBusSubscriber.Bus.FORGE)
public class ExampleParticleEffect {
    
    @SubscribeEvent
    public static void clientTick(TickEvent.ClientTickEvent event) {
        LocalPlayer player = Minecraft.getInstance().player;
        if (player != null) {
            spawnExampleParticles(player.level(), player.position());
        }
    }

    public static void spawnExampleParticles(Level level, Vec3 pos) {
        Color startingColor = new Color(100, 0, 100);
        Color endingColor = new Color(0, 100, 200);
        WorldParticleBuilder.create(LodestoneParticleRegistry.WISP_PARTICLE)
                .setScaleData(GenericParticleData.create(0.5f, 0).build())
                .setTransparencyData(GenericParticleData.create(0.75f, 0.25f).build())
                .setColorData(ColorParticleData.create(startingColor, endingColor).setCoefficient(1.4f).setEasing(Easing.BOUNCE_IN_OUT).build())
                .setSpinData(SpinParticleData.create(0.2f, 0.4f).setSpinOffset((level.getGameTime() * 0.2f) % 6.28f).setEasing(Easing.QUARTIC_IN).build())
                .setLifetime(40)
                .addMotion(0, 0.01f, 0)
                .enableNoClip()
                .spawn(level, pos.x, pos.y, pos.z);
    }
}
```

## Further Examples

For more examples of InWorld particle effects, please look at this selection of the Malum Repository: [Example Visual Effects](https://github.com/SammySemicolon/Malum-Mod/tree/1.6-1.20.1/src/main/java/com/sammy/malum/visual_effects)