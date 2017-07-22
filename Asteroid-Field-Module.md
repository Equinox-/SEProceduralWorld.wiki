Description located [here](https://github.com/Equinox-/SEProceduralWorld/blob/master/ProceduralWorld/Voxels/Asteroids/MyObjectBuilder_AsteroidField.cs)

# Every asteroid field has....
### A Shape
The supported shapes are a filled sphere (`ShapeSphere` key with `InnerRadius` of `0`), spherical shell (`ShapeSphere` with `InnerRadius` not equal to `0`), or flattened torus (`ShapeRing`).

### One or More Asteroid Layers
- Every asteroid layer supports a minimum and maximum radius for the spawned asteroid (`AsteroidMinSize` and `AsteroidMaxSize`).
- Asteroids are distributed in cells of a custom size.  This can't be larger than the smallest dimension of the asteroid field's shape or nothing will get spawned.  For example a spherical shell with a thickness of 10km must have an asteroid spacing of at most 10km, preferably 5km
- The probability of an asteroid appearing in a cell is controlled by the `AsteroidDensity` key.  A density of one means an asteroid appears in every cell, zero means no asteroids will appear.
- Layers can be limited in where they appear by using the `UsableRegion` key.  When this is one the entire shape is used, when it is `0.5` the shape is shrunk by roughly 50%.
- An expensive option allows you to control what ores are allowed to appear in a layer.  Use the `RequiresOreSerial` and `ProhibitsOreSerial` keys to only spawn asteroids with or without the given ore.

### A Transformation
The transformation describes the transform from local shape space to world space.  All shapes are centered at the origin, so the translation component of this is the center of the asteroid field.

### A Seed
Used to seed the random number generator.  Just like every other procedural thing.