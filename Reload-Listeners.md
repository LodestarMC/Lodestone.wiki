Reload Listeners are small utility objects that you can add to any client resource class you want to be reloadable with F3+T.

Previously if you wanted to wanted to make an object to be reloadable, you would have to make that object implement ResourceManagerReloadListener which can get really ugly especially if the class you implement it in is a static utility class like [PostProcessHandler](https://github.com/LodestarMC/Lodestone/blob/1.21/src/main/java/team/lodestar/lodestone/systems/postprocess/PostProcessHandler.java)

To create a [ReloadListener](https://github.com/LodestarMC/Lodestone/blob/1.21/src/main/java/team/lodestar/lodestone/systems/asset/ReloadListener.java) all you need is to provide a Runnable function which is called on reload, and then register that ReloadListener with RegisterReloadListenersEvent.

See [PostProcessHandler](https://github.com/LodestarMC/Lodestone/blob/52337ebfd12740d64cd8a4719935908ae8727b7d/src/main/java/team/lodestar/lodestone/systems/postprocess/PostProcessHandler.java#L24) for implementation with post-process shader chains.

See [LodestoneModels](https://github.com/LodestarMC/Lodestone/blob/52337ebfd12740d64cd8a4719935908ae8727b7d/src/main/java/team/lodestar/lodestone/registry/client/LodestoneModels.java#L19) for implementation with obj and bedrock geometry models
```java
@SubscribeEvent
public static void onClientReload(RegisterClientReloadListenersEvent event) {
    event.registerReloadListener(reloadListener);
}
```