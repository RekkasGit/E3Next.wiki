# Magician
## Pet Weapons
### On Demand
### Note: Pets are also equipped with armor and focus items
* `/t mage armpet` will give default (fire/water) weapons
* `/t mage armpet primary|secondary` will give the specified weapons, armor, and focus items - valid values are 
  * Fire = Summoned: Fist of Flame
  * Water = Summoned: Orb of Chilling Water
  * Shield = Summoned: Buckler of Draining Defense
  * Taunt = Summoned: Short Sword of Warding
  * Slow = Summoned: Mace of Temporal Distortion
  * Malo = Summoned: Spear of Maliciousness
  * Dispel = Summoned: Wand of Dismissal
  * Snare = Summoned: Tendon Carver

* `/g armpet` with the same parameters
### Configured
* The following commands will give configured weapons, as well as armor and focus items
  * `/g armpets`
  * `/t mage armpets`

  * Sample ini configuration - **note: The pet owner name is what goes in the ini**
   ```[Magician]
     Auto-Pet Weapons (On/Off)=On
     Pet Weapons=Rocky/Fire|Fire
     Pet Weapons=Rubble/Fire|Fire
     Pet Weapons=Fodder/Malo|Slow
     Pet Weapons=Chase/Malo|Slow
     Pet Weapons=Silris/Malo|Slow
