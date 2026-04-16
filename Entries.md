# What Are Entries?
Entries are what CoreConfig uses to setup configuration options for your mod. Each entry comes with a `Builder`, and allows for easy customization of the value, adding limitations, aesthetics, or helpful information for the player. All entries, once built, have a `getValue()` method, which will return either the default value, or a user changed value.

All builders, with the exception of DividerEntrys, EnumEntrys and CustomEntrys, require 3 arguments: a mod ID, a translation, and a default value. The default value is used if it hasn't been changed in the config, or if the player does not have the CoreConfig mod installed.

Here's an example `BooleanEntry` with a divider that I use to change textures to switches:
```java
// Creates a new divider for options to attach to
public static DividerEntry divider = new DividerEntry.Builder(Identifier.fromNamespaceAndPath(CoreConfigConstants.MOD_ID, "config.coreconfig.divider_visual"))
    .priority(2)
    .textColor(0xFFFFFFFF)
    .build();

// Creates a new BooleanEntry
public static BooleanEntry booleanUseSwitchTexture = new BooleanEntry.Builder(Identifier.fromNamespaceAndPath(CoreConfigConstants.MOD_ID, "config.coreconfig.switch_texture"), false)
    .descriptor(Component.translatable("config.coreconfig.switch_texture.desc"))
    .image(Identifier.fromNamespaceAndPath(CoreConfigConstants.MOD_ID, "textures/config/switch_texture.png"), 170, 43)
    .requiresRestart(false)
    .hoverColor(0x551A1A1A)
    .priority(2)
    .divider(divider)
    .build();

// Get the value
booleanUseSwitchTexture.getValue();
```

## Getting Entry Values
99 times out of 100 you will use `getValue()` in your Entry to get the **CORRECT** value, though there are other methods to get other values if needed.
- `getValue()`: The go-to method, gets the currently active value
- `getUnsavedValue()`: Gets whatever value the user has put in the form of an `Object`, despite whether or not they saved
- `getDefaultValue()`: Gets the default value of the configuration
- `getClientValue()`: Gets the saved value on the client's end
- `getServerValue()`: Gets the overriding value, if possible, from what the server sent to the client

Server values will ALWAYS override the client value if `ConfigType` is not `CLIENT`

# Entry Options
All entries, with the exception of dividers, come with a preset of options in the builder:
- `identifier()`: Used to identify the setting. The path of identifiers is also used for translations
- `descriptor()`: A component; inputs text into a displayed tooltip when the option is hovered over
- `image()`: Adds an image to the top of a displayed tooltip; the descriptor is not required to display images
- `requiresRestart()`: If true, getValue() will only be changed once a restart occurs
- `type()`: Sets whether this option is client only, server sided, or both
- `priority()`: Used for sorting; the higher the value, the higher up the list it is. Impacted if a divider is supplied
- `divider()`: Used for sorting; "divides" options into their own section
- `hoverColor()`: Used for aesthetic; changes the layer of color added when hovering over a button
- `build()`: Completes the building process; no other options can be added or changed once built

`type()` accepts a custom `ConfigType` enum, which determines whether the player can configurate the option if they're host on a server. Configurations are `CLIENT` by default.
- `CLIENT`: The player can configure the option whenever, and the option will not be overridden by any server. The server will not see any values changed here.
- `SERVER`: The server can configure the option, and the option will be locked unless the player is the host of the server.
- `COMMON`: The player can configure the option in the main menu and in worlds they host, as well as servers that aren't currently overriding the value. The server will override this config value if the server allows.

> [!NOTE]
> The 'host' of a server is only determined by singleplayer worlds and **INTEGRATED** servers. Dedicated servers will not determine a host. To change the values of dedicated servers, you must change the values in the server's config file and restart.

## BooleanEntry
BooleanEntry allows for true/false values to be easily changed.

```java
new BooleanEntry.Builder(String modID, String translation, boolean defaultValue)
```

No extra build options come with BooleanEntry

## StringEntry
StringEntry has a text input to the right of button, allowing for strings of text to be inputted.

