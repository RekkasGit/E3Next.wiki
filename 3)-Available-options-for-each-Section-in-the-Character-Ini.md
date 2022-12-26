A List of valid options for each section in your config. This is not really formatted, but wanted it pasted somewhere.  -


Heals
=====
- Ifs
- HealPct
- MinMana 
- CheckFor 
- BeforeSpell
- AfterSpell
- BeforeEvent
- AfterEvent
- Reagent

Nukes
=====
- Ifs
- Delay
- GiftOfMana
- NoAggro
- PctAggro
- CastIf
- BeforeSpell
- AfterSpell
- BeforeEvent
- AfterEvent
- Reagent

Dots/Debuffs
======
- Ifs
- MaxTries
- CheckFor
- CastIf
- BeforeSpell
- AfterSpell
- BeforeEvent
- AfterEvent
- Reagent

Abilities
======
- Ifs
- CastIf
- CheckFor
- PctAggro
- BeforeSpell
- AfterSpell
- BeforeEvent
- AfterEvent
- Reagent

Buffs
=====
- Ifs
- CheckFor
- BeforeSpell
- AfterSpell
- BeforeEvent
- AfterEvent
- Reagent

## Descriptions

### /Ifs 
Used to create custom conditions that must evaluate to TRUE in order to allow the Spell/Ability to fire
```
Self Buff=Ancient: Allure of Extinction/Ifs|NotInSafeZone

[Ifs]
NotInSafeZone=!${Select[${Zone.ShortName},poknowledge,nexus,guildhall,freeporttemple]}
```

### /CheckFor 
DO NOT use the spell/ability if the specified spell is on the target 

In the example below, the toon will NOT cast Zan Fi's Whistle if Infusion of Thunder is on.
```
Combat Buff=Zan Fi's Whistle/CheckFor|Infusion of Thunder

Main=Scent of Terris/CheckFor|Scent of Terris
```

### /BeforeSpell/AfterSpell 
Cast the specified spell before/after the listed spell
```
Debuff on Command=Turgur's Swarm/NoInterrupt/BeforeSpell|Languid Bite

Bot Buff=Group Pact of the Wolf/Botname/AfterSpell|Group Shrink
```

### /BeforeEvent/AfterEvent 
Do the specified event before or after the listed spell/ability. WILL NOT WORK with e3 specific events like /dotson, /backoff, etc. 
```
Combat Buff=Divine Intervention/BeforeEvent|WellBye

Self Buff=War Bear Saddle/AfterEvent|Dismount

[Events]
WellBye=/wave
Dismount=/dismount
```

### /Reagent 
Specify the reagent to check for
```
Main=Heartslit/Reagent|CLASS 3 Wood Silver Tip Arrow
```
### /MaxTries 
Specify the maximum number of tries before moving on to the next spell/ability
```
Debuff on Command=Glacier BreathMaxTries|3
```
### /NoAggro 
Don't use the ability/spell if you are the mob's target
```
Main=Destroy Undead/noAggro
```
### /PctAggro 
Use this spell/ability if you are above the specified threat 

In the example below, use Baffling Strike (Berzerker threat drop) only if you get above 80% relative threat
```
Ability=Baffling Strike/PctAggro|80
```
### /CastIf 
Only use the spell/ability if the specified buff is found on the target
```
Main=Molten Orb/CastIf|Malosinia
```
### /HealPct 
Use the heal if the target is below the specified HealPct.
```
Pet Heal=Healing of Mikkily/HealPct|65
```


