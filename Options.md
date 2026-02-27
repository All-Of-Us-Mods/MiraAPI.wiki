Options are simple to create in Mira API. Mira handles synchronization, serialization, and UI rendering behind the scenes.

The Options API is split into Groups and Options. Every option must belong to a group.

# Option Groups

To create a group, create a class that inherits from `AbstractOptionGroup`.

| Property         | Type                                | Default              | Description                                                                                       |
| ---------------- | ----------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------- |
| `GroupName`      | `string`                            | Required             | The display name of the group.                                                                    |
| `GroupVisible`   | `Func<bool>`                        | `() => true`         | Controls whether the group is visible in the options menu.                                        |
| `GroupColor`     | `Color`                             | Default header color | The header color of the group in the options menu.                                                |
| `GroupPriority`  | `uint`                              | `uint.MaxValue`      | Display order. Lower values appear first. Zero is highest priority.                               |
| `OptionableType` | `Type?`                             | `null`               | Associates the group with a role or modifier type. Options appear in that object's settings menu. |
| `ParentMenu`     | `MenuCategory`                      | `MenuCategory.Roles` | Which settings menu the group appears in.                                                         |
| `Children`       | `ReadOnlyCollection<IModdedOption>` | —                    | Read-only list of all options registered in this group.                                           |

`ShowInModifiersMenu` still exists but is deprecated. Use `ParentMenu` instead.

## MenuCategory

The `MenuCategory` enum controls which settings screen a group appears in:

| Value       | Description                      |
| ----------- | -------------------------------- |
| `Game`      | General game options screen.     |
| `Roles`     | Roles settings screen (default). |
| `Modifiers` | Modifiers settings screen.       |
| `CustomOne` | First custom settings screen.    |
| `CustomTwo` | Second custom settings screen.   |

When using `AbstractOptionGroup<T>`, `ParentMenu` is inferred automatically from `T`: `BaseModifier` maps to `Modifiers`, `RoleBehaviour` maps to `Roles`, and anything else maps to `Game`.

Here is an example of a basic group:

```csharp
public class MyOptionsGroup : AbstractOptionGroup
{
    public override string GroupName => "My Options";
    public override uint GroupPriority => 0; // display first

    [ModdedNumberOption("My Number Option", 0, 10)]
    public float MyNumberOption { get; set; } = 5f;
}
```

## Associating Groups with Roles or Modifiers

To associate a group with a role or modifier, use the generic `AbstractOptionGroup<T>` or set `OptionableType` manually.
Options in these groups appear in the settings menu for that specific role or modifier (accessible via the cog icon).

```csharp
// Generic parameter — preferred
public class MyRoleOptionsGroup : AbstractOptionGroup<MyRole>
{
    public override string GroupName => "My Role Options";

    [ModdedNumberOption("My Role Uses", 1, 5)]
    public float MyRoleUses { get; set; } = 3f;
}

// Manual OptionableType
public class MyModifierOptionsGroup : AbstractOptionGroup
{
    public override string GroupName => "My Modifier Options";
    public override Type OptionableType => typeof(MyModifier);

    [ModdedNumberOption("My Modifier Uses", 1, 5)]
    public float MyModifierUses { get; set; } = 3f;
}
```

# Accessing Option Groups

Use `OptionGroupSingleton<T>` to access any group from anywhere in your code:

```csharp
var myGroup = OptionGroupSingleton<MyOptionsGroup>.Instance;
Logger<MyPlugin>.Info(myGroup.MyNumberOption);
```

# Creating Options

There are two ways to create options inside a group:

- **Option Attributes** — attach an attribute to a property. The property value acts as the default.
- **ModdedOption Properties** — declare a typed option object directly, allowing full control over `Visible`, `ChangedEvent`, and other settings.

## Option Attributes

Attach an option attribute to a property in your group class. The property's initial value is the default.

```csharp
[ModdedNumberOption("Kill Cooldown", 0, 60, suffixType: MiraNumberSuffixes.Seconds)]
public float KillCooldown { get; set; } = 30f;
```

The available attributes and their signatures are:

```csharp
[ModdedToggleOption(string title)]

[ModdedEnumOption(string title, Type enumType, string[]? values = null)]

[ModdedNumberOption(
    string title,
    float min,
    float max,
    float increment = 1,
    MiraNumberSuffixes suffixType = MiraNumberSuffixes.None,
    string? formatString = null,
    bool zeroInfinity = false)]
```

`MiraNumberSuffixes` values: `None`, `Multiplier`, `Seconds`, `Percent`.

## ModdedOption Properties

Declare an option as a property of its type to get access to additional settings like `Visible`, `ChangedEvent`, and `IncludeInPreset`.

Available option classes:

| Class                 | Value type | Description                                                                                                        |
| --------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------ |
| `ModdedToggleOption`  | `bool`     | A checkbox.                                                                                                        |
| `ModdedNumberOption`  | `float`    | A numeric slider. Supports min/max, increment, suffix, and zero/negative display behavior.                         |
| `ModdedEnumOption`    | `int`      | A string selector backed by a non-generic enum. Pass an `int` default and a `Type`.                                |
| `ModdedEnumOption<T>` | `T` (enum) | A type-safe string selector. Pass a `T` default directly.                                                          |
| `ModdedPlayerOption`  | `int`      | A player selector. Returns an index into the player list; use `GetPlayerValue()` to get the `NetworkedPlayerInfo`. |

### Common Option Properties

All option objects expose these configurable properties:

