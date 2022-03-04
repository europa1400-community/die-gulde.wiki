Builders are [TypeObject](TypeObjects) accompanying helper classes that allow for easy creation of instances of TypeObjects.<br>
The implementation follows the [Builder](https://www.youtube.com/watch?v=zH2cz1o9Vsg) design pattern.
They are mainly used to create data objects for unit tests, but may also be used to simplify syntax in library code.

Builder classes need to inherit from the base `Builder<T>` class where `T` is the type of the TypeObject to be constructed.<br>
Their implementation is best explained by example:

```cs
public class Something : TypeObject<Something>
{
    public int SomeNumber { get; set; }
}

public class SomethingBuilder : Builder<Something>
{
    public SomethingBuilder WithSomeNumber(int number)
    {
        Object.SomeNumber = number;
        return this;
    }
}
```

Using the Builder class works like this:

```cs
public void SomeTest()
{
    var something = new SomethingBuilder().WithSomeNumber(42);
}
```

This way the `something` variable references a newly created instance of the `Something` TypeObject with the `Something.SomeNumber` property set to the value 42. The syntax can be made even shorter by creating a static class `A` or `An` containing static get-only properties that return new instances of the builder classes. The resulting syntax is even more humanely readable: `A.House.WithRooms(5).WithInhabitants(6)`