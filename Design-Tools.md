The design tools are used to create and debug the `.sbc` files that can be included in a mod to provide additional station parts.  To use them you need to include the `DesignTools` component in your `session.xml` configuration file.

# Part Export Tool
The part export tool, available to administrators and higher ranks under the command `/export` finds every grid in the world with a name starting with `EqProcBuild_`, applies the necessary transformation to create the part, then exports the part into the global storage directory for the mod (`%AppData%\SpaceEngineers\Storage\xxxxx_ProceduralWorld`) as `[grid name].sbc`.  Additionally, while not strictly necessary, please include a unique name for your set of station parts to prevent collisions.  For example, most parts I create are named as `EqProcBuild_Equi[SetName]_[PartName]_[PartVariant]`.  For example one of my demonstration modules is named `EqProcBuild_EquiDemo_Hall`.

## Mount Points
The generator uses the mount points specified on each part to figure out how to attach part together.  Every mount point has a name and a type, and two mount points with the same type should connect to each other.  To avoid collisions please prefix your mount point type with a short version of your name.

### Alignment
In order to align properly each mount point is made of one or more blocks, and each block has a piece type.  In order for two mount points to connect they must have the same mount type, and all blocks must connect to another block of the same piece type.

![Mount Point Example](https://puu.sh/xayRx/2ae3d37c92.png)
In this example there are two mount point blocks.  One with mount type `EquiHall`, piece type `Top`, and name `A` and another with the same mount type, name, but a different piece.  Because the names are the same (both `A`) the part manager knows these below to the same mount and a two-block mount point is created.  Having two mount point blocks with different piece types is one of the easiest ways to create a mount point since it acts just like the merge blocks in this example -- every merge block with piece type `Top` connects to another one of the same piece type, etc.  [Connection Example](https://puu.sh/xaz6F/3b9065fbf9.png)

#### Advanced: Repeated Piece Types
Sometimes you want there to be multiple orientations that two parts can connect in.  For instance, if you have a vertical tube it might be able to spin around it's long axis into 4 different orientations and still connect to the next tube properly.  You can solve this by either putting a single merge block in the center -- there are 4 ways two merge blocks can connect, each with a different orientation -- or by using repeated piece types.  While every block must connect to another block with the same piece type it is possible to use the same piece type on multiple blocks, which can give multiple ways to connect two parts together.

[Repeated Piece Type Example](https://puu.sh/xazi4/a8d144da02.png)
In this example there is a vertical tube that should be able to connect with itself in any orientation.  To do this we have 4 mount point blocks with the same piece type, mount type, and mount name.  When trying to connect these two parts the part manager will look for any orientation where all 4 mount point blocks connect with another one.

#### Advanced: Bias Directions
Every mount point block has one implicit bias direction, called the mount direction.  The mount direction will always point to the opposing mount point block.  For instance, if merge blocks `mrgA` and `mrgB` are connected, `mrgA.Position + mrgA.MountDirection = mrgB.Position` and `mrgB.Position + mrgB.MountDirection = mrgA.Position`.  This rule is what tells the part manager that a given orientation can actually connect two mounts.  Having additional mount point blocks then reduces the number of possible orientations.  Bias directions do the same thing, but in a single block.  Essentially it makes an additional rule: `mrgA.BiasDirection = mrgB.BiasDirection`.

[Bias Direction Example](https://puu.sh/xazIF/d74f501f3a.png)
In this example we are using a single mount point block, represented by the cockpit.  Without the extra bias direction this isn't enough to make the hallways connect properly, since [this](https://puu.sh/xazKt/045b73da0e.png) would be a valid connection.  The bias direction prohibits this though, since the `Up` direction on the left cockpit isn't the same as the `Up` direction on the right cockpit.

#### Advanced: Adjacency Rules
Mount points can also be configured to no attach to the same mount point (so the mount point named `Awesome` on the `Reactor` part won't connect with the mount point named `Awesome` on another instance of the `Reactor` part), or to not attach to the same part whatsoever (the mount point named `Awesome` will never connect with the `Reactor` part.)

### Mount Point Syntax
The part manager builds information about mount points from the names of blocks.  The syntax for these blocks is `Dummy [Mount Type]:[Piece Type] [Mount Name] [optional arguments...]`.  These names can either be in the `CustomName` of the block (what's visible in the grid terminal) or the `Name` of the block (visible in the `.sbc` file).  Arguments are space separated, and take the form `[ArgumentName]:[ArgumentValue]`.

#### Argument: Mount Direction
The mount direction is a required argument that defines where the connecting block should go.  For connectors it's `Forward`, and for merge blocks it is `Right`.  For more information see [Advanced: Bias Directions](https://github.com/Equinox-/SEProceduralWorld/wiki/Design-Tools#advanced-bias-directions).  The mount direction is specified with `D:[Direction]`, where `[Direction]` is a `Base6Direction` (`Up`, `Down`, `Left`...).
For example, if my mount point block is a merge block I may name it `Dummy EquiHall:Top A D:Right`.

#### Argument: Bias Directions
The bias directions described in [Advanced: Bias Directions](https://github.com/Equinox-/SEProceduralWorld/wiki/Design-Tools#advanced-bias-directions) can be specified using the `B:[Direction]` and `B2:[Direction]` arguments.  For example the cockpit in (this example)[https://puu.sh/xazIF/d74f501f3a.png] could be named `Dummy EquiHallAdv:P A D:Forward B:Up`.

#### Argument: Anchor Point
Sometimes you want to put a mount point somewhere you really don't want a physical block.  The anchor point argument lets you translate the actual mount point relative to the block it's defined in.  It's written as `A:[XOffset]:[YOffset]:[ZOffset]` where all the offsets are in grid space.  Note: This is mainly used internally by the design tool's delegation feature.

#### Argument: Adjacency Rule
Although adjacency rules apply only to mount points and not to mount point blocks they still get specified in the block.  The adjacency rule argument takes the form `AR:[Rule]`, where `[Rule]` is one of `Any`, `ExcludeSelfMount`, `ExcludeSelfPrefab`, which disallow nothing, only the same mount, and only the same part respectively.

### Making Life Easier: Mount Point Delegation
Mount point delegation is a feature exclusive to the design tools that occurs when you `/export` a part.  It allows you to put temporary blocks onto your station part and define the mount points with these.  These blocks aren't included in the actual station part and are only visible to whoever exported it.  Delegated mount points start with `Dummy del` instead of `Dummy`.

Additionally, in most cases, it's possible for the design tool to infer the mount direction.  When the temporary block is only connected to one other block the mount direction is understood to be the direction such that when connected the opposing block will be where the temporary block is.  For example, in (this example)[https://puu.sh/xaAob/be25e3494a.png], the cockpit is only attached to an armor block behind it.  That armor block then becomes the actual mount point block, and the mount direction is understood to be from the armor block to the cockpit.


## Reserved Spaces
Sometimes you want to tell the station generators to not put anything in an area.  For example you wouldn't want your hanger door blocked by a hallway.  To do this you can specify reserved spaces.  Similar to mount points reserved spaces are defined in a block's `Name` or `CustomName` and can also be delegated.  The name then takes the format `ReservedSpace arguments...` or `ReservedSpace del arguments...` for the non-delegated and delegated versions respectively.

### Argument: Extents
The extents of the reserved space define how big the space is.  The negative extent is defined as `NE:negX:negY:negZ` and the positive extent is defined as `PE:posX:posY:posZ`.  The bounding volume of the space is then from `block.LocalMatrix * -negativeExtent` to `block.LocalMatrix * positiveExtent`.  These extents are in blocks, not meters.

### Argument: Shared
The shared argument tells the part manager that this reserved space can be shared with other reserved spaces.  For instance a good place for the shared argument is when the reserved space is for ships flying into the station.  A bad place for it is somewhere that would break a rotor/piston assembly.  To specify a reserved space as shared just add the argument `shared` or `share` to the name.  For example, `ReservedSpace NE:1:2:3 PE:4:5:6 shared`.

### Argument: Optional
Optional reserved spaces are just considered as discouraged, and the part manager avoids them when possible.  Useful for things like windows where's it's nice to not have part of the station in front of the window, but not absolutely necessary.  To specify a reserved space as shared just add the argument `optional` or `opt`.

### Making Life Easier: Sensor Block Integration
Sometimes it's really hard to figure out the exact number for the negative and positive extents of a reserved space.  When this is the case (always really) you can just use a sensor block to visually see the area.  When the design tool `/export` is used on a grid and it finds a reserved space defined on a sensor block without a negative or positive extent it simply uses the sensor range of the field itself.

### Making Life Easier: Automatic Reserved Space for Subgrids
When you have another grid attached to your station with a rotor or a piston the design tool `/export` will automatically create a reserved space that encloses the _current_ position of the subgrid.

# Sideload Tool
When you want immediate feedback on a station part you've been working on you can load it from the active session without restarting Space Engineers or copying files around.  After `/export`ing your station part you can use the command `/sideload [part name]` to load the part in to the part manager.