| Property           | Type                | Description                                                              |
| ------------------ | ------------------- | ------------------------------------------------------------------------ |
| `Visible`          | `Func<bool>`        | Controls whether the option is shown in the menu.                        |
| `ChangedEvent`     | `Action<T>`         | Invoked when the option's value changes.                                 |
| `IncludeInPreset`  | `bool`              | Whether the option is saved and loaded with presets. Defaults to `true`. |
| `ConfigDefinition` | `ConfigDefinition?` | BepInEx config key used to persist the value across sessions.            |

### ModdedNumberOption Constructors

`ModdedNumberOption` has two constructor overloads.

Simplified (recommended for most cases):

```csharp
new ModdedNumberOption(
    string title,
    float defaultValue,
    float min,
    float max,
    float increment,
    MiraNumberSuffixes suffixType = MiraNumberSuffixes.None,
    string? formatString = null,
    bool zeroInfinity = false,
    bool includeInPreset = true)
```

Advanced (custom zero/negative display strings):

```csharp
new ModdedNumberOption(
    string title,
    float defaultValue,
    float min,
    float max,
    float increment,
    string zeroBehavior,     // "∞", "#", or a custom word like "Off"
    string negativeBehavior, // "∞", "#", or a custom word like "Off"
    MiraNumberSuffixes suffixType = MiraNumberSuffixes.None,
    string? formatString = null,
    bool halfIncrements = false,
    bool includeInPreset = true)
```

### ModdedPlayerOption

`ModdedPlayerOption` lets the host select an in-game player. The `Value` property holds an index into the displayed player list, not a player ID. Use `GetPlayerValue()` to retrieve the `NetworkedPlayerInfo`.

```csharp
// allowNone: true (default) — value is -1 when none is selected
public ModdedPlayerOption TargetPlayer { get; } = new("Target Player");

// allowNone: false — always selects a player
public ModdedPlayerOption RequiredPlayer { get; } = new("Required Player", allowNone: false);
```

You can also filter the player list:

```csharp
public ModdedPlayerOption ImpostorPlayer { get; } = new("Select Impostor")
{
    PlayerFilter = p => p.Role.IsImpostor,
};
```

### Example

```csharp
public class ExampleOptions : AbstractOptionGroup
{
    public override string GroupName => "Example Options";
    public override Color GroupColor => Color.green;

    [ModdedToggleOption("Toggle Opt 1")]
    public bool ToggleOpt { get; set; } = false;

    [ModdedNumberOption("Number Opt", 0, 10, increment: .25f, formatString: "0.00", suffixType: MiraNumberSuffixes.Percent)]
    public float NumberOpt { get; set; } = 4f;

    [ModdedEnumOption("Best API", typeof(BestApi), ["Mira API", "Mitochondria", "Reactor"])]
    public BestApi Opt { get; set; } = BestApi.MiraAPI;
}

public class ExampleOptions2 : AbstractOptionGroup
{
    public override string GroupName => "Example Options 2";
    public override uint GroupPriority => 0; // display first

    public ModdedToggleOption ToggleOpt1 { get; } = new("Toggle Option 1", false);

    public ModdedToggleOption ToggleOpt2 { get; } = new("Toggle Option 2", false)
    {
        // ModdedToggleOption implicitly converts to bool
        Visible = () => OptionGroupSingleton<ExampleOptions2>.Instance.ToggleOpt1,
    };

    // Generic ModdedEnumOption<T> — type-safe, no need to pass typeof()
    public ModdedEnumOption<TestingData> EnumOpt { get; } = new("Enum Opt", TestingData.Happy)
    {
        ChangedEvent = x => Logger<ExamplePlugin>.Info($"changed Enum Opt to {x}"),
    };

    public ModdedPlayerOption PlayerOption { get; } = new("Select Player");
}

public enum TestingData
{
    Happy,
    Sad,
    Neutral,
}
```

# Presets

Mira automatically integrates options with BepInEx's configuration system. Options that have `IncludeInPreset` set to `true` (the default) can be saved and loaded as named presets from within the game's options screen. Each preset is stored as a separate BepInEx config file scoped to the plugin that registered the options.

## `OptionPreset`

An `OptionPreset` represents a named snapshot of your mod's option values.

| Member                              | Type             | Description                                                                    |
| ----------------------------------- | ---------------- | ------------------------------------------------------------------------------ |
| `Name`                              | `string`         | The display name of the preset.                                                |
| `Plugin`                            | `MiraPluginInfo` | The plugin this preset belongs to.                                             |
| `PluginConfig`                      | `ConfigFile`     | The plugin's main config file.                                                 |
| `PresetConfig`                      | `ConfigFile`     | The config file that stores this preset's values.                              |
| `LoadPreset()`                      | `void`           | Applies all preset values to the live options and syncs them to other clients. |
| `IsOptionInPreset(OptionBehaviour)` | `bool`           | Returns `true` if the given option has a saved value in this preset.           |

Presets are created and managed through the in-game options UI. Each preset config file is placed in the BepInEx config folder alongside the plugin's main config.

### `IModdedOption` Preset Methods

Individual option objects expose two methods for preset integration:

| Method                                                           | Description                                                                                             |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `SaveToPreset(ConfigFile presetConfig, bool useDefault = false)` | Saves the option's current value (or its default when `useDefault` is true) to the given preset config. |
| `LoadFromPreset(ConfigFile presetConfig)`                        | Loads the option's value from the preset config, if a matching key is present.                          |

These are called automatically by `LoadPreset()` and the preset save UI. You only need them if you are managing presets manually.
