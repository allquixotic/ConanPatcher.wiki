# How To Join Greyfalls Conan Server as a Player

## Get the Game

 - Obviously, you'll need a copy of Conan Exiles on Steam
 - Download, install, and make sure you have the latest version
 
## Get the patcher
 
  - Download this file: https://smcnam.me/greyfalls-conanpatcher-0.9.2.zip
  - **Unzip** all the files to a folder somewhere (e.g. Downloads or Desktop) and run conanpatcher.exe (**Note:** Do not simply run conanpatcher.exe from *inside* the .zip file - this won't work.)
  - Click the "Patch!" button and wait for the black command line window to finish doing its work.
  - If you have any problems, click "Copy Log to Clipboard" and send them to allquixotic#2369 on Discord.

## How to Update your mods when the server updates

 - Whenever the Greyfalls admins notify the community that the server side mods have been updated, *or* when you are unable to join the server due to an error message, run the patcher again. You do not need to re-download the patcher unless instructed by an admin or allquixotic (the author of this patcher software).
 - If re-running the patcher doesn't fix your problem, the mods may need to be synced up on the server. Please ping allquixotic#2369 on Discord to update the mods on the patcher server.

## The patcher might need your permission:

 1. When you first run the patcher (conanpatcher.exe), Windows SmartScreen might display a pop-up saying that it doesn't recognize the executable. If you get this, click "More Info", then "Run Anyway". This is because the EXE I'm sending is new and Windows doesn't yet trust it.
 2. If Windows or your firewall software prompts you to allow "rsync.exe" through the firewall, please allow it. Rsync needs to get through your firewall to communicate with my server and download the patch data.

## Caveats

 1. If you play on any other modded servers, this tool will currently wipe out your other mods. I consider this to be a bug; it will be fixed eventually, once I figure out how.
 2. If you are migrating from the original Steam Workshop format of mods where each mod was in its own folder with the mod ID (a long number), this tool will initially delete all those folders and re-download all the mods. This process takes at least 5-10 minutes on a fast Internet connection, and longer on slow connections. 
 3. If you want to preserve your already downloaded .pak files, make sure your mod folder at `C:\Program Files (x86)\Steam\steamapps\workshop\content\440900` is named `Greyfalls`, not `Greyfall`. If it's named wrong, simply rename the folder.
 4. You can also copy and paste all the .pak files from the mod ID folders into a folder called `C:\Program Files (x86)\Steam\steamapps\workshop\content\440900\Greyfalls` to avoid the problem with Caveat #2 above. This is highly recommended if you know that it takes you a long time to download the mods.