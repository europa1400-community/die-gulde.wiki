Components are what give GameObjects behaviour.<br>
They are used to implement functionality for specific entities or for whole singular systems.<br>

In GuldeLib Components are implemented following some paradigms:

1. Components are designed to have a singular purpose and be reusable.
2. Components are constructed by [Factories](Factories) and are not added to prefabs/GameObjects manually.
3. Each Component has an accompanying [TypeObject](TypeObjects).
4. Components do not serialize their properties but expose them to the inspector.

Furthermore Components are able to implement [Unity event functions](https://docs.unity3d.com/Manual/ExecutionOrder.html), namely `Awake`, `Start` and `Update`.<br>
They are used for initialization logic and access to the main game update loop.

Components inherit from `UnityEngine.MonoBehaviour` and are suffixed with `Component`.