# 🧯 Smörgåsbord — Troubleshooting, Performance & Known Issues

This document contains **all troubleshooting, diagnostics, and known issues** for the **Smörgåsbord** Mod List.


> [!CAUTION]
> If you added your own mods on top of Smorgasbord, you voided the warranty, and I am not helping you fix it.
> 
> Adding mods is for advanced users only!
> 
> Any Errors you added to your Smorgasbord game by including your own new mods is _your_ problem to deal with.


---

# ⚡ Quick Troubleshooting Flow (START HERE)

## 🚫 Game will not launch / crashes immediately
- Disable **EAC** in the launcher  
- Clear **Additional Launch Parameters** From Steam, Game Launcher, and/or MO2.
- Launch **ONLY via MO2 (Wabbajack install)**
- Verify game files → restores **0-Harmony**
- Update GPU drivers

---

## 🔴 Game frozen / red error spam / stuck on “Building Environment…”
- Press **F1**
- Endless red errors = broken mod state:
  - Mods added/removed mid-save
  - Load order broken
  - External mods present

### Fix:
- Remove ALL mods from: _C:\Users\YourUserName\AppData\Roaming\7DaysToDie\Mods_
- Post logs in **Guppy’s Discord → #fns-smorgasbord**
- Drag & drop full log file (not screenshots)

---

# 📄 Log Files (Required)

### In-game:
- Press **F1 → “Open Log Folder”**

### Default location: _C:\Users\YourUserName\AppData\Roaming\7DaysToDie\logs_

### Alternative Log Location: _C:\Users\YourUserName\AppData\LocalLow\The Fun Pimps\7 Days To Die_


---

# ✅ Basic Sanity Checks

## 1. Game Version
- Must match **Smörgåsbord version**
- Experimental builds are not supported

---

## 2. Easy Anti-Cheat (EAC)
- Must be **disabled permanently**

---

## 3. Harmony Folder (CRITICAL)

Must exist in the base game's Mods folder: _...\7 Days To Die\Mods\0_TFP_Harmony_
- Harmony should be the **only** mod allowed in base game's Mods folder
- Restore via **Steam → Verify Files**

---

## 4. Mods in Wrong Locations


### ❌ The AppsData Mods folder MUST BE EMPTY or deleted: _C:\Users\YourUserName\AppData\Roaming\7DaysToDie\Mods_

If you don't see a Mods folde rin the AppData path, that's fine.

---

## ⚕️ Wabbajack errors when downloading

### A. If a mod fails to download, sometimes just wait 5-10 minutes and press the Download & Install button again.

This is usually just a hiccup at NexusMods.


### B. If you see errors like:

<img width="1782" height="576" alt="image" src="https://github.com/user-attachments/assets/b5a9bc0f-0071-4fac-84fc-7bb1a948d4d0" />


This is because you are on a game version different than the list.

<img width="2232" height="1090" alt="image" src="https://github.com/user-attachments/assets/61895011-999f-42a1-a90c-3f8a056235c5" />

**→ You must be on the same game version the list is made for.**

Example: if the Wabbajack list shows game version 2.5, your game in Steam must also be on 2.5.

<img width="1992" height="920" alt="image" src="https://github.com/user-attachments/assets/eb9d4a60-396e-400d-852a-eb1f0b599287" />

You can change your game version like this:

<img width="2346" height="1186" alt="image" src="https://github.com/user-attachments/assets/3f20553e-4d58-429b-ab21-6a60e7298587" />

<img width="1652" height="1066" alt="image" src="https://github.com/user-attachments/assets/1c552610-1a93-4e79-9024-d16f83cf1eb2" />


## Common Troubleshooting Issues

### **Game will not launch / crashes immediately?**

→ Check EAC is **disabled** from the Game Launcher

→ Delete anything that could be a potential conflict in the "Select Launch Options" box. 


<img width="2124" height="1234" alt="image" src="https://github.com/user-attachments/assets/ffd116cc-0df4-4d03-b8a1-802206ca8402" />


