In addition to powerful world-space visuals, Lodestone also supports screen-space particle effects. This is ideal for UI effects like HUDs, menus, or overlays.

Unlike world particles, which rely on the world renderer, screen particles are managed by a dedicated `ScreenParticleHandler.` This ensures they can appear above or between interface layers, independent of world geometry.
#  Getting Started

To begin, you will need to instantiate a `ScreenParticleBuilder` using `ScreenParticleBuilder.create(...)`. All you need is a particle type and a particle holder.
```java
    var builder = ScreenParticleBuilder.create(LodestoneScreenParticleRegistry.WISP, new ScreenParticleHolder())
```
From here, you'll set all of the properties you desire, and once you're ready, you'll use `.spawn(...)` to place it on your screen.


### A Note on Data Types

Some particle properties use data classes to define their transitions over time. These are built using their respective 'create(...)' methods, then finalized with 'build()':
* `GenericParticleData` - Used for scale and transparency
* `ColorParticleData` - Controls color transitions
* `SpinParticleData` - Handles spin and rotation

## What You Can Set



Here's a rundown of everything `ScreenParticleBuilder` lets you configure:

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
* `addActor` - Adds a generic actor

</details>

<details> <summary><strong>Timing</strong></summary>

* `setLifetime(...)` - How long it lasts
* `modifyLifetime(...)` / `multiplyLifetime(...)` — Adjust lifetime dynamically or proportionally
* `setLifeDelay(...)` - Spawn delay before it appears
* `modifyLifeDelay(...)` / `multiplyLifeDelay(...)` — Adjust spawn delay dynamically or proportionally

</details>

<details> <summary><strong>Spawning</strong></summary>

* `spawn(...)` — Spawns the particle at the specified position on the screen.
* `repeat(...)` — Spawns the particle `n` times at the position.
* 'spawnOnStack(...)' - Spawns the particle at a given itemStack
* 'repeatOnStack(...)' - Spawns the particle `n` times at a given itemStack

</details>


# Example Effect

The following class shows how to create particles that follow the mouse, defaulting to screen center when no GUI is open:
```java
import net.minecraft.client.*;
import net.minecraftforge.api.distmarker.*;
import net.minecraftforge.client.event.*;
import net.minecraftforge.client.gui.overlay.*;
import net.minecraftforge.eventbus.api.*;
import net.minecraftforge.fml.common.*;
import team.lodestar.lodestone.handlers.screenparticle.*;
import team.lodestar.lodestone.registry.common.particle.*;
import team.lodestar.lodestone.systems.easing.*;
import team.lodestar.lodestone.systems.particle.builder.*;
import team.lodestar.lodestone.systems.particle.data.*;
import team.lodestar.lodestone.systems.particle.data.color.*;
import team.lodestar.lodestone.systems.particle.data.spin.*;
import team.lodestar.lodestone.systems.particle.render_types.*;
import team.lodestar.lodestone.systems.particle.screen.*;
import java.awt.Color;

@Mod.EventBusSubscriber(value = Dist.CLIENT, bus = Mod.EventBusSubscriber.Bus.FORGE)
public class ScreenParticles {

    private static final ScreenParticleHolder PARTICLE_HOLDER = new ScreenParticleHolder();

    private static double[] getMousePos() {
        Minecraft mc = Minecraft.getInstance();

        double mouseX, mouseY;

        if (mc.screen != null) {
            mouseX = mc.mouseHandler.xpos() * mc.getWindow().getGuiScaledWidth() / mc.getWindow().getScreenWidth();
            mouseY = mc.mouseHandler.ypos() * mc.getWindow().getGuiScaledHeight() / mc.getWindow().getScreenHeight();
        } else {
            mouseX = mc.getWindow().getGuiScaledWidth() / 2.0;
            mouseY = mc.getWindow().getGuiScaledHeight() / 2.0;
        }
        return new double[]{mouseX, mouseY};
    }

    @SubscribeEvent
    public static void onRenderOverlay(RenderGuiOverlayEvent.Pre event) {
        if (event.getOverlay() != VanillaGuiOverlay.HOTBAR.type()) return;

        Minecraft mc = Minecraft.getInstance();


        if (ScreenParticleHandler.canSpawnParticles && mc.level != null) {
            float gameTime = mc.level.getGameTime();
            float spin = (gameTime * 0.2f) % ((float) (2 * Math.PI));

            Color startColor = new Color(255, 35, 241);
            Color endColor = new Color(0, 179, 255);

            ScreenParticleBuilder.create(LodestoneScreenParticleRegistry.WISP, PARTICLE_HOLDER)
                    .setColorData(ColorParticleData.create(startColor, endColor).build())
                    .setTransparencyData(GenericParticleData.create(1f, 0f).build())
                    .setScaleData(GenericParticleData.create(1f, 0f).build())
                    .setLifetime(20)
                    .setSpinData(SpinParticleData.create(0.2f, 0.4f).setSpinOffset(spin).setEasing(Easing.QUARTIC_IN).build())
                    .setRenderType(LodestoneScreenParticleRenderType.ADDITIVE)
                    .spawn((float) getMousePos()[0], (float) getMousePos()[1]);

            PARTICLE_HOLDER.tick();
        }

        ScreenParticleHandler.renderParticles(PARTICLE_HOLDER);
    }

    @SubscribeEvent
    public static void onRenderScreen(ScreenEvent.Render event) {
        ScreenParticleHandler.renderParticles(PARTICLE_HOLDER);
    }
}
```

## Further Examples

For more examples of Screen particle effects, please look at this selection of the Malum Repository: [Example Visual Effects](https://github.com/SammySemicolon/Malum-Mod/blob/1.20.1/src/main/java/com/sammy/malum/visual_effects/ScreenParticleEffects.java)