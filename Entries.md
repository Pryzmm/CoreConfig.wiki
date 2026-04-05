# What Are Entries?
Entries are what CoreConfig uses to setup configuration options for your mod. Each entry comes with a `Builder`, and allows for easy customization of the value, adding limitations, aesthetics, or helpful information for the player. All entries, once built, have a `getValue()` method, which will return either the default value, or a user changed value. All entries also have a `getUnsavedValue()` method, which gets the current value of an entry, whether it's been saved to file or not. **Using this method is not stable, as some values, like text input values, may not be parsed correctly yet!** It is always preferred to use `getValue()`.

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

# Entry Options
All entries, with the exception of dividers, come with a preset of options in the builder:
- `identifier()`: Used to identify the setting. The path of identifiers is also used for translations
- `descriptor()`: Inputs text into a displayed tooltip when the option is hovered over
- `image()`: Adds an image to the top of a displayed tooltip; the descriptor is not required to display images
- `requiresRestart()`: If true, getValue() will only be changed once a restart occurs
- `priority()`: Used for sorting; the higher the value, the higher up the list it is. Impacted if a divider is supplied
- `divider()`: Used for sorting; "divides" options into their own section
- `build()`: Completes the building process; no other options can be added or changed once built