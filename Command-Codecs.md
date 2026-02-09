Command Codecs are a way to dynamically generate subcommand trees for any type of object allowing you to easily create new instances with custom arguments using in-game commands.

Lodestone so far only uses Command Codecs for creating new WorldEventInstances with the `/lodestone worldevent create` command but they can be used for any type of object in the future and are a general purpose utility for quick testing and debugging.

```java
public class MyObject {
    private BlockPos position;
    private UUID uuid;
    
    private MyObject(BlockPos position, UUID uuid) {
        this.position = position;
        this.uuid = uuid;
    }
}
```

```java
public static final CommandCodec<MyObject> COMMAND_CODEC = CommandCodecBuilder.create(i -> i.group(
        CommandCodecs.arg("position", BlockPosArgument.blockPos(), BlockPosArgument::getBlockPos),
        CommandCodecs.arg("uuid", UuidArgument.uuid(), UuidArgument::getUuid)
).apply(i, MyObject::new));
```

If you are hoping to support more objects with Command Codecs other than World Events, you will need to create a custom command that references the command codec, take a look at [CreateWorldEventsCommand](https://github.com/LodestarMC/Lodestone/blob/1.21/src/main/java/team/lodestar/lodestone/command/CreateWorldEventsCommand.java)

For World Events, check out: [Command Codecs for World Events](World-Events#Command-Codecs)