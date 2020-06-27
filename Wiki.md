# Creating your own ship :

## Requirements

- Save our Ship 2 (https://steamcommunity.com/sharedfiles/filedetails/?id=1909914131)
- Save our Ship Creation Kit (https://steamcommunity.com/sharedfiles/filedetails/?id=2105531392)
- Rimworld 1.1 with dev mode activated (Options > Development mode)

### **[OPTIONAL]** Recommended mods for compatibility

- Save our Ship 2 - Extensions (https://steamcommunity.com/workshop/filedetails/?id=2125698178)
- Astra Militarum Imperial Guard Core Mod v2.06 (https://steamcommunity.com/workshop/filedetails/?id=771341092)
- Astra Militarum Imperial Guard Factions Mod v2.0 (https://steamcommunity.com/sharedfiles/filedetails/?id=790224614)


## Step 1 : New Ship Map

- Create a new colony. I usually choose naked brutality with any storyteller on peaceful difficulty. This is irrelevant as we will not be playing but you'll be less disturbed by events happening / your colonists complaining etc...

- Generate a World, select World Coverage => 5% for faster world generation, click anywhere on the world, again it doesn't matter as we won't be playing anyway, and start the game.

- Once you're in game, you should have a new tab called "**Ship Design**". Inside, you will find the "**New Ship Map**" order. Click it and click anywhere on your map. After a short freeze, a new map will be generated.

## Step 2 : Building your ship

### Basics :
- Once you've generated a new ship map, you can go to it by clicking the new "square" next to your colonist on top of your screen (https://imgur.com/a/le6iGtw)

- Now that you are in space, you can start building ! Everything you'll need will be in the "**Ship**" tab, or in the "**Ship Design**" tab.

- If nothing shows up in your Ship tab that's because you didn't activate God Mode. You can do so by clicking on the face like icon on top of your screen (https://imgur.com/a/ldT4A3X)

- While building, you need to keep a few things in mind. You're gonna want to keep the temperature at a comfortable level for pawns to live in, obviously, but also a breathable atmosphere.
Temperature can be regulated with Heaters (Temperature tab) and Ship Radiators (Ship tab), and atmosphere with a Life Support System or Shuttle Life Support (Ship tab for both).

- Avoid using the "Deconstruct" order on stuff you place down. Prefer using the "**Destroy**" Dev Tool as it will avoid leaving unwanted items laying on the ground. The tool can be found in the debug actions menu (https://imgur.com/a/bjkizuI)

- Every item / building placed down on this map will be saved to the .xml file so only leave what you want to be in the final version of your ship.

- I will not go in depth on how to build a ship as plenty of tutorials are available and it would be out of the scope of this tutorial.

### Advanced :

- Adding a "non standard" pawn, like for example a Warhammer soldier, can be done. All you have to do, is to go into the **debug actions menu** (https://imgur.com/a/bjkizuI), then click on **Spawn Pawn** (https://imgur.com/a/SmWjnk7) and find the name of the pawn you want to spawn. **DO NOT SPAWN IT VIA THIS MENU, IT WILL NOT BE SAVED!**
Once you've got the name of the pawn you want to spawn, go into **Ship Design** and place a "**Generic Pawn Spawner**" where you want a pawn to spawn. 
Once it's placed down, **click on it** and click on "**Set PawnKindDef**". 
A popup appears allowing you to **type in the pawn def name you found from the** "**Spawn Pawn**" **menu**. These names are **case sensitive**, so pay attention to lowercase / uppercase as it will generate an error and fail to spawn your pawn if you misspell the PawnKindDef.

- Cargo regions can be set using the "**Begin Cargo Region**" and "**End Cargo Region**" tools. Click on the top left corner of your desired zone with the "**Begin Cargo Region**" and click on the bottom right corner of your desired zone with the "**End Cargo Region**". The icon will glitch out, this is a bug in the SOS2 creation toolkit, but your cargo region has been set, so no worries !

## Step 3 : Saving your ship

- Once you're done working on your ship, the first thing to do is to give it a name. This can be done by clicking on the Ship Bridge and then on the "Rename Ship" order.

- Once your ship has been named, you should check that everything on the map is how you want it to be. Avoid leaving random items laying on the ground if you do not want them to be there when a player meets your ship. You can also fill generators and reactors by clicking on them and clicking on "**Set Fuel to Max**" / "**Fill**". This shouldn't be needed but better be safe than sorry.

- Once you're sure you're done, **save your game**, go into the "**Ship Design**" tab and click on **Export Ship** button, and finally click anywhere on your map. The game might lag for a second.

- You won't get much of a visual feedback that it has been done, but the .xml file should have been generated.

## Step 4 : Editing your ship's .xml file

- Once your .xml file has been generated, you can find it in "_AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\ExportedShips_"

- If you followed the previous steps correctly it should be named after the name you gave it at the Ship Bridge. If not, consider going back and re reading the steps you missed.

- When you find your .xml file, open it with any text editing software (notepad will do the job just fine).

- In there you will find the xml code that indicates every single item / building that were onn your map, but this is irrelevant. At the top of the file you should find a **\<label\> BLABLABLA \</label\>** line. Replace the BLABLABLA part with whatever you want the player to see when he meets your ship.

- Next, you should see the  **\<combatPoints\> 0 </combatPoints\>** line. This indicates how powerful your ship is. I'll copy paste a part of the wiki info on it : "_A Small Turret is worth 10, and a Large Turret is worth 30. Add up the total power by multiplying the number of Small Turrets by 10 and Large Turrets by 30_" This should give you a rough idea of how to find your ship's combatPoints value. Calculate it and replace the 0 with whatever value you found.

- Finally, you should see a **\<cargoValue\> 0 </cargoValue\>** line. This indicates the value of the items the ship is going to be transporting in the cargo regions you added. Again, I'll copy paste info from the wiki : "_100 isn't worth much, 10000 is a massive amount. Somewhere in between those numbers is a good bet, usually lower than 2000._". Once again, replace the 0 with whatever value you see fit.


## Step 5 : Testing

Testing is optional, although **strongly recommended**.
If you intend to share your ship, please make sure it is at least in working order. :v

In order to test your ship, we are going to make it so that the only enemy ship that exists is yours, so that it has a 100% chance of spawning regardless of your ship's strength and value.
To Achieve this you'll first have to navigate to the following folder :

- #### For **Steam Installation**

"_C:\Program Files (x86)\Steam\steamapps\workshop\content\294100\1909914131\1.1\Defs\Misc_"


- #### Non steam 

If you're using a **non steam version** of RimWorld, I won't blame you, it's expensive but consider buying it when you get some money on the side, Tynan deserves it. Back to the subject at hand, you will find the wanted folder in your Save Our Ship's mod folder, in Mods.

"_RimWorld\Mods\SaveOurShip2.21.6\1.1\Defs\Misc_"


Once you're in that specific folder, you will notice a "**ShipDefs**" folder. Copy it wherever you want, as a **backup**.
Now that you backed up that folder, inside of it, you should put your ship's XML file, and **only** your ship's XML file.


Now **restart** the game if it was already running.
Get into a space map, it can be from your actual "playing" save (**although I don't recommend it**, bugs and all that) or from a save you'll make specifically for testing. Once you're in space, just **place a Ship Bridge** down and click on "**Spawn Enemy Ship**". After a short freeze, you should be face to face with your ship. You can, as if you were playing, attack it, or board it, to check the interior and make sure everything is running smooth.


The only bug I've came across so far was due to an **incorrect PawnKindDef** (non standard pawn spawner), so if you used one and notice problems, **double check that you spelled the PawnKindDef correctly**.


If for some reason, you notice something wrong, or want to change something, remember that you will have to **jump back to Step 3**, and generate a **new XML file** !

## Step 6 : Share Contact

Well there you go, you're done, your own ship is now ready !
You can share it with us over on discord (https://discord.gg/BwAxfe) or by PM'ing it to me (Nylux#0666)
Alternatively, you can also push it to this github yourself if you know what you're doing.