Make sure you are launching from the MO2 application provided by Wabbajack where you downloaded the Smorgasbord list.


Use the correct Launcher:

<img width="2452" height="1234" alt="image" src="https://github.com/user-attachments/assets/e4c27558-6330-4c11-85c3-f48b3ec89aaf" />


### **Game launches without mods?**

If you run any third-party Antivirus-like application, create an Exception for MO2. 

Restart PC. 

Launch Smorgasbord again from MO2.


### → Verify game files in Steam to ensure Harmony is in the Base Game's Mods folder.

<img width="1828" height="848" alt="image" src="https://github.com/user-attachments/assets/06238cb7-c84c-4f99-b2dc-1577f3a4ee81" />



→ Update GPU drivers  (Nvidia or AMD apps)


### **Stuck on “Building Environment…” or crafting queue frozen?**

→ Press F1

→ Endless red errors? You removed, added mods mid-save, or introduced a compatibility issue. 

Disable any off-list mods you added. Update the Mod List from Wabbajack to reset the toggled mods to default.

Start a new save. 

**Game frozen, or the Console is a waterfall of Red Errors?**

→ Mods exist in `AppData\Roaming\7DaysToDie\Mods`. Remove ALL mods from that folder.  

### **Multiplayer not working?**

→ Server + clients must match mods exactly  

### **Random crashes after playing for a while?**

→ Your overall Graphics settings are too high for your hardware. Lower them.

→ You tried to make a RWG Map that was too large/complicated for your hardware to handle. Make smaller/simpler maps, or upgrade hardware.

→ Insufficient RAM. The Descent requires 16GB of System Memory. Disbale that mod, or upgrade your hardware.

→ Performance Issues? Reduce Graphic Settings and Map size. Maybe disable The Descent and/or CompoPack POIs.
You can also play around with things like DLSS, try purchasing Lossless Scaling, or upgrading your hardware.

### If none of the above applies: → **Send logs**


---

## 📚 Table of Contents

