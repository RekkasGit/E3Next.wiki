
# Definitions
|Command  |Box <br> Types |Parameter <br>Support  |Description |
|:--------|:----------------:|:---------------------:|:-----------|
|BOX TYPE EXAMPLES| *Self* <br> *Group* <br> *Me* <br> *CHAR1* || These Box Types defines what bots/characters are affected when command is triggered: <br><br> &nbsp; - **Self**: When running this command the character running it is consider the source/target. <br> &nbsp; - **Group**: When running this command all the characters in the group are considered source/target. Parameters can be leveraged to expand or limit. <br>  &nbsp; - **Me**: When command cannot auto detect self and you want yourself as target/source. <br>  &nbsp; - **CHAR1** When you want your command to run at or as a certain target/source. |
|PARAM EXAMPLES| |/all<br>/ignoreme<br>/not\|<br>/only\| | This allows for alteration, to box type calls. Providing Global examples of parameters for slash commands. <br><br>**Example:**<br>`/backoff /all`<br> _Overrides Group Calls_ and Tells all bots even those not in group to backoff. Good if you are running more then 6 characters(Raid).<br>`/assistme /ignoreme`<br> Tell all other characters to attack target except me(Driver)<br>`/backoff "/not\|MNK BRD"`<br> Tells all characters to back off, except Monk and Bard. <br>`/assistme /only\|PAL` <br>Tells just the PAL (in your 6 man group) to Attack target <br>`/assistme /all /only\|PAL` <br>Tells the Paladin outside your 6 man group but in your bot network to attack the target. <br><br> - ***NOTE**: All multi word params must be enclosed by a double quote*|

