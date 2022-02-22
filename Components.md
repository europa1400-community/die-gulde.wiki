Components are what give GameObjects behaviour.<br>
They are used to implement functionality for specific entities or for whole singular systems.<br>

In GuldeLib Components are implemented following some paradigms:

1. Components are designed to have a singular purpose and be reusable.
2. Components are constructed by factories and are not added to prefabs/GameObjects manually.
3. Each Component has an accompanying TypeObject.
4. Components do not serialize their properties but expose them to the inspector.
