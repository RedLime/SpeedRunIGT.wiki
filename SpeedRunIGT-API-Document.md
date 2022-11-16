# Implementation
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    //modImplementation "com.github.RedLime:SpeedRunIGT:${project.minecraft_version}-SNAPSHOT"
    modImplementation "com.github.RedLime:SpeedRunIGT:1.16.1-SNAPSHOT"
}
```

in `fabric.mod.json`
```json
  "depends": {
    "minecraft": "...",
    "speedrunigt": ">=7.0"
  }
```

# Timer
## Get a timer
```java
InGameTimer timer = InGameTimer.getInstance();
```
## onComplete() (when a complete the category run)
```java
InGameTimer.onComplete(igt -> {
    MinecraftClient.getInstance().player.sendMessage("Cool bro, " + InGameTime.timeToStringFormat(igt.getInGameTime()));
});
```
## tryInsertNewTimeline() (insert your custom timeline)
```java
# Example method
public void onPlayerDeath() {
    InGameTimer.getInstance().tryInsertNewTimeline("death");
}
```
# SpeedRunIGTApi Examples for Extensions
## Add entrypoint for SpeedRunIGTApi
in `fabric.mod.json`
```json
  ...
  "entrypoints": {
    ...
    "speedrunigt": [
      "com.redlimerl.mcsr.breakbeehive.BreakBeehiveImpl"
    ]
  },
```
## Add custom category
```java
public class BreakBeehiveImpl implements SpeedRunIGTApi {
    public static final RunCategory BREAK_BEEHIVE_CATEGORY =
            new RunCategory("break_beehive", "mc_juice/full_game#Break_Beenest", "Break Beehive");
    @Override
    public RunCategory registerCategory() {
        return BREAK_BEEHIVE_CATEGORY;
    }
}
```
Result :

![image](https://user-images.githubusercontent.com/25276450/155961872-365b2bde-b307-4249-9764-775a0b8a8d98.png)

~~Note! In the development environment, the SpeedRunIGT strings are not displayed normally. but "In the development environment" only.~~ (Fixed in 13.0)
## Modify run's end timing of custom category 
```java
@Mixin(ClientWorld.class)
public class ClientWorldMixin {
    @Inject(method = "updateListeners", at = @At("TAIL"))
    public void onBlockUpdate(BlockPos pos, BlockState oldState, BlockState newState, int flags, CallbackInfo ci) {
        // Get a timer
        InGameTimer timer = InGameTimer.getInstance();

        // Check has player selected the your category and the timer is running
        if (timer.getCategory() == BreakBeehiveImpl.BREAK_BEEHIVE_CATEGORY && timer.isPlaying()) {
            if (flags == 11 && newState.getBlock() == Blocks.AIR && oldState.getBlock() instanceof BeehiveBlock) {
                // Stop the timer
                InGameTimer.complete();
            }
        }
    }
}
```
## Add custom option button
```java
public class BreakBeehiveImpl implements SpeedRunIGTApi {
    @Override
    public OptionButtonFactory createOptionButton() {
        return screen -> new OptionButtonFactory.Builder()
                .setToolTip(() -> "Test Option Button Tooltip!")
                .setCategory("My category")
                .setButtonWidget(new ButtonWidget(0, 0, 150, 20, new LiteralText("Test Button"), button -> {}));
    }    
}
```
Result :

![image](https://user-images.githubusercontent.com/25276450/155962532-5ecdd0fa-6c48-4c0c-9ccd-103851ec03b1.png)

~~Note! In the development environment, the SpeedRunIGT strings are not displayed normally. but "In the development environment" only.~~ (Fixed in 13.0)

## Example Extension Mod
- [BreakBeeNest](https://github.com/RedLime/BreakBeeNestExtension)