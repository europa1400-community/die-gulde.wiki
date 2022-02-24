> The game initialization process explained

When a new game of Gulde is created and initiated by the GuldeLib, the following steps are being executed.

### 1. Generation

The data generation of each [Generatable](Generatables) in the game's dependency hierarchy will be processed.
This begins with the `Game` [TypeObject](TypeObjects) itself which will then continue to generate its dependend sub objects.
When generation is finished the TypeObjects will hold the final initial data and are ready for creation.

### 2. Creation

Now [[Factories]] come into play. Starting from the `GameFactory` each TypeObject's data will be copied into a receiving Component.
For this purpose GameObjects will be created by the factories and [[Components]] will be added to them.
When this is done, the hierarchy will be populated with GameObjects and their Components will hold their initial data given to them by the TypeObjects.

### 3. Simulation

The game is now ready to be simulated. The game and time loops will begin and Components will be initialized and simulated according to their implementation.
