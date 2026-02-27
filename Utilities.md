Mira API provides a variety of utilities, extensions, and helpers for common Among Us modding tasks. This page does not cover role-specific or option-specific utilities such as `RoleId` or `OptionGroupSingleton<T>`.

## ShaderID

`MiraAPI.Utilities.ShaderID` provides precomputed `Shader.PropertyToID` values for nearly every shader property used by the base game, avoiding repeated lookups at runtime.

Use the static fields directly for known properties:

```csharp
renderer.material.SetColor(ShaderID.BodyColor, Color.red);
renderer.material.SetFloat(ShaderID.Outline, 1f);
```

For any property not included as a static field, use `ShaderID.Get(string name)`, which caches the result on first call:

```csharp
int id = ShaderID.Get("_MyCustomProperty");
```

Precomputed fields include: `BodyColor`, `BackColor`, `VisorColor`, `MainTex`, `Mask`, `MaskComp`, `MaskLayer`, `Stencil`, `StencilComp`, `Color`, `Opacity`, `Outline`, `OutlineColor`, `AddColor`, `Percent`, `PercentY`, `Desat`, `PlayerRadius`, `LightRadius`, `LightOffset`, `FlashlightSize`, `FlashlightAngle`, `NormalizedUvs`, `Buckets`, `FullBuckets`, `Rad`, `FaceColor`, `CrossHair`, `CrossColor`, `Center`, `Color2`, `Speed`, `AltTex`, `Perc`, `VertexOffsetX`, `VertexOffsetY`, `Fade`.

## General Extensions

Extension methods on various types. All are in `MiraAPI.Utilities.Extensions`.

| Method                                                                                                                                                                                                           | Description                                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `void BaseClose(this Minigame self)`                                                                                                                                                                             | Safely closes a custom Minigame without crashes when overriding `Minigame.Close`.                                                |
| `void SetCooldownFormat(this ActionButton button, float timer, float maxTimer, string format="0")`                                                                                                               | Sets a button's cooldown fill and timer text using a format string.                                                              |
| `void SetFillUpFormat(this ActionButton button, float timer, float maxTimer, string format="0")`                                                                                                                 | Sets the fill-up (charging) variant of a cooldown button. Adds a shake effect when the timer is below 3 seconds.                 |
| `PlayerControl? GetPlayer(this PlayerVoteArea state)`                                                                                                                                                            | Gets the `PlayerControl` associated with a `PlayerVoteArea` in a meeting.                                                        |
| `int GetTasksLeft(this PlayerControl player)`                                                                                                                                                                    | Returns the number of incomplete tasks for a player.                                                                             |
| `bool IsHost(this PlayerControl playerControl)`                                                                                                                                                                  | Returns true if the player is the game host (or if a tutorial is active).                                                        |
| `bool IsInteger(this float number)`                                                                                                                                                                              | Returns true if the float value is approximately a whole number.                                                                 |
| `PlayerVoteData GetVoteData(this PlayerControl player)`                                                                                                                                                          | Returns the `PlayerVoteData` component attached to a player. Results are cached. See [Meetings and Voting](Meetings-and-Voting). |
| `KeyValuePair<byte, int> MaxPair(this Dictionary<byte, int> self, out bool tie)`                                                                                                                                 | Returns the entry with the highest value. Sets `tie` to true if two entries share the maximum.                                   |
| `KeyValuePair<byte, float> MaxPair(this Dictionary<byte, float> self, out bool tie)`                                                                                                                             | Float overload of `MaxPair`.                                                                                                     |
| `ConstructorInfo? GetBestConstructor(this Type type, params object[] args)`                                                                                                                                      | Returns the constructor whose parameter types most closely match the given arguments.                                            |
| `IEnumerable<ConstructorInfo> GetValidConstructors(this Type type, params object[] args)`                                                                                                                        | Returns all constructors of a type compatible with the given arguments.                                                          |
| `int GetInheritanceDistance(Type from, Type to)`                                                                                                                                                                 | Returns the number of inheritance steps between two types.                                                                       |
| `string ToDisplayString(this Enum @enum)`                                                                                                                                                                        | Converts a PascalCase enum name to a spaced display string (e.g., `MyValue` becomes `My Value`).                                 |
| `void EnableStencilMasking(this TMP_Text text)`                                                                                                                                                                  | Enables stencil masking on a `TMP_Text` object.                                                                                  |
| `bool IsStatic(this Type type)`                                                                                                                                                                                  | Returns true if a type is a static class.                                                                                        |
| `string? Truncate(this string? value, int maxLength, string truncationSuffix = "…")`                                                                                                                             | Truncates a string to a maximum length and appends a suffix.                                                                     |
| `Queue<NetData[]> ChunkNetData(this IEnumerable<NetData> dataCollection, int chunkSize)`                                                                                                                         | Splits a collection of `NetData` objects into byte-size-bounded chunks for network transmission.                                 |
| `bool IsCustom(this OptionBehaviour optionBehaviour)`                                                                                                                                                            | Returns true if the given `OptionBehaviour` belongs to a Mira custom option.                                                     |
| `List<T> Randomize<T>(this List<T> list)`                                                                                                                                                                        | Returns a new list with the elements in a random order.                                                                          |
| `Color32 GetShadowColor(this Color32 color, byte darknessAmount)`                                                                                                                                                | Returns a darkened `Color32` by subtracting a fixed amount from each channel.                                                    |
| `Color DarkenColor(this Color color, float amount = 0.45f)`                                                                                                                                                      | Darkens a `Color` by a float amount (0–1).                                                                                       |
| `Color LightenColor(this Color color, float amount = 0.45f)`                                                                                                                                                     | Lightens a `Color` by a float amount (0–1).                                                                                      |
| `DeadBody? GetNearestDeadBody(this PlayerControl playerControl, float radius)`                                                                                                                                   | Gets the nearest unreported dead body to a player within a radius.                                                               |
| `T? GetNearestObjectOfType<T>(this PlayerControl playerControl, float radius, ContactFilter2D filter, string? colliderTag = null, Predicate<T>? predicate = null) where T : Component`                           | Gets the nearest collider-based object of a type within a radius.                                                                |
| `PlayerControl? GetClosestPlayer(this PlayerControl playerControl, bool includeImpostors, float distance, bool ignoreColliders = false, bool includeGhosts = false, Predicate<PlayerControl>? predicate = null)` | Gets the single closest player matching the given criteria.                                                                      |
| `void UpdateOutline(this Renderer renderer, Color? color)`                                                                                                                                                       | Sets or clears the outline on a renderer. Pass `null` to remove the outline.                                                     |
| `Il2CppSystem.Collections.Generic.List<T> ToIl2CppList<T>(this List<T> systemList)`                                                                                                                              | Converts a managed `List<T>` to an Il2Cpp list.                                                                                  |

