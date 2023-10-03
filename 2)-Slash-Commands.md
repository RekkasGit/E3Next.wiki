### A list of helpful commands to help you on your e3 journey -



# NOTE #

Optional params are denoted by square brackets thusly [optionalParam]

```diff
- NOTE:All multi word params must be enclosed by a double quote
- Example: /assistme "/only|DRU ENC"
```
***

/assistme
/backoff
/followme
/followoff
/chaseme

all support the /all parameter, to broadcast to outside your group.

# Class Specific Commands #
## Bard ##
* /playmelody `MelodyName` - plays the given melody
  * example: /playmelody base - plays the melody named `base`
  * example: /playmelody stop - stops playing any melody

NOTE this is currently a bard only command, so from your tank/other toons do 
```csharp
/bct bard01 //playmelody stop

or
/dex bard01 /playmelody stop

Note you can use a "force" parameter to bypass melody ifs. 

/playmelody travel force

```
# Combat Commands #
* /assistme - tells your characters to assist on your current target - cast spells, use abilities, etc. use /all flag for out of group.

* /assistme /ignoreme - tells your characters to assist your current target, ignore your driver.

* /assisttype - change assisttype to whatever is specified, until e3 is reloaded or restarted
  * examples - melee, autofire and ranged are the only valid options currently
    * /assisttype Shenbzr melee - changes Shenbzr to melee assist
    * /assisttype Shenrng autofire - changes Shenrng to autofire assist
    * /assisttype ranged - changes assisttype to ranged for the character run from 
* /backoff - tells all your characters to stop assisting. use /all flag for out of group.
* /buffme - tells your bot network to buff you.
* /buffit - tells your bot network to buff target.
* /dot, /dotson - tells your characters to cast their configured dots on your target
* /dotsoff - tells your characters to stop dotting
* /debuff, /debuffson - tells your characters to cast their configured debuffs on your target
* /debuffsoff - tells your characters to stop debuffing
* /pbaeon - tells your characters to cast their configured PBAE spells
* /pbaeoff - tells your characters to stop doing PBAE spells
* /nowcast - Tells a toon to cast a spell, possibly at a target, NOW!
  * examples
     * /nowcast person "spell name" ${Target.ID}
     * /nowcast me "spell name" ${Target.ID}
     * /nowcast rockn "spell name" ${Target.ID}
     * /nowcast all "spell name"
     * /nowcast clerah "Turn Undead/Ifs|IsUndead" ${Target.ID}  //works with anything an ini can do!
* /scatter - moves toons in a random direction from yours, 10 units by default. 
* /offassiston - tells your characters to cast spells in the `Off Assist Spells` section in their character ini on all current targets (default is on)
* /offassistoff - tells your characters to stop casting `Off Assist Spells`
* /offassistignore - Ignore SpawnID's from having off assist debuff/dots from landing on the target. Cleared after combat.
* /cleartargets - tells your characters to kill all aggressive targets within 60 units
  * `/cleartargets noface` will stop the /face fast command issued every time an assist call is made
  * `/cleartargets stick` will issue a stick command based on your Character MeleeStickPoint and MeleeDistance ini settings
* /rezit - uses any available rez abilities/items to  rez your current target or tells
  * examples
     * /rezit (will try to rez your current target on the toon the command was issued from)
     * /rezit toonname (will send a message to have the specified toon try to rez your current target)
* /aerez - Will try and rez everyone around you.
* /grez - Will try and rez all group members around you.
* /rrez - Will try and rez all raid members around you.
* /swarmpets - uses the following swarm pet spells
  * Pets
```
    "Servant of Ro","Host of the Elements",
         "Swarm of Decay","Rise of Bones","Graverobber's Icon","Soulwhisper","Deathwhisper",
         "Wake the Dead","Spirit Call", "Shattered Gnoll Slayer", "Call of Xuzl","Song of Stone",
         "Tarnished Skeleton Key","Celestial Hammer","Graverobber's Icon","Battered Smuggler's Barrel",
         "Phantasmal Opponent","Projection of Piety","Spirits of Nature", "Nature's Guardian"
```
* /epicburns - uses the following anguish BP clicks and epic weapon clicks
  * Anguish BP's
    * Bladewhisper Chain Vest of Journeys
    * Farseeker's Plate Chestguard of Harmony
    * Wrathbringer's Chain Chestguard of the Vindicator
    * Savagesoul Jerkin of the Wilds
    * Glyphwielder's Tunic of the Summoner
    * Whispering Tunic of Shadows
    * Ritualchanter's Tunic of the Ancestors
  * Epic Clicks
    * Prismatic Dragon Blade
    * Blade of Vesagran
    * Raging Taelosian Alloy Axe
    * Vengeful Taelosian Blood Axe
    * Staff of Living Brambles
    * Staff of Everliving Brambles
    * Fistwraps of Celestial Discipline
    * Transcended Fistwraps of Immortality
    * Redemption
    * Nightbane, Sword of the Valiant
    * Heartwood Blade
    * Heartwood Infused Bow
    * Aurora, the Heartwood Blade
    * Aurora, the Heartwood Bow
    * Fatestealer
    * Nightshade, Blade of Entropy
    * Innoruuk's Voice
    * Innoruuk's Dark Blessing
    * Crafted Talisman of Fates
    * Blessed Spiritstaff of the Heyokah
    * Staff of Prismatic Power
    * Staff of Phenomenal Power
    * Soulwhisper
    * Deathwhisper
