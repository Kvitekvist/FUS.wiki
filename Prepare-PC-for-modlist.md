[Back to Readme](https://github.com/Kvitekvist/FUS/blob/main/README.md)

# Video Guide
This was created by one of our very own community managers! 

https://youtu.be/OftN6SQIX-g?si=ZsBpHX0U0QKycjH5



# Install Microsoft Visual C++ Redistributable Package

This package is required for MO2 and you can download it from [Microsoft](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads). Download the x64 version under "Visual Studio 2015, 2017, 2019 and 2022". [Direct link](https://aka.ms/vs/16/release/vc_redist.x64.exe) if you can't find it.
![image](https://github.com/user-attachments/assets/edb1f41c-96ce-4fba-84d9-ba4d850fcae2)


# Install .NET version 8.0
Ensure you have .NET v8.0 installed. Download both the desktop app x64 and the console app x64 versions from Microsoft here: https://dotnet.microsoft.com/en-us/download/dotnet/8.0/runtime
![image](https://github.com/user-attachments/assets/6348cfa2-ba53-41c4-a3ed-957d1803c190)

# Steam Configuration

## Supersampling
Disable supersampling in Steam/Oculus and in-game. Set the render resolution to 100% (or 1.0 in Oculus) in both global AND game-specific settings in SteamVR. Supersampling is inefficient and can cause performance drops in Skyrim VR.

   *If global setting is 150 and game specific is 125 you are really doing 125% of 150%, NOT good*

**Note:** If you join the Discord and complain about performance while using more than 100% render resolution, you will be shamed.

## Disable the Steam Overlay
The Steam Overlay can sometimes cause issues with Skyrim VR. However, disabling it will prevent you from earning achievements enabled by the engine fixes mod.

To disable the overlay:

Right-click the game in your Library and select Properties.
Go to the General tab.
Uncheck the "Enable the Steam Overlay while in-game" checkbox.
Disabling the overlay means no achievements.
  ![image](https://github.com/user-attachments/assets/0cb1a481-5fa2-4235-8586-b43d577613b2)

## Set the Game Language to English
Wabbajack will fail unless SkyrimVR is installed in English

To set the language:

Open Steam Properties for Skyrim VR, go to Language tab, and select English.
![image](https://github.com/user-attachments/assets/2aefd91b-8896-43ce-93ec-457e888aea76)
![image](https://github.com/user-attachments/assets/d7e1d963-acda-4c5f-a6ff-34526e3aec8d)

# Clean Skyrim
Skip this step if you haven't installed Skyrim VR yet.

 1. Open Steam, right-click "Skyrim VR", select Properties > Local Files > Browse.
 2. Uninstall the game.
 3. Delete all files related to Skyrim.
 4. Open Windows Search, paste %LOCALAPPDATA%, and delete the Skyrim VR folder.    
   ![image](https://github.com/user-attachments/assets/0a6d2193-9435-489e-83c3-3ed593e0414a)

 5. Delete SkyrimVR folder in Users\YOURNAME\Documents\My Games\.
 
   ![image](https://github.com/user-attachments/assets/fbce7511-9a76-448d-9fa2-5b6b46886047)

# Install Skyrim

Make sure Skyrim is uninstalled through Steam. If not, follow the cleaning steps above.

   Install Skyrim VR to a new Steam library folder (e.g., C:\SteamLibrary). DO NOT use common folders like Desktop, Downloads, or Program Files(including x86).

If needed:
* Follow [this guide on how to create a Steam Library folder elsewhere](https://help.steampowered.com/en/faqs/view/4BD4-4528-6B2E-8327).

* If you only have one drive and Steam doesn’t allow a second library on C:, use [this tool](https://github.com/LostDragonist/steam-library-setup-tool/wiki/Usage-Guide) to add library folders.

You don’t need to set the new folder as the default location. Simply having a new location is enough.

When installing Skyrim VR, select the newly created folder from the drop-down menu.

# Start Skyrim

Start the game and exit once you're in the main menu. This ensures that tools in Mod Organizer, included with FUS, can find the Skyrim VR folder.

# Install Wabbajack

Download the latest release of Wabbajack from [here](https://www.wabbajack.org/#/) and place the `Wabbajack.exe` file in a working folder. **Do not** use common folders like Desktop, Downloads, or Program Files. It's best to create a Wabbajack folder near the root level of your drive, like `C:\Wabbajack`. Then run the executable. Windows may show a warning; click "more information" and then "run anyway" as Wabbajack is a trusted open-source project.
