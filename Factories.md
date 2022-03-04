Factories are used to create GameObjects and Components during the [Creation Stage](Game-Initialization).<br>

Just like [[TypeObjects]] each Component has an associated Factory class inheriting from the `Factory<TObj, TCom>` base class with `TObj` being the type of the TypeObject to be used for creation and `TCom` being the type of the Component to be created.<br>

#### Create method

Factories need to implement the `Factory<TObj, TCom>.Create()` method. In this method any data initialization logic should be performed. Data values stored in the TypeObject that is accessible by the `Factory<TObj, TCom>.Object` field should be assigned to the Component which is accessible by the `Factory<TObj, TCom>.Component` field in there. Also following the dependency hierarchy from the [Generation phase](Game-Intitialization) any dependend Components should be created using their associated Factory.
Furthermore any event handlers and callbacks implemented in the Component should be subscribed to the corresponding event. Finally the Component member is returned.

#### GameObject creation

Factories are also used to create the GameObjects containing the Components and placing them correctly in Unity's object hierarchy.<br>
The GameObject the Component is added to and the parent GameObject can be passed as optional arguments to the `Factory<TObj, TCom>` base constructor. If no GameObject is supplied a new one will be instantiated. If no parent is supplied the GameObject will be placed in the hierarchy root. If multiple Components of the Factory's corresponding type should be able to be added to the object, the `allowMultiple` parameter of the base constructor may be used. The parameter `startInactive` instantiates the GameObject in an inactive state which prohibits calls of the `Start()` and `Update()` event functions on the Component to be added until the GameObject is activated.