* /quickburns - uses all burns defined in the `Quick Burns` section in your character ini
* /longburns - uses all burns defined in the `Long Burns` section in your character ini
* /fullburns - uses all burns defined in the `Full Burns` section in your character ini
* NOTE for burns only/not also work. also timeout for if you want burns to turn off after a certain time.
   ```csharp
    /quickburns timeout=60 /only|yona
  ```

# Other Commands #
* /clickit - click the nearest door
* /followme - have your toons follow you with afollow
  *  /followoff to stop afollow
* /chaseme - have your toons follow you with mq2nav, min/max distance and nav stop distance set in general settings
  * /chaseme off to stop chasing
* /anchoron 
  * With yourself targeted or NO target - will anchor to your current XYZ location
  * With another spawn targeted, will set anchor to that spawn ID
  * /anchoroff - tell your group to stop anchoring 
* /wiki [Laz] - launches this wiki page. launches the Lazarus server wiki if the `Laz` parameter is used
* /baz - launches the Lazarus server's bazaar page. 
* /dropinvis - drops invisibility spells on all characters in your group
* /droplev- drops levitate spells on all characters in your group

* /pizza - ??
* /yes - tells all your characters to click yes on any open dialog window
* /no - tells all your characters to click no on any open dialog window
* /reportaa - flexes all your characters' aa totals to your guildmates
* /bark "phrase" - tells all your characters to target your current target and say "phrase" to it
  * example: /bark crushbone - tells all your characters to tell valium to port them to crushbone
* /evac - tells your druid or wizard to evac (coward)
* /e3p - toggles e3 execution
  * examples
    * /e3p - toggles e3 execution
    * /e3p on - turns e3 on
    * /e3p off - turns e3 off
* /savegroup - saves your current group configuration to the `Saved Groups` file
  * example: /savegroup Main - saves your current group with the name `Main`
* /group GroupName - disbands your current group and raid, and recalls the group named `GroupName`
* /queuecast - queues up a spell to be cast
  * examples
    * /queuecast soandso "Spell Name" ${Me.ID} - tells `soandso` to cast `Spell Name` on you
    * /queuecast me "Spell Name" ${Target.ID} - casts `Spell Name` on your target
    * /queuecast all "Spell Name" - tells everyone to cast `Spell Name`
* /dropbuff BuffName - drops `BuffName` on all your characters
* /blockbuff BuffName - adds `BuffName` to the blocked buff list on all your toons - NOT the same as the everquest client spell block list
* /giveme - gives a specified quantity of an item to you or another toon
  * examples
    * /giveme toon1 item n toon2 - tells `toon1` to give `n` `item`s to toon2 
    * /giveme toon1 item - tells `toon1` to give all (stackable) `item`s to me
    * /giveme toon1 dc/diamond coin/diamond coins - tells `toon1` to give all dc to me
    * /giveme toon1 pp/plat/platinum n - tells `toon1` to give `n` plat to me
    * /giveme toon1 pp/plat/platinum - tells `toon1` to give all plat to me
* /destroynorent - destroys the item on your cursor if it is a NO RENT item
* /fds SlotName - links all your grouped characters' items in `SlotName` in group chat
  * valid slots: charm, leftear, head, face, rightear, neck, shoulder, arms, back, leftwrist, rightwrist, ranged, hands, mainhand, offhand, leftfinger, rightfinger, chest, legs, feet, waist, powersource, ammo, fingers, wrists, ears
* /fic, /finditem ItemName - finds instances of `ItemName` on all your characters
* /getfrombank ItemName [n] - retrieves `ItemName` from your bank. specify optional param `n` to retreive `n` of the item
* /getfrominv - the same as getfrombank, but pulls the item from your inventory
* /upgrade SlotName ItemName - unequips your old item from `SlotName`, removes augs, puts the augs in `ItemName` and equips it
  * valid slots: charm, leftear, head, face, rightear, neck, shoulder, arms, back, leftwrist, rightwrist, ranged, hands, mainhand, offhand, leftfinger, rightfinger, chest, legs, feet, waist, powersource, ammo
  * NOTE: this is dependant on having enough Perfected Augmentation Distillers in your inventory to de-aug your old item