# Combat Based Commands
|Command  |Box <br> Types |Parameter <br>Support  |Description |
|:--------|:----------------:|:---------------------:|:-----------|
| `/assistme` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| |Tells your characters to assist on your current target - cast spells, use abilities, etc. use /all flag for out of group|
| `/assisttype` | *Self* <br> *CHAR1* | melee<br> autofire<br> ranged<br>off | Change `assisttype=`(in ini) to whatever is specified, until e3 is reloaded or restarted. `off` disables assist attacking. <br><br>**Example:**<br> `/assisttype Shenbzr melee` - changes Shenbzr to melee assist <br> `/e3bct toon01 /assisttype off` - turns assist attacking off for toon01 |
| `/cleartargets` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Tells your characters to kill all aggressive targets within 60 units<br> Six optional parameters: `noface`, `stick`, `off`, `usemytarget`, `FindLowestHPTarget` and `FindHighestHPTarget` <br><br>**Example:**<br>`/cleartargets noface` <br>will stop the /face fast command issued every time an assist call is made <br> `/cleartargets stick`<br> Will issue a stick command based on your Character MeleeStickPoint and MeleeDistance ini settings<br>`/cleartargets off`<br> will cancel the current cleartargets command<br>`/cleartargets usemytarget`<br> will use current target to start the clear targets<br>`/cleartargets FindLowestHPTarget`<br> clear xtarget lowest hp target added and somewhat tested.<br>Note this uses xtargets and all the bugs that come with it.<br>`/cleartargets FindHighestHPTarget`<br> clear xtarget highest hp target added and somewhat tested.<br>Note this uses xtargets and all the bugs that come with it. |
| `/backoff` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| |Tells your characters to stop assisting. use /all flag for out of group|
| `/buffme` | *Self* | MinDuration\|# |  Tells your bot network to buff you. This is based on what you setup in `group buff=` in your ini's. Optional `MinDuration\|#` only rebuffs if the buff has the specified duration or less remaining. <br><br>**Example:**<br>`/buffme MinDuration\|6` |  
| `/buffit` | *Self* | | Tells your bot network to buff what you have targeted. This is based on what you setup in `group buff=` in your ini's |
| `/dot`<br> `/dotson` <br> `/dotsoff` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Tells your characters to cast their configured dots on your target. <br><br> `/dot` is treated as toggle. <br> `/dotson`, `/dotsoff` are static set of on or off |
| `/debuff`<br> `/debuffson` <br> `/debuffoff` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Tells your characters to cast their configured debuff on your target. <br><br> `/debuff` is treated as toggle. <br> `/debuffon`, `/debuffoff` are static set of on or off |
| `/pbaeon` <br> `/pbaeoff` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Tells your characters to cast their configured pbae on your target. <br><br> `/pbaeon`, `/pbaeoff` are static set of on or off. `/pbaeoff` is group-limited by default like `/pbaeon`. |
| `/nowcast` | *me* <br> *all* <br> *CHAR1* | | Tells yourself or character to cast a spell, possibly at a target, NOW! <br> Slash events such as `Ifs`, `AfterSpell`, `BeforeEvents` can be leverage with this command. <br>- **Note:** Make sure to put spell in double quotes.  <br><br>`/nowcast` *CHAR1* "spell name" \$\{Target.ID\} <br><br> **Example:** <br> `/nowcast` **me** "spell name" \$\{Target.ID\} <br> You(Driver) cast the spell on Target <br> `/nowcast` **all** "spell name" \$\{Target.ID\} <br> Everyone in your bot Network cast specified spell at target <br> `/nowcast` CHAR1 "spell name" \$\{Target.ID\} <br> Tells character to cast specified spell <br> `/nowcast` Clerah "Turn Undead\/Ifs\|IsUndead\/AfterEvent\|Cheer" \$\{Target.ID\} <br> Tells Clerah character to cast specified spell on BOTNAME <br> `/nowcast` Clerah "Ethereal Remedy" \$\{Spawn[BOTNAME].ID\} <br> Leveraging If and AfterEvenets from ini |
| `/queuecast` | *me* <br> *all* <br> *CHAR1* | | Tells  yourself or character to queue up a spell to be cast. They will finish what they are currently casting first. <br>`/queuecast` *CHAR1* "spell name" \$\{Target.ID\} <br><br> **Example:** <br> `/queuecast` **me** "spell name" \$\{Target.ID\} <br> You(Driver) Queue up spell to cast on Target <br> `/queuecast` **all** "spell name" \$\{Target.ID\} <br> Everyone in your bot Network to queue up specified spell at target |
| `/e3offassiston` <br> `/e3offassistoff` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Tells your characters to cast spells in the `Off Assist Spells` in their ini on all current targets (default is on) |
| `/e3offassistignore` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| |  Ignore SpawnID's from having off assist debuff/dots from landing on the target. Cleared after combat. |
| `/e3burns` | *Group* | BurnName<br>timeout=#<br>/all<br>/ignoreme<br>/not\|<br>/only\| | Runs a custom burn group by name. <br><br>**Example:**<br>`/e3burns Epic`<br>`/e3burns Swarm`<br>`/e3burns "Test Whatever" timeout=30` |
| `/e3dispel` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Marks target for dispel behavior. Works similar to `/dotson`, but for configured dispel spells. |
| `/e3smarttaunt` | *Self* <br> *CHAR1* | on<br>off | Toggles smart taunt on or off. |
| `/e3resist-magic` <br> `/e3resist-disease` <br> `/e3resist-poison` <br> `/e3resist-cold` <br> `/e3resist-fire` <br> `/e3resist-corrupt` | *Self* | immune<br>clear | Marks the current mob name for resist handling by resist type. `immune` marks the mob as fully immune. `clear` removes the saved resist entry. |
| `/e3resetcounters` | *Self* | | Resets resist counters. |
| `/e3asssistdistance` | *Self* | 1-100<br>max | Sets local assist distance. Note the command spelling has three `s` characters in `asssist`. |
| `/rezit` | *Self* <br> *CHAR1* | |  Uses rez `Rez Spells=` in INI to rez your current target. <br><br> **Examples:** `/rezit CHAR1` Tells CHAR1 to Rez your target with it defined rez spell. |
| `/aerez` <br> `/grez` <br> `/rrez` | *Self* | | These are all forms of Area Check Rez. Will leverage what is defined in `Rez Spells=`. These are run from the character resurrecting in order to sent the command to another character `/e3bct` command will need to be leverage. <br><br> `/aerez` - Will try and rez everyone around you. <br> `/grez` - Will try and rez all group members around you <br> `/rrez` Will try and rez all raid members around you.|
| `/wipe` | *group* | | Temporarily turns off auto rez - turns back on automatically the next time you zone |
| `/gathercorpse` | *Self* | | Summons all corpses within 100 units to you, and sends out a chat event for others to grant you permission to drag their corpse |
| `/swarmpets` | *Group* | | **Uses the following swarm pet spells:** <br> *"Servant of Ro","Host of the Elements","Swarm of Decay","Rise of Bones","Graverobber's Icon","Soulwhisper","Deathwhisper","Wake the Dead","Spirit Call", "Shattered Gnoll Slayer", "Call of Xuzl","Song of Stone","Tarnished Skeleton Key","Celestial Hammer","Graverobber's Icon","Battered Smuggler's Barrel","Phantasmal Opponent","Projection of Piety","Spirits of Nature", "Nature's Guardian"* <br><br> ***Note:** At this time PARAM do not work for this command. Will only send the command to characters in group.* |
| `/epicburns` | *Group* | | **Uses the following anguish BP clicks and epic weapon clicks:** <br> + **Anguish BP's** <br> *"Bladewhisper Chain Vest of Journeys", "Farseeker's Plate Chestguard of Harmony", "Wrathbringer's Chain Chestguard of the Vindicator", "Savagesoul Jerkin of the Wilds", "Glyphwielder's Tunic of the Summoner", "Whispering Tunic of Shadows", "Ritualchanter's Tunic of the Ancestors"* <br> + **Epic Clicks** <br> *"Prismatic Dragon Blade", "Blade of Vesagran", "Raging Taelosian Alloy Axe", "Vengeful Taelosian Blood Axe", "Staff of Living Brambles", "Staff of Everliving Brambles", "Fistwraps of Celestial Discipline", "Transcended Fistwraps of Immortality", "Redemption", "Nightbane, Sword of the Valiant", "Heartwood Blade", "Heartwood Infused Bow", "Aurora, the Heartwood Blade", "Aurora, the Heartwood Bow", "Fatestealer". "Nightshade, Blade of Entropy". "Innoruuk's Voice", "Innoruuk's Dark Blessing", "Crafted Talisman of Fates", "Blessed Spiritstaff of the Heyokah", "Staff of Prismatic Power", "Staff of Phenomenal Power", "Soulwhisper", "Deathwhisper"* |
| `/quickburns` <br> `/longburns` <br> `/fullburns` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | **These are all forms of burns capable:** <br> `/quickburns` - uses all burns defined in the `Quick Burns=` in your character ini <br> `/longburns` - uses all burns defined in the `Long Burns=` in your character ini <br> `/fullburns` uses all burns defined in the `Full Burns=` in your character ini <br><br> Additional Option: `timeout=seconds` <br><br> **Example:** <br> `/quickburns timeout=60 /only\|yona` <br> if you want burns to turn off after a certain time. |

