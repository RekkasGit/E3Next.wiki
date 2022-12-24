There's 3 primary attributes to deal with.


When E3 Starts up, to get your method to Initialize you can use the [SubSystemInit] attribute. 
```csharp
[SubSystemInit]
public static void Init()
{
    code goes here
}
```
To create a method that is called for a certain class or class grouping you can use the [ClassInvoke] attribute. 

```csharp
[ClassInvoke(Data.Class.Tank)] 
public static void Function_Name()
{
    code goes here
}
```

All the current Data.Class.X values and their definition:
```
Tank = Warrior | Paladin | Shadowknight,
Priest = Cleric | Druid | Shaman,
Caster = Wizard | Magician | Enchanter | Necromancer,
Melee = Beastlord | Berserker | Bard | Rogue | Ranger | Monk,
PureMelee = Warrior | Rogue | Berserker,
All = Tank | Priest | Caster | Melee,
PetClass = Shadowknight | Druid | Necromancer | Magician | Enchanter | Beastlord | Shaman,
HealHybrid = Paladin | Ranger | Beastlord,
FeignDeathClass = Necromancer | Shadowknight | Monk,
ManaUsers = Caster | Priest | HealHybrid | Shadowknight,
Ranged = Caster | Ranger
```
You can also specify a specific class like `[ClassInvoke(Data.Class.Bard)] <br/>
**NOTE** you cannot specify order of this attribute. If you wish to specify order, use the AdvSettingsInvoke attribute. 

If you want a method that must be specified in the advanced settings.ini and is used in the primary loop, the [AdvSettingsInvoke] attribute would be used.

```csharp
[AdvSettingInvoke]
public static void Function_Name()
{
    code goes here
}
```
Once you've modified the source, build the solution and deploy the newly compiled dll and exe files to your MQ\Mono\Macros\e3 directory.