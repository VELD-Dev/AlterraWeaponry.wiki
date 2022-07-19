WAIT ! This does not really contain what you may be searching for, this partially contain the mod doc and info, but it also mainly contain MY OWN docs for modding, so custom docs for SMLHelper and/or QModManager, because there's no good doc...

# CraftTree human readable important data

### CraftTree.Type - ENUM
* None
* Fabricator
* Constructor
* Workbench
* Unused1
* Unused2
* SeamothUpgrade
* MapRoom
* Centrifuge *what's that ?*
* CyclopsFabricator
* Rocket
* SeaTruckFabricator
* PrecursorPartOrgans
* PrecursorPartTissue
* PrecursorPartSkeleton

### CraftTree.id - STRING
```cs
{ get; private set; }
```

###CraftTree.nodes - CraftNode
```cs
{ get; private set; }
```

## PATHS

The ROOT doesn't need to be included in paths like these, just put the node where you want to put it if there's one, be careful it can vary with the `CraftTree.Type`
```cs
public override CraftTree.Type FabricatorType => CraftTree.Type.SeamothUpgrades;
public override string[] StepsToFabricatorTab => new string[] { "SeaTruckUpgrade" };
```

### Fabricator paths
I recommend to use this for upgrades, modules and all that instead of `CraftTree.Type.SeamothUpgrades` because it just use it directly instead of using redirections all that.
- Root
  - Resources
    - BasicResources
    - AdvancedResources
    - Electronics
  - Survival
    - Water
    - CookedFood
    - CuredFood
  - Personal
    - Equipment
    - Tools
  - Machines
  - Upgrades
    - ExosuitUpgrades
    - SeatruckUpgrades

### Constructor paths
(If you don't know, Constructor is the vehicle bay where you build vehicles)
- Root
  - Vehicles
  - Modules

### Workbench paths
There's no sub-folders into workbench, but it's possible to create some. I think.
- Root

### SeamothUpgrades paths
(kinda fun, it's seamothupgrades but it doesn't have seamoth upgrades)
- Root
  - ExosuitModules
  - SeaTruckUpgrades *(for some reasons there's a caps here)*

### MapRoom paths
Same here, there's no sub-folders.
- Root

### Centrifuge
I still don't know what it is, however it contains items "Placeholder1" and "Placeholder2".
- Root

### CyclopsFabricator
No sub-folders, once again.
- Root

### SeaTruckFabricator
**Redirects to `Fabricator`, just use Fabricator instead.**

### PrecursorPart
it would be insane a mod that allow you to custom Al-An [MAKE YOUR OWN AL-AN OMG]
- Root

# PDAEncyclopedia.EntryData

### Kind
* Encyclopedia - This is the basic category, a normal encyclopedia entry as when you scan or stuff.
* Journal - This is like when you pick up PDAs on the ground etc...
* TimeCapsule - Well.. It's in the name, all the data from a time capsule: a screenshot and a text.

## new EntryData()
Example: ```cs
new PDAEncyclopedia.EntryData()
{
  key = "test",
  nodes = new string[] { "test1", "subtest1" },
  path = "test",
  audio = new FMODAsset(),
  kind = PDAEncyclopedia.EntryData.Kind.Encyclopedia,
  popup = Sprite,
  image = Texture2D,
  hidden = false,
  unlocked = false,
}
```

### key
```cs
string
```
UNKNOWN

### nodes
```cs
string[]
```
It might be the path ?

### path
```cs
string
```
Or this might be the path ?

### audio
```cs
FMODAsset
```
The audio is the audio shown in, for example, journals/crewlogs.

### kind
```cs
IEnumerable
```
Read **[up here](https://github.com/VELD-Dev/AlterraWeaponry/wiki/Documentation#kind)**.

### popup
```cs
Sprite
```
The popup is the little notification that pop when you unlock blueprints and all that, get PDA data, have a new PDA Encyclopedia entry...

### image
```cs
Texture2D
```
The image is the thing shown at the top of a page of some Encyclopedia entries, as creatures, some technologies, etc...

### hidden
```cs
bool
```
Not sure of what it is, it may be "is the thing hidden even unlocked ?"

### unlocked
```cs
bool
```
This might be wether it is defaultly unlocked or not, if not sure, do not set it in your object.

## PATHS

### nodes
* Research - MORE RESEARCH ON SUBFOLDERS NEEDED!
* Survival - MORE RESEARCH ON SUBFOLDERS NEEDED!