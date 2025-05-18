Mira API provides a powerful Events interface to simplify modding and improve compatibility between mods. It is highly recommended to use Mira Events instead of Harmony patches when applicable because Mira Events are designed for compatibility. In addition, Mira provides various built-in events for commonly patched functions to aid in compatibility. These events are detailed in the [Built-in Events section](#built-in-events) below.

The Events interface is made of two components, events and event handlers.


# Events

All events are defined in a class that inherits from MiraEvent. Event classes can have an arbitrary number of members, specified by the developer's requirements. For example, the CompleteTaskEvent below, which is provided in Mira, has a property for the player who completed the task and a property for the task that was completed.
```cs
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

# Event Handlers

Event handlers are delegates that are invoked when an event is triggered. Every event handler has a return type of `void` and a single parameter, an object that inherits from `MiraEvent`. Event handlers also have a priority that determines the order they are called in. Lower values are run first, and can be set during registration. Event handlers can be registered with either of the following methods:

- Call `MiraEventManager.RegisterEventHandler`.
- Use the `RegisterEventAttribute` on a method.


## `RegisterEventHandler` and `UnregisterEventHandler`

The `RegisterEventHandler` method is more flexible because it can be called at any time and returns a `MiraEventHandle` that can be used to unregister the event handler later. To unregister an event with a `MiraEventHandle`, call `MiraEventManager.UnregisterEventHandler`. The priority of the event handler can be set with the `priority` parameter in the `RegisterEventHandler` method. The following example demonstrates the usage of the `RegisterEventHandler` and `UnregisterEventHandler` methods:

```cs
var handle = MiraEventManager.RegisterEventHandler<UpdateSystemEvent>(@event =>
{
    Logger<ExamplePlugin>.Info(@event.SystemType.ToString());
});

MiraEventManager.UnregisterEventHandler(handle);
```

You can also pass a method into the `RegisterEventHandler`, but it must have the correct signature. See the following example:
```cs
public static void UpdateSystemEventHandler(UpdateSystemEvent @event)
{
    Logger<ExamplePlugin>.Info(@event.SystemType.ToString());
}

MiraEventManager.RegisterEventHandler<UpdateSystemEvent>(UpdateSystemEventHandler, 5); // Priority of 5
```


## `RegisterEventAttribute`

The `RegisterEventAttribute` is quick and simple. To use it, you must define a **static** method with a return type of void and a single parameter for the `MiraEvent`. To set the priority with a `RegisterEventAttribute`, set the `priority` parameter. The following example demonstrates the `RegisterEventAttribute`:
```cs
[RegisterEvent(5)] // priority of 5
public static void UpdateSystemEventHandler(UpdateSystemEvent @event)
{
    Logger<ExamplePlugin>.Info(@event.SystemType.ToString());
}
```

# Built-in Events

Mira API provides various built-in events under the `MiraAPI.Events.Vanilla` and `MiraAPI.Events.Mira` namespaces. 