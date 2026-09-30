## Introduction
Event Listeners are components that listen to a specific [Event](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/Events) and then provides a response in the form on a UnityEvent. Note that the type of event listener must match the event type, so if a bool event is expected, you must use an EventListener of type bool as well. Typed events listeners also supports forwarding the raise parameter as a dynamic response

![](https://i.imgur.com/B3wI25s.png)

Event listeners are also fully debuggable through a variety of features. Like the [Event](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/Events) inspector, a fully featured [stacktrace window](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/Stacktrace-Window) is available. You can also simulate an incoming event through the inspector, and even select a debug value if the listener is typed.

![](https://camo.githubusercontent.com/0cad052fed815e216c82c1d83cd9a71a7aeb5aa2/68747470733a2f2f692e696d6775722e636f6d2f707649397935492e706e67)

When an event is raised, a gizmo is also drawn to visualize responses

![](https://camo.githubusercontent.com/1e80ab3b8c8ad8b00191858184718f23b0f09f0a/68747470733a2f2f692e696d6775722e636f6d2f475050336156522e676966)

## Script Reference
The class has a singular function for responding to an event. It differs depending on if a type is expected or not

```csharp
void OnEventRaised(T)
```

```csharp
void OnEventRaised()
```