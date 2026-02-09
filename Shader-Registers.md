Shader Registers are a small utility class that makes shader registration just a little nicer to look at.

The change is pretty small but it makes the code look a lot cleaner and more concise. It also abstracts away the shader registration process so you don't have to worry about it as much and can just focus on making your shaders.

Previously we registered shaders like this:
```java
public class LodestoneShaders {
    private static final List<LodestoneShader> SHADERS = new ArrayList<>();

    public static ShaderHolder LODESTONE_TEXTURE = register(new ShaderHolder(lodestonePath("lodestone_texture"), DefaultVertexFormat.POSITION_COLOR_TEX_LIGHTMAP));
    public static ShaderHolder DISTORTED_TEXTURE = register(new ShaderHolder(lodestonePath("distorted_texture"), DefaultVertexFormat.POSITION_COLOR_TEX_LIGHTMAP));
    public static ShaderHolder TEXTURE_FADE = register(new ShaderHolder(lodestonePath("texture_fade"), DefaultVertexFormat.POSITION_COLOR_TEX_LIGHTMAP));
    ...

    public static <T extends LodestoneShader> T register(T shader) {
        SHADERS.add(shader);
        return shader;
    }

    @SubscribeEvent
    public static void shaderRegistry(RegisterShadersEvent event) {
        SHADERS.forEach(s -> s.register(event));
    }
}
```

With a ShaderRegister:
```java
public class LodestoneShaders {
    private static final ShaderRegister SHADERS = new ShaderRegister(LodestoneLib.LODESTONE);

    public static ShaderHolder LODESTONE_TEXTURE = SHADERS.register(lodestonePath("lodestone_texture"), DefaultVertexFormat.POSITION_COLOR_TEX_LIGHTMAP);
    public static ShaderHolder DISTORTED_TEXTURE = SHADERS.register(lodestonePath("distorted_texture"), DefaultVertexFormat.POSITION_COLOR_TEX_LIGHTMAP);
    public static ShaderHolder TEXTURE_FADE = SHADERS.register(lodestonePath("texture_fade"), DefaultVertexFormat.POSITION_COLOR_TEX_LIGHTMAP);
    ...
    
    @SubscribeEvent
    public static void shaderRegistry(RegisterShadersEvent event) {
        SHADERS.init(event);
    }
}
```
