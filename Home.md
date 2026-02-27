A thorough, but simple, Among Us modding API and utility library that covers:

- Roles
- Options
- Modifiers
- Buttons
- Custom Colors
- Events
- Voting
- Assets
- Keybinds
- Local Settings
- Custom Game Over Conditions
- Compatibility
- ~~Game Modes~~ (coming soon)

Mira API strives to be comprehensive, yet straightforward, while also using as many base game elements as possible.
The result is a less intrusive, better modding API that covers general use cases.

**Join the [Discord](https://discord.gg/all-of-us-launchpad-794950428756410429) for support and to stay updated on the latest releases**

# Get Started

To start using Mira API, you need to:

1. Add a reference to Mira API either through a [DLL](https://github.com/All-Of-Us-Mods/MiraAPI/releases), project reference, or [NuGet package](https://www.nuget.org/packages/AllOfUs.MiraAPI).
2. Add a BepInDependency on your plugin class like this: `[BepInDependency(MiraApiPlugin.Id)]`
3. Implement the IMiraPlugin interface on your plugin class.

The IMiraPlugin interface has some methods and properties that need to be properly implemented for Mira API to function correctly:

- `public string OptionsTitleText { get; }`: Shown as the heading for your mod's section in the Game Options menu.
- `public ConfigFile GetConfigFile()`: Returns the plugin's BepInEx config file. Used for persisting custom options.
- `public string CustomOptionMenuNameOne { get; }` _(optional)_: Display name for the first custom options category. Defaults to `"Custom Category 1"`.
- `public string CustomOptionMenuNameTwo { get; }` _(optional)_: Display name for the second custom options category. Defaults to `"Custom Category 2"`.
- `public string ModifierMenuDescription { get; }` _(optional)_: Description shown in the Modifiers settings screen. Defaults to `"Configure modifiers and their settings here!"`.
- `public string CustomOptionMenuOneDescription { get; }` _(optional)_: Description for the first custom category. Defaults to `"Apply game settings for this mod!"`.
- `public string CustomOptionMenuTwoDescription { get; }` _(optional)_: Description for the second custom category. Defaults to `"Apply game settings for this mod!"`.

After following these steps, your plugin class should resemble this example one:

```csharp
[BepInAutoPlugin("mira.example", "MiraExampleMod")]
[BepInProcess("Among Us.exe")]
[BepInDependency(ReactorPlugin.Id)]
[BepInDependency(MiraApiPlugin.Id)] // The Mira API dependency attribute
[ReactorModFlags(ModFlags.RequireOnAllClients)]
public partial class ExamplePlugin : BasePlugin, IMiraPlugin
{
    public Harmony Harmony { get; } = new(Id);

    public string OptionsTitleText => "Mira API\nExample Mod";

    public ConfigFile GetConfigFile() => Config;

    public override void Load()
    {
        Harmony.PatchAll();
    }
}
```

# `MiraIgnoreAttribute`

Mark any class or property with `[MiraIgnore]` to exclude it from Mira's auto-discovery. This is useful if you have a class that inherits from a Mira base class but should not be registered (for example, an intermediate abstract base class).

```csharp
[MiraIgnore]
public abstract class MyBaseRole : CrewmateRole, ICustomRole { /* ... */ }
```

# `ModCompatibility`

`ModCompatibility` is a static helper for detecting other mods at runtime.

| Member                                                     | Description                                                                       |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `ModCompatibility.SubmergedId`                             | The BepInEx plugin ID string for the Submerged map mod (`"Submerged"`).           |
| `ModCompatibility.SubmergedLoaded(out Assembly? assembly)` | Returns `true` if Submerged is loaded. Outputs the Submerged assembly when it is. |

```csharp
if (ModCompatibility.SubmergedLoaded(out var submergedAssembly))
{
    // Apply Submerged-specific patches using the assembly.
}
```
