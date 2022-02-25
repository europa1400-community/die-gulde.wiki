
TypeObjects are used during the generation and creation phase of [game initialization](Game-Initialization).<br>
Their main purpose is to store initial data values for [[Components]].<br>

The `TypeObject` base type inherits from Unity's `ScriptableObject` type, which allows these objects to be created as asset files in the Unity Editor.<br>
They can contain two kinds of properties.

#### Settings

Settings type properties are fixed data fields that do not have to be generated during the generation phase.<br>
An example for a setting would be `InventoryComponent.MaxSlots` because the number of slots an inventory is allowed to have should not be subject to any kind of randomization but be the same for a specific kind of inventory each time a new game is initiated.
Settings type ## ## variables do not fall under any type restrictions.

#### Generatables

Generatable properties contain data templates that are subject to randomization or any other kind of preprocessing during the generation phase.<br>
An example for a generatable would be `Pathfinder.Speed` as entities might be allowed to have slightly varying movement speed values.<br>
`Map.Nav` is another generatable that is used for preprocessing since the nav mesh needs to be calculated before simulation begins, but after the initial `MapLayout` is generated. Properties of this kind always need to be subtypes of `Generatable`. This is explained further in the [corresponding article](Generatables).

### Dependency hierarchy

TypeObjects form a dependency hierarchy. This means that more complex TypeObjects such as `Map` contain other more low level TypeObjects like `Market`. The subordinary objects are always referenced not in their base type but wrapped withing a generatable type. This enables the generation process to be passed down the hierarchy.