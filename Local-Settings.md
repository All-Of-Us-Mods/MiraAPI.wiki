Local settings are player-side preferences stored in BepInEx config files. Unlike game options (which are networked and controlled by the host), local settings are per-client and are never synced. They appear in the game's Options menu as extra tabs.

# Creating a Local Settings Tab

Create a class that inherits from `LocalSettingsTab`, passing the plugin's `ConfigFile` to the base constructor. Mira automatically discovers and registers tabs found in your plugin assembly.

```csharp
public class ExampleLocalSettings(ConfigFile config) : LocalSettingsTab(config)
{
    public override string TabName => "My Mod";

    public override LocalSettingTabAppearance TabAppearance => new()
    {
        ToggleActiveColor = Color.blue,
        ToggleInactiveColor = Color.red,
    };

    [LocalToggleSetting]
    public ConfigEntry<bool> EnableFeature { get; private set; } =
        config.Bind("General", "Enable Feature", true);

    [LocalSliderSetting(min: 0f, max: 1f, displayValue: true, formatString: "0%",
                        suffixType: MiraNumberSuffixes.Percent, roundValue: true)]
    public ConfigEntry<float> EffectStrength { get; private set; } =
        config.Bind("General", "Effect Strength", 0.5f);

    [LocalNumberSetting(min: 1f, max: 10f, increment: 1f)]
    public ConfigEntry<float> MaxUses { get; private set; } =
        config.Bind("General", "Max Uses", 3f);

    [LocalEnumSetting]
    public ConfigEntry<MyMode> SelectedMode { get; private set; } =
        config.Bind("General", "Mode", MyMode.Default);

    [LocalSettingsButton]
    public LocalSettingsButton ResetButton { get; private set; } =
        new("Reset Defaults", OnResetClick);

    private static void OnResetClick() { /* ... */ }
}
```

Each `ConfigEntry<T>` property decorated with a setting attribute becomes a UI control in the tab. The BepInEx config value is the source of truth and persists across sessions.

# `LocalSettingsTab` Members

| Member                             | Type                        | Default            | Description                                                 |
| ---------------------------------- | --------------------------- | ------------------ | ----------------------------------------------------------- |
| `TabName`                          | `string`                    | (abstract)         | The label shown on the tab button.                          |
| `TabAppearance`                    | `LocalSettingTabAppearance` | Default appearance | Controls colors and the tab icon. See below.                |
| `ShouldCreateButton`               | `bool`                      | `true`             | When `false`, no tab button is created in the Options menu. |
| `Config`                           | `ConfigFile`                | Set by constructor | The BepInEx config file backing this tab.                   |
| `Settings`                         | `List<ILocalSetting>`       | —                  | All registered setting instances. Read-only use only.       |
| `Buttons`                          | `List<LocalSettingsButton>` | —                  | All registered button instances.                            |
| `TabButton`                        | `TabGroup?`                 | Set by Mira        | The tab button object in the Options menu.                  |
| `Open()`                           | `void`                      | Opens the tab      | Override to implement custom open behavior.                 |
| `OnOptionChanged(ConfigEntryBase)` | `void`                      | —                  | Called whenever any setting in this tab changes.            |

The protected `ShouldCreateLabels` property (`true` by default) controls whether BepInEx config section names are rendered as category headers in the tab.

# Accessing a Tab

Use `LocalSettingsTabSingleton<T>` to access any tab from anywhere:

```csharp
var settings = LocalSettingsTabSingleton<ExampleLocalSettings>.Instance;
bool enabled = settings.EnableFeature.Value;
```

# Setting Attributes

Decorate `ConfigEntry<T>` properties with one of the following attributes. The attribute creates the corresponding UI control automatically.

## `[LocalToggleSetting]`

Creates a toggle (checkbox) for a `ConfigEntry<bool>`.

```csharp
[LocalToggleSetting]
public ConfigEntry<bool> ShowHints { get; private set; } = config.Bind("UI", "Show Hints", true);
```

Optional parameters: `name` (override the display name), `description`.

## `[LocalSliderSetting]`

Creates a slider for a `ConfigEntry<float>`.

```csharp
[LocalSliderSetting(min: 0.5f, max: 1.5f, suffixType: MiraNumberSuffixes.Multiplier,
                    formatString: "0.00", displayValue: true)]
public ConfigEntry<float> ButtonScale { get; private set; } = config.Bind("UI", "Button Scale", 0.75f);
```