# Movement Based Commands
|Command  |Box <br> Types |Parameter <br>Support  |Description |
|:--------|:----------------:|:---------------------:|:-----------|
| `/mtm` <br> `/mtm stop` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Move to Me(MtM); tells all characters in your group to come to you. `/mtm stop` stops the active MTM command. |
| `/scatter` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| |  Moves Characters in a random direction from yours, 10 units by default. |
| `/clickit` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| |  Click the nearest Door/Teleport Device |
| `/followme` <br> `/followoff` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Statically sets your characters to follow or stop following based on `afollow`. Optional distance can be supplied with `/followme #`. |
| `/chaseme` <br> `/chaseme off` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Statically sets your characters to chase or stop chasing based on with mq2nav(navmesh). <br> min/max distance and nav stop distance set in `general settings.ini` |
| `/anchoron` <br> `/anchoroff` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | With yourself targeted or NO target - will anchor to your current XYZ location, With another spawn targeted, will set anchor to that spawn ID |
| `/evac` | *Group* | /all<br> | Tells your druid or wizard to evac (coward). Leverage `/all` if outside your group |
| `/bark` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Tells all your characters to target your current target and say "phrase" to it. <br> ***WARNING**: Will not uninvis or unhide your character!* <br><br> **Example:** <br> `/bark hail /all` tells all your bots to hail your current(driver's) target <br> Great for flagging or chat based teleport |
| `/dropinvis` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Drops invisibility spells on all characters in your group |
| `/droplev` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | Drops levitate spells on all characters in your group |
| `/e3follow` <br> `/e3follow replay` <br> `/e3follow nonav` | *Group* | replay<br>nonav | Experimental E3N follow system. `/followme` and `/chaseme` are still the normal recommended commands unless you are testing this. `replay` attempts to replay your movement path. `nonav` disables stuck nav behavior. |
| `/e3movement pause` <br> `/e3movement resume` | *Group* | | Pauses or resumes E3-controlled movement. |
| `/coth` | *Self* | | Will summon your target to you if they're in your group and you have a LDON aug or the COTH spell/AA <br><br> **Example:** <br>`/coth group` <br>will cycle through all members of your group and summon them if they're more than 50 units away or not in LOS. Does not currently implement the mage group coth ability in any capacity |

# Class Based Commands
|Command  |Box <br> Types |Parameter <br>Support  |Description |
|:--------|:----------------:|:---------------------:|:-----------|
| `/playmelody` | **BARD** | | **Example**<br> `/playmelody` *Base* <br> Plays the song that matches in your ini; define by `MelodyIf=Base`. Plays the Melody named Base. <br> `/playmelody` stop <br> Stops playing Melody <br> `/e3bct bard01 /playmelody stop` <br> Directly tells the bard in your group to stop playing any melody | 
| `/e3bard-automez (on/off)` | **BARD** | | **Example**<br> `/e3bct bard01 /e3bard-automez on` <br> Sends e3bc to your bard to toggle Auto-Mez on. <br> `/e3bct bard01 /e3bard-automez off` <br>Sends e3bc to your bard to toggle Auto-Mez off. <br> `/e3bct bard01 /e3bard-automez` <br>Sends e3bc to your bard to toggle Auto-Mez between on/off based on current setting. | 
| `/charmon`| **ENCHANTER** | | **Example** <br> `/e3bct enchanter01 /charmon ${Target.ID}` <br>Sends e3bc to your enchanceter to charm based on your setting defined in the `[Charm]` Section of your enchancters INI. |
| `/e3autocanni (on/off)`| **SHAMAN** | | **Example** <br> `/e3bct shaman01 /e3autocanni on` <br>Sends e3bc to your shaman to toggle Auto-Canni on. <br> `/e3bct shaman01 /e3autocanni off` <br>Sends e3bc to your shaman to toggle Auto-Canni off. <br> `/e3bct shaman01 /e3autocanni` <br>Sends e3bc to your shaman to toggle Auto-Canni between on/off based on current setting. |
| `/e3rogue-autohide` | **ROGUE** | on<br>off | Toggles rogue auto-hide behavior on or off. |

# Inventory/Loot Based Commands
|Command  |Box <br> Types |Parameter <br>Support |Description |
|:--------|:----------------:|:---------------------:|:-----------|
| `/giveme` | *Self* <br> *CHAR1* | |  Gives a specified quantity of an item to you or another toon<br><br> **Example:** <br>`/giveme` *char1* *"item"* *#* *char2*<br>Tells character1 to give #(qty) items to character2<br>`/giveme` *char1* *"item"* <br> Tells character1 to give all (stackable) items to me <br>  `/giveme` *char1 dc/diamond coin/diamond coins* <br> Tells character1 to give all dc to me<br>`/giveme` *char1 pp/plat/platinum* #<br>Tells character1 to give #(qty) plat to me<br>`/giveme` *char1 pp/plat/platinum* <br>Tells character1 to give all plat to me<br>`/e3bcg /giveme` *all* *"item"* *#* *char1*<br>Tells all bots in group to give #(qty) items to character1<br><br>*NOTE: if # is higher than what a toon has, it will treat the qty as a cap and give as many as it can up to that value.* |
| `/destroynorent` | *Self* || Destroys the item on your cursor if it is a NO RENT item |
| `/fds SlotName` <br> `/fds all` | *Group* | /all<br>/ignoreme<br>/not\|<br>/only\| | links all your grouped characters' items in SlotName in group chat. `/say` `/rsay` etc. for other text output. `/fds all` links all supported slots. <br> **valid slots:** <br> *charm, leftear, head, face, rightear, neck, shoulder, arms, back, leftwrist, rightwrist, ranged, hands, mainhand, offhand, leftfinger, rightfinger, chest, legs, feet, waist, powersource, ammo, fingers, wrists, ears* |
| `/fic` <br> `/finditem`| *Group* | /all<br>/ignoreme<br>/not\|<br>/only\|| Finds instances of ItemName on all your characters <br> `/finditem` *ItemName* <br><br> **Example:** <br> `/fic` Water <br> Asks your Group who has water and they will report back. |
| `/getfrombank` <br> `/getfrominv` | *Self* | | Retrieves Item from your bank/inventory. Specify optional param `#`  to retrieve quantity of the item<br> `/getfrombank` *ItemName [#]* <br><br> **Example:** <br> `/getfrombank`Jade 10 <br> Retrieves 10 jade from your bank |
| `/upgrade`| *Self* | | Unequips your old item from SlotName, removes augs, puts the augs in ItemName and equips it. <br> `/upgrade` *SlotName ItemName* <br><br>    *NOTE: this is dependent on having enough Perfected Augmentation Distillers in your inventory to de-aug your old item* <br>**valid slots**: <br> *charm, leftear, head, face, rightear, neck, shoulder, arms, back, leftwrist, rightwrist, ranged, hands, mainhand, offhand, leftfinger, rightfinger, chest, legs, feet, waist, powersource, ammo* |
| `/looton` <br> `/lootoff` | *Self* <br> *CHAR1* | | Statically turns autolooting on or off for you. Reseting E3 will default to what ever you have configured in you ini. <br><br> **Example:** <br> `/looton` ***char1*** <br>  turns autolooting on for character <br> `/looton` *char1 force* <br> turns on autlooting for character and forces a full reset |
| `/lootkeep` <br> `/lootsell` <br> `/lootskip` | *Self* | ItemName | Identifies how the item on your cursor or supplied ItemName should be treated. <br> `/lootkeep` - adds item to loot settings.ini marked as Keep and auto-inventories the item <br> `/lootsell` - adds item to loot settings.ini marked as Sell and auto-inventories the item <br> `/lootskip` - adds item to loot settings.ini marked as Skip, leaves item on cursor |
| `/autosell` | *Self* | | Sell items to the currently targeted vendor that are marked as sell in your loot settings. |
| `/autostack` | *Self* | | Stacks stackable items in your bank|
| `/restock` | *Self* | | Buys food and drink|
| `/e3loot-area` | *Group* | | Loots nearby corpses in an area. Release notes mark this as not fully tested. |
| `/e3lootall` | *Self* | | Loots all available items based on E3N loot logic. |
| `/e3inventoryfile_sync` | *Self* | | Writes inventory and bank data to a SQLite DB file under `config/e3 Macro Inis/`. |
| `/e3consume` | *Self* | ItemName | Clicks or consumes an item until it is gone. Can use an item on cursor if no item name is supplied. |
| `/e3restock` | *Group* | ItemName<br>/all<br>/ignoreme<br>/not\|<br>/only\| | Restocks food/water or a supplied item for the group. <br><br>**Example:**<br>`/e3restock emerald /only\|Healers` |
| `/e3sell` | *Self* | pack#<br>yes | Sells items to the targeted vendor. Can sell from a pack. Requires `yes` as the second param for pack selling confirmation. <br><br>**Example:**<br>`/e3sell pack1 yes` |
| `/e3autobank` | *Self* | | Replaces `/e3autostack`. Banks and stacks items. Can navigate to a targeted banker if bank is not open. |

# Chat Based Commands
|Command  |Box <br> Types |Parameter <br>Support  |Description |
|:--------|:----------------:|:---------------------:|:-----------|
| `/e3bc` | | | Broadcast message/command to all not including yourself. <br> Was EQBC: `/bc` , `/bca`  <br><br> **Example:**<br> `/e3bc Hi there!` <br> Broadcast "Hi There!" to all characters in your network <br>`/e3bc /sit` <br> Broadcast to all character in your network to Sit  |
| `/e3bct` | | | Broadcast message/command to individual Character. <br> Was EQBC: `/bct` <br> Was DNet: `/dt` , `/dex`  <br><br> **Example:**<br> `/e3bct Clerah  Hi there!` <br> Tell Clerah "Hi There!" <br>`/e3bct Clerah /sit` <br> Tel Clerah to Sit |
| `/e3bca` | | | Broadcast to all but yourself. (left this way for compatibility reasons) <br> Was EQBC: `/bca` <br> Was DNet: `/dge` |
| `/e3bcaa` ||| Broadcast to all including yourself. <br> Was EQBC: `/bcaa` <br> Was DNet: `/dgaa`|
| `/e3bcg`||| Broadcast to group, excluding yourself <br> Was EQBC: `/bcg` <br> Was DNet: `/dgge`| 
| `/e3bcga` ||| Broadcast to group, including yourself <br> Was EQBC: `/bcga` <br> Was DNet: `/dgga`| 
| `/e3bcgz` ||| Broadcast to group, in zone only <br> Was EQBC: `/bcz` <br> Was DNet: `/dgze` | 
| `/e3bcgza` ||| Broadcast to group, in zone only, including yourself <br> Was EQBC: `/bcza` <br> Was DNet: `/dgza` | 
| `/e3bcza` |||  Broadcast to all in the zone only, including yourself <br> Was EQBC: `/bcza` <br> Was DNet: `/dgza` |  
| `/e3bcchannel` | | ChannelName | Broadcasts a command/message to a named E3 chat channel. |
| `/e3bcr` | | | Broadcast to raid, excluding yourself. |
| `/e3bcrz` | | | Broadcast to raid members in zone, excluding yourself. |
| `/e3bcra` | | | Broadcast to raid, including yourself. |
| `/e3bcraz` | | | Broadcast to raid members in zone, including yourself. |

# System Based Commands
|Command  |Box <br> Types |Parameter <br>Support  |Description |
|:--------|:----------------:|:---------------------:|:-----------|
| `/shutdown` | *Self* | |  Stops all E3 processing threads <br><br>**For Debugging:** <br> &nbsp; `/shutdown` pubserver <br> &nbsp; `/shutdown` pubclient <br> &nbsp; `/shutdown` shareddata <br> &nbsp; `/shutdown` routerserver |
| `/e3reload` | *Self* | | Reloads character settings, general settings, and advanced settings files <br> <br> **Additional Info:** <br> `/e3reload` ***(template)*** <br> You can now create templates/setups for different type of events. example: /e3reload aoe. This will create (if they don't exist) and swap to <br> *&nbsp; &nbsp; > \<character\>_ServerName_AOE.ini <br> &nbsp; &nbsp;  > General Settings_AOE.ini <br> &nbsp; &nbsp;  > Advanced Settings_AOE.ini* |
| `/e3settings` | *Self* | createdefault | This will create a new file called `General Settings_default.ini` This will have all new options for you to copy over to your current General settings.ini |
| `/debug` | *Self* | | Turns on logging messages to the macroquest window | 
| `/e3p` <br> `/e3p on` <br> `/e3p off` | *Self* | | Pause your E3. <br> `/e3p` is treated as toggle. <br> `/e3p on` , `/e3p off` are static set of on or off |   
| `/savegroup` | *Self* | | Saves your current group configuration to the Saved Groups file <br><br> **Example:** <br> `/savegroup` *Main* <br>Saves your current group with the name Main | 
| `/group` | *Self* | | Disbands your current group and raid, and recalls the group named GroupName <br> `/group` *GroupName* |
| `/listgroups` | *Self* | | Gives you a list of all your saved groups | 
| `/dropbuff` | *Self* | |  Drops BuffName on all your characters. <br> `/dropbuff` *BuffName*  |
| `/blockbuff` | *Self* | | Adds BuffName to the blocked buff list on all your toons - NOT the same as the everquest client spell block list. |
| `/e3varset` | | | Sets an in memory variable that you can access via [Ifs] statements in your characters ini file. <br> `/e3varset` *key value* <br><br>**Example:** <br> `/e3varset foo bar` <br> Makes a Variable called *foo* with the value of *bar* |
| `/e3varclear` | | | Clears an in memory variable, use "all" to empty collection <br>  `/e3varclear`*key/all* <br><br>**Example:** <br> `/e3varclear foo` <br> &Would delete the varialbe *foo* that we made in the above example |
|  `/e3varlist` | | | List all in memory variables. |
| `/e3cpudelay`| | | Process Loop Delay in Milliseconds(MS) this is the delay after a full E3N process loop. <br> `/e3cpudelay` *#* <br><br>**Example:** <br> `/e3cpudelay 50` <br> Control it as you wish. |
| `/e3listcommands` | *Self* | filter | Lists E3N commands. Optional filter limits output to commands matching the word. <br><br>**Example:**<br>`/e3listcommands debuff` |
| `/e3config` | *Self* | | Opens the E3N IMGUI config editor. |
| `/e3config-old` | *Self* | | Opens the old config command after `/e3imgui` became `/e3config`. |
| `/e3hud_hub` | *Self* | | Opens the E3N HUD hub. |
| `/e3hud_casting` | *Self* | | Opens the casting HUD replacement for MQ2Hud. |
| `/e3memstats` | *Group* | | Shows memory usage for the group. Useful for crash diagnostics. |
| `/e3version` | *Self* | | Shows your current E3N and MQ2Mono version. |
| `/e3botreport` | *Group* | filter | Shows team HP, mana, spell shield, spell damage, and AA info. Supports filters. |
| `/e3burnreport` | *Group* | filter | Lists burns that are currently on cooldown in your group. Supports filters. |
| `/e3listexposeddata` | *Self* | | Lists E3N exposed data/TLO values. |
| `/e3commandset` | *Self* | CommandSetName | Runs a command set defined in `[CommandSets]`. Multiple commands can share the same key and run in order. |
| `/e3discord` | *Self* | | Opens or controls E3N Discord integration. |
| `/e3toggle_amidead` | *Self* | | Debug/test toggle that disables the am-I-dead check so it always returns false. |
| `/e3tribute-list` | *Group* | | Tells your group to output current tribute/favor values. |
| `/e3gate` | *Self* | | EQMight-specific gate command. |
| `/origin` | *Self* | | Uses Origin. Works like `/throne`. |
| `/e3buffs-clear` | *Group* | | Attempts to remove all buffs from the entire group. Use with caution. |
| `/e3DestroyItem` | *Self* | ItemName | Destroys a named item. Use with caution. |

# Debug Based Commands
|Command  |Box <br> Types |Parameter <br>Support  |Description |
|:--------|:----------------:|:---------------------:|:-----------|
| `/e3debug_disablewrites` | *Self* | | Disables E3N writes for debugging. |
| `/e3debug_check_targetbuffs` | *Self* | | Debug check for current target buffs. |
| `/e3debug_check_buffs` | *Self* | | Debug check for character buffs. |
| `/e3debug_check_petbuffs` | *Self* | | Debug check for pet buffs. |
| `/e3debug_check_xtargets` | *Self* | | Debug check for XTargets. |
| `/e3debug_check_spawndelta` | *Self* | | Debug check for spawn delta tracking. |
| `/e3debug_spawns_list` | *Self* | | Lists tracked spawns for debugging. |
| `/e3debug_spawns_list_names` | *Self* | | Lists tracked spawn names for debugging. |
| `/e3debug_list_disc` | *Self* | | Lists discipline data for debugging. |
| `/e3debug_list_aa` | *Self* | | Lists AA data for debugging. |
| `/e3debug_buffTimers` | *Self* | CharacterName | Shows internal buff timers for an individual toon. |
| `/e3debug_memory_count` | *Self* | | Shows E3N collection sizes for memory diagnostics. |
| `/e3debug_memory_collect` | *Self* | # | Runs memory collection for the supplied generation. |

# Deprecated / Changed Commands
|Old Command/Behavior|New Command/Behavior|Notes|
|:-------------------|:-------------------|:----|
| `/destroynorent` | `/e3DestroyNoRent` | Breaking change from release notes. Your current row may still be useful for older installs. |
| `/e3autostack` | `/e3autobank` | Breaking change. `/e3autobank` works better and no longer requires bags to be open. |
| `/e3xtargetfix` | `/e3bugs_xtargetfix` | Breaking change. |
| `/e3imgui` | `/e3config` | `/e3config` is now the IMGUI config editor. Old `/e3config` moved to `/e3config-old`. |
| `/bark` | `/e3bark` | Old `/bark` still exists for compatibility. `/e3bark` is the newer form. |
| `DelayAfterCast` | `AfterCastCompletedDelay` | Old variable still maps internally, but new docs should use `AfterCastCompletedDelay`. |
| MQ2Cast dependency | Removed | E3N no longer requires MQ2Cast as a plugin dependency. |
| `/followme` and `/chaseme` | Still valid | Not deprecated. `/e3follow` is experimental. |

# Misc Based Commands
|Command  |Box <br> Types |Parameter <br>Support  |Description |
|:--------|:----------------:|:---------------------:|:-----------|
| `/wiki` | | |  [Laz] - launches this wiki page. launches the Lazarus server wiki if the Laz parameter is used |
| `/baz` | | |  [Laz] - launches the Lazarus server's bazaar page.|
| `/pizza` | | | ?? |
|  `/e3yes`| *Self* | | Tells all your characters to click yes on any open dialog window |
| `/e3no` | *Self* | | Tells all your characters to click no on any open dialog window |
|`/reportaa` | | | Flexes all your characters' aa totals to your guildmates |
| `/e3camp` | *Group* |desktop "/only\|CLR" | Camps Group |
| `/e3popturnin` | | |  [Laz] - Navs to Klorg in PoK and turns in any PoT p4+ items that are marked as Trade (See /config/e3 Macro Inis/Lazarus_SymbolItems.ini) for Planar Symbols |
| `/e3godturnin` | | |  [Laz] - Navs to Zenma in PoK and turns in any Txevu/Tacvi items that are marked as Trade (See /config/e3 Macro Inis/Lazarus_SymbolItems.ini) for Taelosian Symbols |
