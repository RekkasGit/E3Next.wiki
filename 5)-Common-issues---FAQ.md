This page is meant to be a quick reference for some common issues.

# Common crashing issues

* Most crashes are caused by the 32 bit process and out of memory errors.  (the three below will resolve most crashing issues)
* Some crashes are from remapping keys to include "<", don't do that. 
* Use 4gb patch on the RoF2 client exe (eqgame.exe)
* Use old models
* Minimizing the global load for models (details below) <br/>
============================== <br/>
* <a href="https://ntcore.com/?page_id=371"> 4gb patch Webpage </a>
* <a href="https://github.com/RekkasGit/E3Next/files/12749369/eqgame.zip"> Eqgame.exe already patched if you don't want to do it yourself (RoF2 client) </a>

* if on lazarus here is a more trimmed down global load that retains MOST of the models
[NewGlobalLoads_2025-04-18_Lazarus.zip](https://github.com/user-attachments/files/21359558/NewGlobalLoads_2025-04-18_Lazarus.zip)

* here is my bot eqclient.ini that has a lot of the options for reduced memory.
[eqclient.zip](https://github.com/user-attachments/files/16572229/eqclient.zip)

* here is my options file for RoF2, this can reduce commit ram usage. Its a binary file that contains the RoF2's display settings.
[eqOptions1.zip](https://github.com/user-attachments/files/23752512/eqOptions1.zip)


* if not or you want as bare bones as you can get.  Make a backup of the existing GlobalLoad.txt in your EQ\Resources directory and replace with this one
[GlobalLoad.txt](https://github.com/RekkasGit/E3Next/files/10429636/GlobalLoad.txt)
(this will disable a lot of models, get used to seeing human male warriors running around, if that's important to you, do this last)
# I have an AMD card and performance kinda sucks. 
Turn off Rebar, RoF2 client does NOT like it and will tank performance. 
This is labeled as "AMD SmartAccess Memory"

![image](https://github.com/user-attachments/assets/40133b00-8457-4ecb-8b84-aa89cf03d4af)

# Help everything is moving too fast!
AMD speed bug with BASE clock speeds above 4.2ghz. <br/>
Extract and replace your EQGraphicsDX9.dll in your EQ directory <br/>
https://github.com/RekkasGit/E3NextAndMQNextBinary/raw/main/Utilities/speedpatched_EQGraphicsDX9.7z

# Help I remapped my keys and now I'm crashing.
<img width="1334" height="324" alt="image" src="https://github.com/user-attachments/assets/d5d713b1-037d-4af0-8bc5-af11fc0a1ce0" />
<img width="1282" height="327" alt="image" src="https://github.com/user-attachments/assets/fdf80b2f-2575-4e2b-88fc-cc1ca245fd33" />


# MQ2Mono isn't loading in plugins. 
Install the VC redist  and restart. You will probably just need the x86 version. <br/>
https://aka.ms/vs/17/release/vc_redist.x86.exe <br/>
https://aka.ms/vs/17/release/vc_redist.x64.exe <br/>

#  Map isn't showing any spawns
* Make sure you have MQ2Maps loaded by issuing a /maps command.  If you see a Usage: /mapshow [spawnfilter|reset|repeat] then the plugin is loaded.

* Make sure you have your layers visible. Open the map and on the right side below the zoom in/zoom out buttons and above the active layers are the visible layers MQ2 writes data out to layer 2, so make sure that's visible.


#  My MQ2Nav isn't working

* Be sure you have the nav meshes in the first place. 

https://github.com/Ewiclip/lazarus_navmesh/archive/refs/heads/main.zip

* Place the MQ2Nav folder in /resources/, so final result would be /resources/mq2nav

![image](https://user-images.githubusercontent.com/4657161/209440047-af2d230e-4d92-4627-9593-67f88ed2c300.png)



# Reduce CPU load

* If using frame limiter (highly recommended), disable particle effects on background characters. 

* Frame limiter settings - Want background frame limiting enabled, low Target FPS, and want minimum simulation rate under advanced option at least 30 FPS

<img width="838" height="630" alt="image" src="https://github.com/user-attachments/assets/88208eb6-032d-4696-b94b-c7582eb08468" />

* Try turning on Direct Play as a legacy Windows feature https://recordit.co/rWl4oWpiXS

