Generatables are templates for data generation and randomization.<br>

#### Architecture

Each Generatable holds a reference to the value to be generated. This value can be of any type. It must inherit from the base class `Generatable<T>` with T being the type of the generated data. The data generation is implemented inside the `Generatable<T>.Generate()` method. Additional variables for the generation can also be added to the template and should be made visible to the inspector.<br>

For some Generatables additional information passed on by the containing type object might be necessary for preprocessing purposes. In such situations the `Generatable<T>.Generate()` method is not used, but instead implemented in the sub type and overloaded with the additional needed parameters. In this case the base property `Generatable<T>.SupportsDefaultGeneration` should be implemented as false.

```cs
public class GeneratableMapLayout : Generatable<MapLayout>
{
    protected override bool SupportsDefaultGeneration => false;

    public void Generate(Map map)
    {
        // The containing TypeObject Map is used to for generating the MapLayout.
    }
}
```

#### GeneratableTypeObject

This class is used for TypeObject reference wrappers. This means that TypeObjects that contain other TypeObjects should not reference them in their real type but in an implemented `GeneratableTypeObject<T>` inherited type where T is the TypeObject to be referenced. This way the generation process can be passed down the dependency hierarchy. When a TypeObject is generated from the inspector of the containing more complex TypeObject, the lifetime of the generated TypeObject ends when the application domain is reloaded (by starting/stopping play mode in Unity). Therefore such temporary objects have to be saved as their own assets. This can be done from within the inspector.