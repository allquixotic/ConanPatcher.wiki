# How To Install Mods for Unbroken Horizon Conan Server as a Player

## Get the Game

 - Obviously, you'll need a copy of Conan Exiles on Steam.
 - Download, install, and make sure you have the latest version of Conan Exiles.
 
## Get the patcher
 
  - Download this file: https://smcnam.me/uh-conanpatcher-0.9.3.zip
  - **Unzip** all the files to a folder somewhere (e.g. Downloads or Desktop) and run conanpatcher.exe (**Note:** Do not simply run conanpatcher.exe from *inside* the .zip file - this won't work.)
  - Click the "Patch!" button and wait for the black command line window to finish doing its work. Ignore the rest of the data in the interface.
  - If you have any problems, click "Copy Log to Clipboard" and send the text to allquixotic#2369 on Discord.

## How to Update your mods when the server updates

 - Whenever the Unbound Horizon admins notify the community that the server side mods have been updated, *or* when you are unable to join the server due to an error message, run the patcher again. You do not need to re-download the patcher unless instructed by an admin or allquixotic (the author of this patcher software).
 - If re-running the patcher doesn't fix your problem, the mods may need to be synced up on the server. Please ping allquixotic#2369 on Discord to update the mods on the patcher server.

## The patcher might need your permission:

 1. When you first run the patcher (conanpatcher.exe), Windows SmartScreen might display a pop-up saying that it doesn't recognize the executable. If you get this, click "More Info", then "Run Anyway". This is because the EXE I'm sending is new and Windows doesn't yet trust it.
 2. If Windows or your firewall software prompts you to allow "rsync.exe" through the firewall, please allow it. Rsync needs to get through your firewall to communicate with my server and download the patch data.

## Caveats

 1. If you play on any other modded servers, this tool *may* wipe out your other mods. I consider this to be a bug; it will be fixed eventually, once I figure out how. If you're on a limited bandwidth connection, I suggest making a copy of your "Mods" folder before you run this program.
 2. If you want to preserve your already downloaded .pak files, make sure your mod folder at `C:\Program Files (x86)\Steam\steamapps\workshop\content\440900` is named `UnbrokenHorizon` and has all the .pak files for Unbroken Horizon. If it's named wrong, or if the mods are in another folder, simply move them.