| Parameter      | Type                 | Default | Description                                                        |
| -------------- | -------------------- | ------- | ------------------------------------------------------------------ |
| `min`          | `float`              | `0`     | Minimum slider value.                                              |
| `max`          | `float`              | `100`   | Maximum slider value.                                              |
| `displayValue` | `bool`               | `false` | Show the current value on the slider.                              |
| `formatString` | `string?`            | `null`  | Format string for the displayed number.                            |
| `roundValue`   | `bool`               | `false` | Round the value to whole numbers.                                  |
| `suffixType`   | `MiraNumberSuffixes` | `None`  | Suffix appended to the value (`Seconds`, `Percent`, `Multiplier`). |

## `[LocalNumberSetting]`

Creates a number input with increment/decrement buttons for a `ConfigEntry<float>`.

```csharp
[LocalNumberSetting(min: 1f, max: 10f, increment: 1f,
                    suffixType: MiraNumberSuffixes.None, formatString: "0")]
public ConfigEntry<float> MaxPlayers { get; private set; } = config.Bind("Game", "Max Players", 5f);
```

| Parameter      | Type                 | Default | Description                             |
| -------------- | -------------------- | ------- | --------------------------------------- |
| `min`          | `float`              | `1`     | Minimum value.                          |
| `max`          | `float`              | `5`     | Maximum value.                          |
| `increment`    | `float`              | `1`     | Amount to change per button press.      |
| `suffixType`   | `MiraNumberSuffixes` | `None`  | Suffix appended to the value.           |
| `formatString` | `string?`            | `null`  | Format string for the displayed number. |

## `[LocalEnumSetting]`

Creates a cycle button for a `ConfigEntry<TEnum>`.

```csharp
[LocalEnumSetting]
public ConfigEntry<MyMode> Mode { get; private set; } = config.Bind("General", "Mode", MyMode.Default);
```

Optional `names` parameter: an array of display strings to override the default enum names.

## `[LocalSettingsButton]`

Creates a clickable button in the tab. Apply to a `LocalSettingsButton` property, not a `ConfigEntry`.

```csharp
[LocalSettingsButton]
public LocalSettingsButton OpenOtherTab { get; private set; } =
    new("Open Other Tab", () => LocalSettingsTabSingleton<OtherTab>.Instance.Open());
```

# `LocalSettingTabAppearance`

`LocalSettingTabAppearance` is a record struct that controls the visual style of a tab. All properties have sensible defaults.

| Property               | Type                     | Default                 | Description                                       |
| ---------------------- | ------------------------ | ----------------------- | ------------------------------------------------- |
| `TabColor`             | `Color`                  | `Color.white`           | Main color of the tab.                            |
| `TabIcon`              | `LoadableAsset<Sprite>?` | `null`                  | Icon displayed on the tab button.                 |
| `TabButtonColor`       | `Color`                  | `Color.white`           | Color of the tab button background.               |
| `TabButtonHoverColor`  | `Color`                  | `Palette.AcceptedGreen` | Color of the tab button when hovered.             |
| `TabButtonActiveColor` | `Color`                  | `Palette.AcceptedGreen` | Color of the tab button when the tab is open.     |
| `HideIconOnHover`      | `bool`                   | `true`                  | Hide the icon when the cursor is over the button. |
| `ToggleActiveColor`    | `Color`                  | `Palette.AcceptedGreen` | Color of enabled toggles.                         |
| `ToggleInactiveColor`  | `Color`                  | `Color.red`             | Color of disabled toggles.                        |
| `ToggleHoverColor`     | `Color`                  | `Palette.AcceptedGreen` | Color of toggles when hovered.                    |
| `NumberColor`          | `Color`                  | `Color.white`           | Color of number input buttons.                    |
| `NumberHoverColor`     | `Color`                  | `Palette.AcceptedGreen` | Color of number input buttons when hovered.       |
| `SliderColor`          | `Color`                  | `Color.white`           | Color of slider handles.                          |
| `SliderHoverColor`     | `Color`                  | `Palette.AcceptedGreen` | Color of slider handles when hovered.             |
| `EnumColor`            | `Color`                  | `Color.white`           | Color of enum cycle buttons.                      |
