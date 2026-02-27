Mira API provides a powerful events interface to simplify modding and improve compatibility between mods. It is highly recommended to use Mira events instead of Harmony patches when applicable, because Mira events are designed with compatibility in mind. Mira also provides various built-in events for commonly patched functions, detailed in the [Built-in Events](#built-in-events) section below.

The events interface is made of two parts: events and event handlers.

# Events

All events are classes that inherit from `MiraEvent`. Event classes can expose any number of properties. For example, `CompleteTaskEvent`, provided by Mira, exposes the player who completed the task and the task itself:

```csharp
public class CompleteTaskEvent : MiraEvent
{
    public PlayerControl Player { get; }
    public PlayerTask Task { get; }

    public CompleteTaskEvent(PlayerControl player, PlayerTask task)
    {
        Player = player;
        Task = task;
    }
}
```

Mira provides two base classes for events:

- `MiraEvent` — a standard event with no special cancellation support.
- `MiraCancelableEvent` — an event that handlers can cancel to prevent the associated action from occurring. For example, canceling `BeforeMurderEvent` will stop the murder.

You can create your own events by inheriting from either base class and invoking them with `MiraEventManager.InvokeEvent`:

```csharp
var myCustomEvent = new MyCustomEvent(somePlayer, someTarget);
MiraEventManager.InvokeEvent(myCustomEvent);
```

If you only know the event type at runtime, use the overload that accepts a `Type`:

```csharp
var eventType = GetMyCustomEventType();
var @event = (MiraEvent)Activator.CreateInstance(eventType)!;
MiraEventManager.InvokeEvent(@event, eventType);
```

# Event Handlers

Event handlers are delegates invoked when an event is triggered. Every handler has a `void` return type and a single parameter of the event type. Handlers also have a priority that controls the order in which they are called — lower values run first. Handlers can be registered in two ways:

- Call `MiraEventManager.RegisterEventHandler`.
- Use the `[RegisterEvent]` attribute on a static method.

## `RegisterEventHandler` and `UnregisterEventHandler`

`RegisterEventHandler` can be called at any time and returns a `MiraEventHandle` that can later be used to unregister the handler. The optional `priority` parameter controls execution order.

```csharp
var handle = MiraEventManager.RegisterEventHandler<UpdateSystemEvent>(@event =>
{
    Logger<ExamplePlugin>.Info(@event.SystemType.ToString());
});

MiraEventManager.UnregisterEventHandler(handle);
```

You can also pass a named method, provided it has the correct signature:

```csharp
public static void OnUpdateSystem(UpdateSystemEvent @event)
{
    Logger<ExamplePlugin>.Info(@event.SystemType.ToString());
}

MiraEventManager.RegisterEventHandler<UpdateSystemEvent>(OnUpdateSystem, 5); // priority of 5
```

## `RegisterEventAttribute`

The `[RegisterEvent]` attribute is a quick way to register a handler at plugin load time. The method must be **static**, return `void`, and take a single parameter of the event type. An optional priority can be passed to the attribute.

```csharp
[RegisterEvent(5)] // priority of 5
public static void OnUpdateSystem(UpdateSystemEvent @event)
{
    Logger<ExamplePlugin>.Info(@event.SystemType.ToString());
}
```

# Built-in Events

Mira API provides built-in events under the `MiraAPI.Events.Vanilla` and `MiraAPI.Events.Mira` namespaces.

## Mira Events

These events relate to Mira API features. All button events are fired locally only.

| Event                            | Cancelable | Exposed Properties                                       | Description                                                                                  |
| -------------------------------- | ---------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `MiraButtonClickEvent`           | Yes        | `Button` (`CustomActionButton`)                          | Fired when any custom Mira button is clicked.                                                |
| `MiraButtonClickEvent<T>`        | Yes        | `Button` (`T`), `GenericClickEvent`                      | Fired when the specific custom button of type `T` is clicked. Fired after the generic event. |
| `MiraButtonCancelledEvent`       | No         | `Button` (`CustomActionButton`)                          | Fired when any Mira button click event is canceled.                                          |
| `MiraButtonCancelledEvent<T>`    | No         | `Button` (`T`)                                           | Fired when the specific Mira button click event for type `T` is canceled.                    |
| `VanillaButtonClickEvent`        | Yes        | `Button` (`AbilityButton`), `PlayerTarget`, `VentTarget` | Fired when a vanilla ability button is clicked. Do not use for custom buttons.               |
| `VanillaButtonClickEvent<T>`     | Yes        | `Button` (`T`), `GenericClickEvent`                      | Fired when the specific vanilla button of type `T` is clicked.                               |
| `VanillaButtonCancelledEvent`    | No         | `Button` (`AbilityButton`)                               | Fired when a vanilla button click event is canceled.                                         |
| `VanillaButtonCancelledEvent<T>` | No         | `Button` (`T`)                                           | Fired when the specific vanilla button click event for type `T` is canceled.                 |

## Vanilla Events

These events correspond to vanilla game behavior. Using these is preferred over Harmony patches.

### Gameplay

| Event                   | Cancelable | Exposed Properties                               | Description                                                                          |
| ----------------------- | ---------- | ------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `BeforeMurderEvent`     | Yes        | `Source`, `Target`, `InMeeting` (`MeetingCheck`) | Fired before a murder attempt. Cancel to prevent the kill.                           |
| `AfterMurderEvent`      | No         | `Source`, `Target`, `DeadBody?`                  | Fired after a successful murder.                                                     |
| `BeforeGameEndEvent`    | Yes        | `Reason` (`GameOverReason`)                      | Fired before `RpcEndGame` is called. Cancel to prevent the game from ending.         |
| `GameEndEvent`          | No         | `EndGameManager`                                 | Fired when the end game screen is set up.                                            |
| `IntroBeginEvent`       | No         | `IntroCutscene`                                  | Fired when the intro cutscene begins.                                                |
| `IntroEndEvent`         | No         | `IntroCutscene`                                  | Fired when the intro cutscene ends.                                                  |
| `IntroRoleRevealEvent`  | No         | `IntroCutscene`                                  | Fired when the player's role is revealed on the intro cutscene.                      |
| `BeforeRoundStartEvent` | Yes        | `TriggeredByIntro` (`bool`)                      | Fired before `RoundStartEvent`. Cancel to prevent the round start event from firing. |
| `RoundStartEvent`       | No         | `TriggeredByIntro` (`bool`)                      | Fired at the start of each round, after the intro cutscene or after exile.           |
| `SetRoleEvent`          | No         | `Player`, `Role` (`RoleTypes`)                   | Fired after a player's role is assigned.                                             |

### Map

| Event                     | Cancelable | Exposed Properties                        | Description                                                        |
| ------------------------- | ---------- | ----------------------------------------- | ------------------------------------------------------------------ |
| `CloseDoorsEvent`         | Yes        | `Room` (`SystemTypes`)                    | Fired when a door is closed. Cancel to prevent it.                 |
| `PlayerOpenSabotageEvent` | Yes        | `MapBehaviour`                            | Fired when a player opens the sabotage map. Cancel to prevent it.  |
| `UpdateSystemEvent`       | Yes        | `SystemType`, `Player`, `Amount` (`byte`) | Fired when a ship system is updated. Cancel to prevent the update. |

### Meeting

More information about meeting events can be found on the [Meetings and Voting](Meetings-and-Voting) page.

#### General

| Event               | Cancelable | Exposed Properties                                                  | Description                                                                                                            |
| ------------------- | ---------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `ReportBodyEvent`   | Yes        | `Reporter`, `Target` (`NetworkedPlayerInfo?`), `Body` (`DeadBody?`) | Fired when a body is reported or the emergency button is pressed. `Target` and `Body` are null for emergency meetings. |
| `StartMeetingEvent` | No         | `MeetingHud`                                                        | Fired when a meeting starts. Fired after Mira resets votes, so add any custom starting votes here.                     |
| `EndMeetingEvent`   | No         | `MeetingHud`                                                        | Fired when a meeting ends.                                                                                             |
| `EjectionEvent`     | No         | `ExileController`                                                   | Fired when a player is ejected.                                                                                        |

#### Voting

| Event                    | Cancelable | Exposed Properties                                                                    | Description                                                                                                                                   |
| ------------------------ | ---------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `BeforeVoteEvent`        | Yes        | `VoteArea` (`PlayerVoteArea`), `Player`                                               | Fired before the local player confirms a vote. Cancel to prevent the vote.                                                                    |
| `AfterVoteEvent`         | No         | `VoteArea` (`PlayerVoteArea`), `Player`                                               | Fired after the local player successfully votes or skips.                                                                                     |
| `MeetingSelectEvent`     | No         | `VoteData` (`PlayerVoteData`), `TargetId`, `TargetPlayerInfo`, `AllowSelect`          | Fired when a player selects a vote area. `AllowSelect` can be set to block the selection.                                                     |
| `HandleVoteEvent`        | Yes        | `VoteData`, `Player`, `TargetId`, `TargetPlayerInfo`, `PreventVote`                   | Fired when Mira processes an incoming vote. Cancel to apply custom vote behavior instead.                                                     |
| `CheckForEndVotingEvent` | Yes        | `IsVotingComplete` (`bool`), `ForceEndVoting` (`bool`)                                | Fired when the game checks whether voting should end. Set `ForceEndVoting` to force an end, or cancel to skip the default end logic.          |
| `DummyVoteEvent`         | Yes        | `Dummy`, `VoteData`, `CanSkip`, `PlayerIsValid`                                       | Fired before a dummy player selects their vote. Cancel to prevent the dummy from voting.                                                      |
| `ProcessVotesEvent`      | No         | `Votes` (`List<CustomVote>`), `ExiledPlayer`, `ExiledPlayerModified`, `VotesModified` | Fired on the host after votes are calculated. Modify `ExiledPlayer` to change who is exiled.                                                  |
| `PopulateResultsEvent`   | Yes        | `Votes` (`List<CustomVote>`)                                                          | Fired when vote results are populated for display. Canceling is strongly discouraged unless you fully handle all vote display logic yourself. |
| `VotingCompleteEvent`    | No         | `MeetingHud`                                                                          | Fired when the voting phase ends.                                                                                                             |

### Player

| Event                  | Cancelable | Exposed Properties                           | Description                                            |
| ---------------------- | ---------- | -------------------------------------------- | ------------------------------------------------------ |
| `CompleteTaskEvent`    | No         | `Player`, `Task`                             | Fired when a player completes a task.                  |
| `CompleteHnsTaskEvent` | No         | `Player`, `Task`, `HnsManager`               | Fired when a player completes a task in Hide and Seek. |
| `PlayerDeathEvent`     | No         | `Player`, `DeathReason`, `DeadBody?`         | Fired when a player dies.                              |
| `PlayerJoinEvent`      | No         | `ClientData`                                 | Fired when a player joins the lobby.                   |
| `PlayerLeaveEvent`     | No         | `ClientData`, `Reason` (`DisconnectReasons`) | Fired when a player leaves the game.                   |

### Usables

| Event               | Cancelable | Exposed Properties                     | Description                                                                                                                 |
| ------------------- | ---------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `EnterVentEvent`    | Yes        | `Player`, `Vent?`                      | Fired when a player enters a vent. Cancel to prevent it.                                                                    |
| `ExitVentEvent`     | Yes        | `Player`, `Vent?`                      | Fired when a player exits a vent. Cancel to prevent it.                                                                     |
| `PlayerUseEvent`    | Yes        | `Usable`, `IsVent`, `IsPrimaryConsole` | Fired locally when a player uses an `IUsable`. `IsPrimaryConsole` is true for `Console`, `MapConsole`, and `SystemConsole`. |
| `PlayerCanUseEvent` | Yes        | `Usable`, `IsVent`, `IsPrimaryConsole` | Fired locally by `HudManager` to determine if an `IUsable` can be used. Inherits from `PlayerUseEvent`.                     |
