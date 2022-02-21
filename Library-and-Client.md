> The relationship between the GuldeLib and GuldeClient

The game is split into two main assemblies, GuldeLib and GuldeClient.<br>
<br>
**GuldeLib**:<br>
* Contains game logic and simulation
* Does not depend on a specific client

**GuldeClient**:<br>
* Contains the UI
* Provides a graphical representation for what happens in GuldeLib
* Depends on GuldeLib
* Initiates the game

<br>

Interaction between the assemblies works by the use of the [Observer Pattern](https://gameprogrammingpatterns.com/observer.html).<br>

We use the `event` keyword integrated to C# to provide a way for the GuldeClient to react to anything that happens in the GuldeLib simulation.<br>
For example when [Entities](EntityComponent) are moving, their changed position is provided via the `EntityComponent.PositionChanged` event so the GuldeClient is able to alter the graphical representation as needed without having to access the `EntityComponent.Position` property directly.