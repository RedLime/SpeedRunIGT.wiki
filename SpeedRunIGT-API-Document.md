# Implementation
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    //modImplementation 'com.github.RedLime:SpeedRunIGT:{minecraft_version}-SNAPSHOT'
    modImplementation 'com.github.RedLime:SpeedRunIGT:1.16.1-SNAPSHOT'

    //for legacy versions
    //modImplementation 'com.github.RedLime:SpeedRunIGT:legacy~{minecraft_version}-SNAPSHOT'
    modImplementation 'com.github.RedLime:SpeedRunIGT:legacy~1.16.5-SNAPSHOT'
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
# Options
## Add option data
```java
public class SampleOption {
    public static final OptionArgument<Boolean> ANY_PERCENT_MODE = new OptionArgument<Boolean>(new Identifier(SpeedRunIGT.MOD_ID, "any_percent"), true) {
        @Override
        public Boolean valueFromString(String string) {
            return Boolean.parseBoolean(string);
        }

        @Override
        public String valueToString(Boolean value) {
            return Boolean.toString(value);
        }
    };
}
```
## Get option data
```java
SpeedRunOptions.getOption(SampleOption.ANY_PERCENT_MODE);
```
## Set option data
```java
SpeedRunOptions.setOption(SampleOption.ANY_PERCENT_MODE, false);
```
## Add option button
```java
@Override
public void onInitializeClient() {
    ButtonWidget button = new ButtonWidget(0, 0, 150, 20, new TranslatableText("speedrunigt.option.any_percent_mode").append(": ")
        .append(SpeedRunOptions.getOption(SampleOption.ANY_PERCENT_MODE) ? ScreenTexts.ON : ScreenTexts.OFF),
        (ButtonWidget button) -> {
            SpeedRunOptions.setOption(SampleOption.ANY_PERCENT_MODE, !SpeedRunOptions.getOption(SampleOption.ANY_PERCENT_MODE));
            button.setMessage(new TranslatableText("speedrunigt.option.any_percent_mode").append(": ").append(SpeedRunOptions.getOption(SampleOption.ANY_PERCENT_MODE) ? ScreenTexts.ON : ScreenTexts.OFF));
    });
    SpeedRunOptions.addOptionButton((Screen parent) -> button, new TranslatableText("speedrunigt.option.any_percent_mode.description"));
}
```