```java
new StringEntry.Builder(String modID, String translation, @Nullable String defaultValue)
// Despite being nullable, it will always return an empty string as a default value if null
```

StringEntry comes with extra builder options:
- `minimumLength()`: Sets the minimum length a string should be to be considered valid
- `maximumLength()`: Sets the maximum length a string should be to be considered valid

## IntegerEntry
IntegerEntry has a text input to the right of button, allowing for integers to be inputted. Values that are not integers will not be accepted and throw an in game warning.

```java
new IntegerEntry.Builder(String modID, String translation, @Nullable Integer defaultValue)
// Despite being nullable, it will always return 0 as a default value if null
```

IntegerEntry comes with extra builder options:
- `minimum()`: Sets the minimum value an integer should be to be considered valid
- `maximum()`: Sets the maximum value an integer should be to be considered valid

## LongEntry
LongEntry has a text input to the right of button, allowing for longs to be inputted. Values that are not longs will not be accepted and throw an in game warning.

```java
new LongEntry.Builder(String modID, String translation, @Nullable Long defaultValue)
// Despite being nullable, it will always return 0L as a default value if null
```

LongEntry comes with extra builder options:
- `minimum()`: Sets the minimum value an long should be to be considered valid
- `maximum()`: Sets the maximum value an long should be to be considered valid

## DoubleEntry
DoubleEntry has a text input to the right of button, allowing for doubles to be inputted. Values that are not doubles will not be accepted and throw an in game warning.

```java
new DoubleEntry.Builder(String modID, String translation, @Nullable Double defaultValue)
// Despite being nullable, it will always return 0d as a default value if null
```

DoubleEntry comes with extra builder options:
- `minimum()`: Sets the minimum value a double should be to be considered valid
- `maximum()`: Sets the maximum value a double should be to be considered valid

## FloatEntry
FloatEntry has a text input to the right of button, allowing for doubles to be inputted. Values that are not floats will not be accepted and throw an in game warning.

```java
new FloatEntry.Builder(String modID, String translation, @Nullable Float defaultValue)
// Despite being nullable, it will always return 0f as a default value if null
```

FloatEntry comes with extra builder options:
- `minimum()`: Sets the minimum value a float should be to be considered valid
- `maximum()`: Sets the maximum value a float should be to be considered valid

## WebsiteEntry
WebsiteEntry will open a website on the player's default browser. Alternatively, this can also be used to open the file explorer in the running directory if the given directory is found. If a valid URL or path is not given, this will silently fail.

```java
new WebsiteEntry.Builder(String modID, String translation, @NotNull String website)
```

No extra build options come with WebsiteEntry

## ColorEntry
ColorEntry supports both RGB and ARGB colors, and supplies players with an in-game color picker when opened.

```java
new ColorEntry.Builder(String modID, String translation, @Nullable Integer defaultValue)
// Despite being nullable, it will always return 0 (or 0x00000000) as a default value if null
```

ColorEntry comes with extra builder options:
- `allowAlpha()`: Toggles the opacity slider when selecting a color; getValue() will usually return values such as 0xFFFFFF, where ARGB returns values such as 0xFFFFFFFF

## EnumEntry
EnumEntry will go through a list of enums when clicked, allowing for selection of custom values.

```java
new EnumEntry.Builder(String modID, String translation, String translation, @NotNull Class<T> enumClass, @NotNull T defaultValue)
```

No extra build options come with EnumEntry

## CustomEntry
CustomEntry will execute a `Runnable` once clicked, allowing for anything to happen

```java
new CustomEntry.Builder(String modID, String translation)
```

CustomEntry comes with extra builder options:
- `runnable()`: Stores and executes a runnable once the button is clicked

## DividerEntry
Despite also being called an Entry, DividerEntrys are not buttons, and instead are used for sorting and "dividing" mod options into multiple categories. Entries that do not have attached dividers will be added to the top of the configuration list, sorted by priority.

```java
new DividerEntry.Builder(String modID, String translation)
```

DividerEntry **ONLY** comes with the following options:
- `textColor()`: Sets the text and divider color of the divider
- `priority()`: Used for sorting, sorts based on the priority of other dividers