- [Before You Ask for Help](#before-you-ask-for-help)
- [Log Files (Required)](#log-files-required)
- [Basic Sanity Checks](#basic-sanity-checks)
- [Common Installation Problems](#common-installation-problems)
- [Graphics, Freezes & Crashes](#graphics-freezes--crashes)
- [World Loading & Crafting Bugs](#world-loading--crafting-bugs)
- [Multiplayer Issues](#multiplayer-issues)
- [Antivirus & Background Apps](#antivirus--background-apps)
- [MO2 Interface Problems](#mo2-interface-problems)
- [Known Issues](#known-issues)

---

## Before You Ask for Help

> **No logs = no assistance.**

**📄 Smörgåsbord Game Log Locations**


When requesting support, please post the actual log file — screenshots of the console are not a substitute.


🟦 Launching from MO2 with “7 Days to Die Launcher”

Your logs are normally located here:

C:\Users\YourUsername\AppData\Roaming\7DaysToDie\logs

Look for the relevant:

output_log_client__yyyy-mm-dd...txt


🟩 Launching from MO2 with “7 Days to Die”

Your log is normally located here:

C:\Users\YourUsername\AppData\LocalLow\The Fun Pimps\7 Days To Die

Post:

Player.log


💡 Tip
You can also find the current log location from the in-game Console (F1).


📎 When asking for help: Upload the log file directly to Discord whenever possible.

🧟 Smörgåsbord 7DtD Mod List Discord Server

Join the official Smörgåsbord community here:

https://discord.gg/Ay2pVZHE7S


📜 You'll land in #welcome channel. 

Please read and acknowledge the rules in the welcome channel with an emoji to gain access to the server.


I or one of the other community members will assist you as time permits.  


### **Be kind:**

→ We are not paid tech support.  

→ We are not psychic.  

→ Screenshots of the F1 console are **not logs**. These are useless to assist you.

→ You will not be assisted without logs!

---

## Log Files (Required)

Within the game, you can press the F1 Key, and in the top right there is a button for "Folder Location of Logs". 
Get your most recet log with the problem.

When using **MO2 + Wabbajack**, logs are stored here:

C:\Users\YourUserName\AppData\Roaming\7DaysToDie\logs

Attach the **entire log file**, not screenshots.

If the log file is too large, delete the lines after the Errors start endlessly repeating. 


<img width="618" height="247" alt="image" src="https://github.com/user-attachments/assets/c3ffe936-4b6c-4d8f-82cc-84d23dfbb18d" />



**"Why do you guys stress Logs so much?"**

Because they generally help us narrow down the problem in seconds rather than playing 20 Questions with you. 

We all like our limited time on this world to be respected. You want to get back to your game, and so do we.


**Here's a funny real life example:**

User1: "Help, I don't know why my game is so dark?! I am only using ModAuthor1's mod called 'Light'."

ModAuthor1: _Proceeds to play 20 Questions with User 1 for all the reasons that could be causing their game to be dark._

ModAuthor2: "Hi User1, are you absoloutely certain, like 100% sure you are only using ModAuthor1's mod, and no other mods, right?"

User1: "Yep, I am only using ModAuthor1's mod 'Light'. I'm totally 100% sure."

ModAuthor1: _Continues to play 20 Questions with User1 to determine the root cause. It's literally pages long of back and forth at this point._

ModAuthor2: "User1, please just post your log for a sanity check."

_User1 posts logs. What do you know, the Log includes additional mods? Nope, never seen that before (*sarcasm). And one of them is named 'DARK'._

ModAuthor2: "So, you're 100% sure you had no others mods right? What about the one in your log called 'DARK'? lol"

User1: 🤦‍♂️ 


We stress logs because we see similar stories like this, almost daily!


Respect your time, and respect ours.  **JUST POST THE LOGS!**


---

## Basic Sanity Checks

### 1. Game Version

You **must** be on the current stable version of **7 Days to Die** that the Smorgasbord Mod List supports. 

Compare what the Smorgasbord Mod List version is at compared to your Steam Game Version is. these must be the same!

Experimental builds are generally **not supported**.

---

### 2. Easy Anti-Cheat (EAC)

EAC **must be disabled**, not temporarily muted.

Disable it in the Steam 7DtD Game Launcher — permanently.


<img width="1278" height="542" alt="image" src="https://github.com/user-attachments/assets/552b4508-b815-42ec-b97e-0db2646475ab" />


<img width="1107" height="648" alt="image" src="https://github.com/user-attachments/assets/785ccd11-0c9c-4724-9414-835868584f14" />



---

### 3. Harmony Folder

You **must not delete**: 

C:\Program Files (x86)\Steam\steamapps\common\7 Days To Die\Mods\0_TFP_Harmony

The **only** mod allowed in the base game folder is **Harmony**.

If you deleted it:
- Verify game files in Steam
- It will be restored


Notice: Some Smorgasbord mods will add folders to your Mods folder, these are fine, they store your local settings for those mods.

Example: When you launch Smorgasbord from MO2, some mods create a mod folder in the base game's Mods folder. This stores your perosnal settings for his mods. 


---

### 4. Mods in the Wrong Folder

There must be **NO mods** in:

C:\Users\YourUserName\AppData\Roaming\7DaysToDie\Mods


If you don't have a Mods folder in AppData\Roaming\7DaysToDie, that's fine, it won't hurt anything.


MO2 runs a "virtual" AppData\Roaming\7DaysToDie\Mods.  

However, if you have mods in either the base game's Mods folder, or the AppData Mods folder, it will run them from everywhere and cause Errors.


With the exception of the Harmony mod in the base game's folder, do not run any other mod from anywhere outside of MO2!



---

## Common Installation Problems

### Wabbajack Issues

- Update Wabbajack to the **latest version**
- Old versions **do not support 7DtD**
- Sign into NexusMods from Wabbajack Settings
- Clear Wabbajack cache occasionally

To reset Wabbajack:
1. Close Wabbajack
2. Press `Win + R`
3. Enter `%localappdata%`
4. Delete the `_Wabbajack_` folder
5. Relaunch and log in again

---

### NexusMods Login

You **must** be logged into Nexus Mods **inside the Wabbajack application**.

Being logged in via browser alone is not enough.

---

## Graphics, Freezes & Crashes

If you see errors like:

d3d11: failed to create buffer


### Fixes:

1. Update GPU drivers
2. Lower graphics from Ultra → High, or lower as your system allows
3. Disable Dynamic Mesh
4. Do **not** blindly copy someone else’s graphics settings

If the game crashes mid-session, the save **may** be unrecoverable.


## Disapearring folliage

Trees, plants, and textures flickering in and out?

A. Go to Video (Graphics) settings and Disable Occlusion. If you are playing with Better Biomes and Urban Decay, the author also suggests this.

B. Some overlarge POIs like those from The Walking Dead POI Pack and Fallout Vaults will not render correctly. This is a game engine limitation. POIs larger than 150x150 blocks will have issues with roads, textures, and RWG spawning.


<img width="3188" height="1110" alt="image" src="https://github.com/user-attachments/assets/77fd3da4-b1ef-40d6-9535-709f88209766" />



---

## World Loading & Crafting Bugs

### Symptoms:
- Stuck on “Building Environment…”
- Crafting queue never completes
- Endless red errors in console

### Causes:
- Mods added that aren’t part of the list: that's your own self-inflicted gunshot wound to deal with.
- Mods removed mid-save: It's best practice to only toggle mods when you plan to start a new save/world.
- Load order broken: You renamed mod folders and messed something up. 
- Mods present in Roaming Mods folder: Only Harmony should run from the base game's Mods folder, and nothing from the AppData Mods folder!

### Fix:
- Remove all mods from:
- 
C:\Users\YourUserName\AppData\Roaming\7DaysToDie\Mods

- Reinstall the ModList if load order was changed.

- If you installed your own mods, disable them, and test that the game runs with the standard mod list I delivered to you.
- You can update the Mod List in Wabbajack to reset the Load Order.

- If you toggled mods as enabled/disabled and it created an issue...
- You can update the Mod List in Wabbajack to reset the Load Order.
- Now note down any mods you toggled as enabled/disabled. This will help you/me to troubleshoot any persistant issues.

---

## Multiplayer Issues

### Crossplay
Crossplay **must be disabled** for multiplayer with this list.

### Dedicated Servers
- Server and all clients must have **identical mods**
- EAC must be off
- Do not mix client-side and server-side mods casually

---

## Antivirus & Background Apps

Common offenders:
- Antivirus
- Firewalls
- RGB software
- Performance overlays
- SteelSeries
- iCUE

Create Antivirus exceptions for:
- `ModOrganizer.exe`
- `7daystodie.exe`

## Windows "Trampoline" Issue
This is an obscure one, but could be messing with 0_Harmony... 

### if you see a NullReferenceException error with the word "Trampoline" in it, check: Windows Security > Exploit Protection > Randomize Memory Allocations(Bottom-up ASLR).

If a user has Randomize Memory Allocations(Bottom-up ASLR) turned off, 0_Harmony will not be able to properly patch mods into the game.

To turn on ASLR, hit the Windows-Key, look up Exploit Protection, set Randomize Memory Allocations(Bottom-up ASLR) to On by Default or Use default (On).


<img width="1024" height="1536" alt="Trampoline1" src="https://github.com/user-attachments/assets/87468f81-00de-460b-ac85-6bba29ac7a20" />



---

## BepinEx Issue:

BepinEx is a dirty way to mod because it adds junk to the base game's files that can cause conflicts with other modding methods (like Smorgasbord).

If you ever modded your game with BepinEx, you have two options:


1. Delete the BepinEx files from the base game's folder.


<img width="1118" height="818" alt="image" src="https://github.com/user-attachments/assets/faf33f28-e003-462b-a09a-d9960647bacf" />


2. Or, uninstall 7DtD, delete any remaining 7DtD folders in the Steam Directory, and perform a clean installation.


You should be good to go after that.

---

### If you ever modded the game with Vortex...

make sure you delete the contents from: _C:\Users\Username\AppData\Roaming\7DaysToDie\Mods_

---

## Wabbajack Issue

If you are having a problem downloading the list through Wabbajack, it could be because you haven't switched your Windows Region settings to English.

Wabbajack can have silent failures when you try to download a Mod List if you have your Windows Region set to something other than English.

It only works in English.

Exit the Wabbajack application. Go to the Windows Control Panel > Region > use the dropdown and select English.

Open Wabbajack up and restart the installation/update process.

<img width="1466" height="1080" alt="image" src="https://github.com/user-attachments/assets/681a106c-f1a0-4d6c-a0e5-30aeda15effd" />

---

## MO2 Interface Problems

### “My Mod Priority is messed up in MO2! What do I do?!”

You didn’t break anything.

Click the **Priority** column header to re-sort.


<img width="1754" height="417" alt="image" src="https://github.com/user-attachments/assets/b4262a38-e6f5-41a5-9acf-b8d04d18b829" />


### “I toggled mods willy nilly, I can't remember what I toggled, now I get endless errors! What do I do to fix it?!”

Every time you update the Mod List from Wabbajack, it will reset it to the working-as-I-delivered-it-to-you version of the mod list.

It resets all the mod toggles back to where I set them in MO2.

So if you messed it up, you can just update the list from Wabbajack to restore it. 

Even if you are at the same Mod List version, it will work to fix the mess.


Going forward, write down notes as to which mods you toggled as disabled or enabled, so you can fix yourself.

---

## MO2 is launching the game, but no mods are loading in?

Additional Parameters in the Game Launcher can sometimes prevent MO2 from running the game with mods.


Go to the Game Launcher and remove all "Additional parameters:"


Then hit run and save.

<img width="1042" height="1172" alt="image" src="https://github.com/user-attachments/assets/a2912493-2613-4f3f-a954-4ff5f095c24e" />


<img width="1778" height="902" alt="image" src="https://github.com/user-attachments/assets/eb77acf7-d1bd-40c1-9df7-ca9e2007d878" />



---

## Known Issues


If you fail to read the Notes of mods in MO2, and toggle mods willy-nilly, you will create game breaking Errors.

Here is an example:

In MO2, under the Weapons Separator, it states that if you are playing with EFTX, you must choose One, and only One, "Z2" ammo option.

If you don't choose a "Z2" ammo option, it fails with game breaking errors.

If you choose _more than one_ "Z2" ammo option, it fails with game breaking errors.



<img width="2124" height="1254" alt="image" src="https://github.com/user-attachments/assets/c2d8c75e-93b1-49c4-a968-ebb544d34af5" />


### **Benign Warnings and Errors**

Warnings come in yellow font within the (F1) Console.

Errors are listed in Red within the (F1) Console.

- WalkerSim produces many yellow warnings — **normal**
- Descent + Bait Bags produces a benign error — **harmless**
- Closer Weapon's Pack creates some yellow warnings — **acceptable**
-  OCB Maurice's Parachute mod. It will pop-open the console with an Error, but it still works without any issues.  
The mod is disabled by default until he updates it. 
This happens every time TFP updates the game, but OCB usually only recompiles his mods when something is actually broken.
- There's likely more I'm missing


I have hundreds of hours played with these warnings present.


- Experimental mods are **not thoroughly vetted**


---

## 🔧 Black Gun Smoke / Biome Storm Shader Issue


<img width="640" height="326" alt="image" src="https://github.com/user-attachments/assets/9eb472f4-20ca-434e-b42f-0fa0b800e2a6" />


If your Gun Smoke particle effect or Biome Storm Shader appears **solid black instead of transparent grey**, this is usually a **graphics/rendering issue**.  
Mods may **exacerbate it**, but it mostly comes down to your GPU and **graphics settings**.

**The easiest fix is to disable all mods in the Lighting Separator:**

<img width="1482" height="302" alt="image" src="https://github.com/user-attachments/assets/404ba53b-fe28-49bd-b4e7-c387e7187066" />


You can try toggling these mods one-by-one yourself to see if you can find out what is causing your issue.

Or, if you feel like taking more time to fine tune a solution... try going into the in-game Mods (Gears) menu -> Torch -> Settings and adjusting this to High:


<img width="873" height="177" alt="image" src="https://github.com/user-attachments/assets/2826f659-fd50-40df-908a-e35811f6820f" />


Test it. If that didn't fix it, try these steps:

---

### ✅ Step 1 – Set These FIRST
- **Shader Quality** → High or Ultra  
- **Particles** → High  

---

### 🚫 Step 2 – Turn These OFF (for testing)
- Screen Space Reflections (SSR) → Off  
- Volumetric Fog → Off  
- Motion Blur → Off  
- Depth of Field → Off  

---

### 🔄 Step 3 – Post Processing
Try switching between:
- Off  
- Low  
- High  

> ⚠️ Note: Higher settings can sometimes **fix** the issue.

---

### 🎮 Step 4 – Nvidia Users

**Nvidia Control Panel:**
- Transparency Supersampling → Off  
- Antialiasing Mode → Application-controlled  

**Nvidia App:**
- Disable all filters / overrides  
  - Freestyle  
  - DLSS tweaks  
  - Ray Reconstruction  

---

### 🧪 Step 5 – Quick Reset Test
- Set Video Preset → High  
- Restart the game  

---

### 📌 Important
Mods can **make this more noticeable**, but this is primarily a **client-side rendering/settings issue**, not a direct mod bug.

---

### ❗ Still having issues?
Please provide:
- Screenshot of your Video Settings  
- GPU + Driver Version  
- Whether Nvidia App filters or overrides are enabled  

This will help narrow down the cause quickly.

---

## Performance Issues

If your FPS is lower than expected, or you have low texture resolution, or stuttering...

➡ Please see the **[Performance_Optimization.md](Performance_Optimization.md)**

---

## ⚠️👁️🪲👕 Texture wobbling, crawling, roiling Visual Bug caused by Character Outfit 

### Cause
This visual issue can occur when using mismatched gender-specific armor or clothing pieces from certain modded outfit packs, particularly some LittleRedSonja armor/outfit mods.

Examples:
- Male character wearing female-only outfit pieces
- Female character wearing male-only outfit pieces

This can cause:
- Texture wobbling
- “Roiling” or shimmering textures
- Mesh distortion
- Strange visual movement on clothing/body parts

### Solution
Use outfit and armor pieces intended for your character’s gender.

- Male characters → wear male outfit variants
- Female characters → wear female outfit variants

After changing outfits:
1. Remove the incompatible armor/clothing pieces
2. Re-equip correct gender-compatible versions
3. Restart the game if the issue persists

This is a visual mesh/texture compatibility issue rather than a GPU or graphics settings problem.

---

## Final Reminder

If you:
- Read the README
- Read this Troubleshooting guide
- Followed instructions
- Tried to troubleshoot yourself

…and it still doesn’t work?

Then yes — contact us in the Discord Server 

🧟 Smörgåsbord 7DtD Mod List Discord Server

Join the official Smörgåsbord community here:
https://discord.gg/Ay2pVZHE7S

📜 You'll land in #welcome channel. 

Please read and acknowledge the rules in the welcome channel with an emoji to gain access to the server.


Post logs with a description of the issue.


**Reminder: No Logs = No Assistance!**

Be prepared to answer the following questions:
- Did you add any mods from outside of the list? Remove them, start a new game, see if error persists.
- Did you update the mod list recently? Sometimes a new update will fix an old issue, in a new game.
- What additional mods (from the list) did you enable or disable?

If you skipped steps and winged it?

That’s on you.

🍽️ **Enjoy the buffet — but read the menu first.**