## Enumerable Extensions

Extension methods on `IEnumerable<T>`. All are in `MiraAPI.Utilities.EnumerableExtensions`.

| Method                                                              | Description                                                                                  |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `IEnumerable<T> Shuffle<T>(this IEnumerable<T> source)`             | Returns the elements of the sequence in a random order using a new `Random` instance.        |
| `IEnumerable<T> Shuffle<T>(this IEnumerable<T> source, Random rng)` | Returns the elements of the sequence in a random order using the provided `Random` instance. |

## Color Extensions

Extension methods on `Color` for contrast and accessibility. All are in `MiraAPI.Utilities.ColorExtensions`, following the WCAG 2.1 specification.

| Method                                                                                   | Description                                                                                            |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `float GetRelativeLuminance(this Color color)`                                           | Returns the relative luminance of a color (0 = black, 1 = white).                                      |
| `float GetContrastRatio(this Color colorA, Color colorB)`                                | Calculates the contrast ratio between two colors.                                                      |
| `Color FindAlternateColor(this Color color, float desiredRatio = 4.5f)`                  | Returns a light or dark alternate color that meets the desired contrast ratio against the base color.  |
| `Color FindMinimumContrastColor(Color baseColor, Color targetColor, float desiredRatio)` | Finds the closest color to `targetColor` that achieves the desired contrast ratio against `baseColor`. |

## Helpers

Static helper methods for common tasks. All are in `MiraAPI.Utilities.Helpers`.