* /looton [toon] (force)- turns autolooting on 
  * examples
    * /looton - turns autolooting on for you
    * /looton toon - turns autolooting on for `toon`
    * /looton toon force - turns on autlooting for `toon` and forces a full reset
* /lootoff [toon] - turns autolooting off
  * examples
    * /lootoff - turns autolooting off for you
    * /lootoff toon - turns autolooting off for `toon`
* /lootkeep - adds current item on cursor to loot settings.ini marked as Keep and auto-inventories the item
* /lootsell - adds current item on cursor to loot settings.ini marked as Sell and auto-inventories the item
* /lootskip - adds current item on cursor to loot settings.ini marked as Skip, leaves item on cursor
* /autosell - Sell items to the currently targeted vendor that are marked as sell in your loot settings. 

* /autostack - stacks stackable items in your bank

* /wipe - temporarily turns off auto rez - turns back on automatically the next time you zone
  * only has any affect if you have auto rez turned on
* /autorezon - turns auto rez back on
  * only has any affect if you have auto rez turned on
* /gathercorpses - summons all corpses within 100 units to you, and sends out a chat event for others to grant you permission to drag their corpse
* /coth
  * /coth <charactername> - will summon that character to you if they're in your group and you have a LDON aug or the COTH spell/AA
  * /coth group - will cycle through all members of your group and summon them if they're more than 50 units away or not in LOS.  Does not currently implement the mage group coth ability in any capacity.
* /e3varset key value - Sets an in memory variable that you can access via [Ifs] statements in your character ini file.
* /e3varclear key/all - Clears an in memory variable, use "all" to empty collection
* /e3varlist - List all in memory variables.
* /e3treport - This allows you to see what timers and charges are left on items you setup to report in Characters [Report] INI Section.

# Generic Command Parameters #
* The following commands support the usage of /only and /not
  * /assistme
  * /backoff
  * all burn commands
  * /chaseme
  * /followme 
  * /cleartargets
  * /anchoron
  * /anchoroff
  * Example usage:
    * /followme /only|Soandso
    * /assistme /not|MNK
    * /quickburns /not|Healers /exclude|Uberhealer1

# E3Chat Chat Commands #
 *EQBC USERS - Double Slash(//) is no longer the proper syntax. Use Only a single slash(/) now*
* `/e3bc Hi there!` -  broadcast "Hi There!" to all not including yourself.
     * Was EQBC: `/bc` 
* `/e3bc /command` - broadcast command to all not including yourself, they will then intern run command.
    * Was EQBC: `/bca` 
* `/e3bct *CharacterName* Hi there` - Broadcast "Hi There" to an individual toon.
    * Was EQBC: `/bct` 
    * Was DNET: `/dt`  
* `/e3bct *CharacterName* /command` - Broadcast a command to an individual toon, who will then run the command.
    * Was EQBC: `/bct` 
    * Was DNET: `/dex`  
* `/e3bca` - broadcast to all but yourself. (left this way for compatibility reasons)
    * Was EQBC: `/bca` 
    * Was DNET: `/dge`  
* `/e3bcaa` - broadcast to all including yourself.
    * Was EQBC: `/bcaa` 
    * Was DNET: `/dgae`  
* `/e3bcg` - broadcast to group, excluding yourself
    * Was EQBC: `/bcg` 
    * Was DNET: `/dgge`  
* `/e3bcga` - broadcast to group, including yourself
    * Was EQBC: `/bcga` 
    * Was DNET: `/dgga`  
* `/e3bcgz` - broadcast to group, in zone only
    * Was EQBC: `/bcz` 
    * Was DNET: `/dgze`  
* `/e3bcgza` - broadcast to group, in zone only, including yourself
    * Was EQBC: `/bcza` 
    * Was DNET: `/dgza`  
* `/e3bcza` - broadcast to all in the zone only, including yourself
    * Was EQBC: `/bcza` 
    * Was DNET: `/dgza`

# System Commands #
* /mono e3 - Will start E3, and restart it if already running.
* /e3ui - opens up the External UI Window.
* /debug - turns on logging messages to the macroquest window
* /shutdown - stops all E3 processing threads
  * [**For Debug Only**] Can shutdown specific threads now; if you use these, you will have to restart E3 to get them back. 
    * /shutdown pubserver
    * /shutdown pubclient
    * /shutdown shareddata
    * /shutdown routerserver
* /e3reload - reloads character settings, general settings, and advanced settings files
* /e3reload (template)
    You can now create templates/setups for different type of events. 
    example: /e3reload aoe. This will create (if they don't exist) and swap to
```
             <character>_Lazaraus_AOE.ini
             General Settings_AOE.ini
             Advanced Settings_AOE.ini
```
* /e3settings createdefault <br/>
    This will create a new file called "General Settings_default.ini" 
    This will have all new options for you to copy over to your current General settings.ini

