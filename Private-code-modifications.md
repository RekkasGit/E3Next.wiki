There's 3 primary methods to deal with.


This is called when e3 starts
```csharp
[SubSystemInit]
public static void Init()
{
    code goes here
}
```
To only call the function for a specific class or group of classes:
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
You can also specify a specific class like `[ClassInvoke(Data.Class.Bard)] `


And if you want to tie to the advanced settings, use this:
```csharp
[AdvSettingInvoke]
public static void Function_Name()
{
    code goes here
}
```
Once you've modified the source, build the solution and deploy the newly compiled dll and exe files to your MQ\Mono\Macros\e3 directory.