| Method                                                                                                                                                                                                         | Description                                                                                                               |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `List<PlayerControl> GetAlivePlayers()`                                                                                                                                                                        | Returns all living, connected players with valid objects.                                                                 |
| `bool CheckChance(int probability)`                                                                                                                                                                            | Returns true with the given percent probability (0–100). Always false at 0, always true at 100.                           |
| `Vent? GetVentById(int id)`                                                                                                                                                                                    | Gets a vent by its ID from the current ship.                                                                              |
| `ArrowBehaviour CreateArrow(Transform parent, Color color)`                                                                                                                                                    | Creates and returns an `ArrowBehaviour` object parented to the given transform.                                           |
| `T? FindClosestObjectOfType<T>(List<T> objectList, Vector3 position) where T : MonoBehaviour`                                                                                                                  | Returns the element in the list closest to the given world position.                                                      |
| `LobbyNotificationMessage CreateAndShowNotification(string text, Color color, AudioClip? clip = null, Sprite? spr = null)`                                                                                     | Shows a HUD notification at the default position.                                                                         |
| `LobbyNotificationMessage CreateAndShowNotification(string text, Color color, Vector3 localPos, AudioClip? clip = null, Sprite? spr = null)`                                                                   | Shows a HUD notification at a specific local position.                                                                    |
| `IEnumerator EmptyCoroutine()`                                                                                                                                                                                 | Returns a coroutine that does nothing. Useful as a no-op placeholder.                                                     |
| `ContactFilter2D CreateFilter(int layerMask)`                                                                                                                                                                  | Creates a `ContactFilter2D` from a layer mask integer.                                                                    |
| `PlainShipRoom? GetRoom(Vector3 pos)`                                                                                                                                                                          | Returns the ship room containing the given world position.                                                                |
| `List<DeadBody> GetNearestDeadBodies(Vector2 source, float radius, ContactFilter2D filter)`                                                                                                                    | Returns all dead bodies within a radius of a point.                                                                       |
| `List<T> GetNearestObjectsOfType<T>(Vector2 source, float radius, ContactFilter2D filter, string? colliderTag = null) where T : Component`                                                                     | Returns all collider-based objects of a type within a radius.                                                             |
| `List<PlayerControl> GetClosestPlayersInCircle(Vector2 source, float radius, bool ignoreColliders = true)`                                                                                                     | Returns all players within a radius of a world point.                                                                     |
| `List<PlayerControl> GetClosestPlayers(PlayerControl source, float distance = 2f, bool ignoreColliders = true, bool ignoreSource = true)`                                                                      | Returns all players within range of a source player, sorted by distance.                                                  |
| `List<PlayerControl> GetClosestPlayers(Vector2 source, float distance = 2f, bool ignoreColliders = true)`                                                                                                      | Returns all players within range of a world point, sorted by distance.                                                    |
| `TextMeshPro CreateTextLabel(string name, Transform parent, AspectPosition.EdgeAlignments alignment, Vector3 distance, float fontSize = 2f, TextAlignmentOptions textAlignment = TextAlignmentOptions.Center)` | Creates a `TextMeshPro` label with automatic aspect-ratio positioning.                                                    |
| `DeadBody? GetBodyById(byte id)`                                                                                                                                                                               | Gets the `DeadBody` whose `ParentId` matches the given player ID.                                                         |
| `string GetSuffix(MiraNumberSuffixes suffix)`                                                                                                                                                                  | Returns the display string for a `MiraNumberSuffixes` value (e.g., `Seconds` → `"s"`).                                    |
| `string FormatValue(float value, MiraNumberSuffixes suffix = MiraNumberSuffixes.None, string formatString = "0.0")`                                                                                            | Formats a float with an optional suffix (uses `TranslationController` for seconds).                                       |
| `string FirstLetterToUpper(string str)`                                                                                                                                                                        | Converts the first letter of a string to uppercase using the current culture.                                             |
| `string RandomString(int length, string chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789")`                                                                                                                       | Generates a random string of the given length from the given character set.                                               |
| `Scroller CreateScroller(Transform parent, BoxCollider2D hitBoxCollider)`                                                                                                                                      | Creates a vertical `Scroller` UI element. Add child objects to `scroller.Inner`.                                          |
| `void DivideSize(GameObject obj, float amount)`                                                                                                                                                                | Divides the width of all `BoxCollider2D` and `SpriteRenderer` components on an object.                                    |
| `KeyboardKeyCode GetKeybindByActionId(int actionId)`                                                                                                                                                           | Returns the keyboard key currently mapped to a Rewired action ID.                                                         |
| `MethodBase? GetStateMachineMoveNext<T>(string methodName)`                                                                                                                                                    | Reflects into the IL2CPP state machine for an async method in `T` and returns its `MoveNext` method for Harmony patching. |
| `string GetRoleName(this RoleBehaviour role)`                                                                                                                                                                  | Returns the display name of a role, using `ICustomRole.RoleName` for custom roles.                                        |

## StateMachineWrapper\<T\>

`MiraAPI.Utilities.StateMachineWrapper<T>` simplifies patching IL2CPP-compiled async/coroutine state machines via Harmony. Compiler-generated classes can change names
across platforms and updates, but using the wrapper allows for building single
cross-platform DLLs.

```csharp
// Example: patching the MoveNext of a state machine method on SomeClass
[HarmonyPatch]
static class Patch
{
    static MethodBase TargetMethod() => Helpers.GetStateMachineMoveNext<SomeClass>("MyCoroutineMethod");

    static void Prefix(Il2CppObjectBase __instance)
    {
        var wrapper = new StateMachineWrapper<SomeClass>(__instance);
        SomeClass parent = wrapper.Instance;
        int state = wrapper.GetState();
        var param = wrapper.GetParameter<float>("someParameter");
    }
}
```

| Member                                              | Description                                                                      |
| --------------------------------------------------- | -------------------------------------------------------------------------------- |
| `T Instance`                                        | The parent class instance that owns the state machine.                           |
| `int GetState()`                                    | Returns the current state index of the state machine.                            |
| `TField GetParameter<TField>(string parameterName)` | Returns a named parameter (local variable) from the state machine by reflection. |
