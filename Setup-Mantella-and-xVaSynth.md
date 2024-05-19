# Requirements for the AI mods
For Mantella to work we need a few things set up.
1. xVaSynth - Contains voice files and lip animations
2. Mantella Program - Connects your voice with the NPCs using GPT and other ML models.
3. Mantella Spell - Lets you decide when to trigger to Mantella function in game.

All of these 3 mods must be active for the mod to work. In FUS and Auriel's Dream we will only support the use of GPT. If you want to use local models instead, then you can try this out but we will not give advice this as the performance will heavily depend on your hardware and not something we can replicate.

We will assume you have already aquired your OpenAI GPT API key, as we do not wish to guide users on this. It involves payments and the setup on the OpenAI pages may change. Google "How to get OpenAI GPT AI key" and follow instructions from there if you need to get one.

## Step 1 - Insert your GPT key into the Mantella file
As seem in the screenshot, just pase in your GPT key. Make sure there is no trailing spaces at the end of the key.
Double click on "Mantella Software" in MO2, that will open a new window. Here you can see a file named "GPT_SECRET_KEY.txt", right click on this and click "Open". This will then open in the text editor you have set up. In here, paste in your GPT key, save and close the file.
![GPT Key](https://github.com/Kvitekvist/FUS/blob/main/Mantella/GPT%20Key.png?raw=true)

## Step 2 - Activate the 3 mods
Activate the three mods we mentioned in the intro in the "AI Mods" category.
![AI Mods](https://github.com/Kvitekvist/FUS/blob/main/Mantella/AI%20Mods.png?raw=true)

## Step 3 - Reinstall xVaSynth with MEREGE option
Unfortuntly we have not yet found a solution to bypass a wabbajack issue with installing this correctly for users, so some extra steps are required.

### 3.1 Reinstall xVaSynth (with MERGE option)

Follow these steps very very carefully. Do not mess up step 7.
![Reinstall main app](https://github.com/Kvitekvist/FUS/blob/main/Mantella/Reinstall%20Main%20App.png?raw=true)

1. Tick the "Hidden Files" box so it becomes blue.
2. Search for "main app", that should now display 1 item.
3. Right click on it and choose "Install".
4. A Window will pop up. Here you must right click where it says "3.0.0" and choose "Set as <data> directory"
5. Click OK.
6. Click ignore on the popup that says "This mod was probably NOT setup correctly". We have done it correctly.
7. Most important step, choose the "Merge" option. If you by accident choose "Replace" then you will loose all the voice files and you will need to reinstall the modlist then start setting up this from scratch.

### 3.2 Reinstall xVaSynth patch (with MERGE option)
Follow these steps very very carefully. Do not mess up step 5.
![Install patch](https://github.com/Kvitekvist/FUS/blob/main/Mantella/Install%20xvasynth%20patch.png?raw=true)

1. Search for "v3.0.2", that should now display 1 item.
2. Right click on it and choose "Install".
3. A window pops up, just press OK.
4. Another window pops up, press ignore.
5. Most important step, choose the "Merge" option. If you by accident choose "Replace" then you will loose all the voice files and you will need to reinstall the modlist then start setting up this from scratch.

# Now all the risky things are done, and just a few more easy steps to go.

## Step 4 - Configure xVaSynth
After having reinstalled xVaSynth, you now need to configure it.
1. Double click on xVaSynth
2. Right click on xVaSynth.exe and choose "Execute with VFS"
3. Press "Esc" on the keyboard to get rid if the popup.
![xVaSynth Welcome](https://github.com/Kvitekvist/FUS/blob/main/Mantella/vasynth%20welcome.png?raw=true)

4. Click on the æ icon in the top right

![æ](https://github.com/Kvitekvist/FUS/blob/main/Mantella/vasynth%20%C3%A6.png?raw=true)

5. Now click on CMUDict in the top left.

![CMUDict](https://github.com/Kvitekvist/FUS/blob/main/Mantella/vasynth%20cmudict.png?raw=true)

6. Next, click on the "Enable all" option in the bottom left.

![Enable all](https://github.com/Kvitekvist/FUS/blob/main/Mantella/xvasynth%20enable%20all.png?raw=true)

7. Click save in the bottom right.

![Save1](https://github.com/Kvitekvist/FUS/blob/main/Mantella/xvasynth%20save1.png?raw=true)

8. Press Close on the popup, then press Esc on the keyboard to close the æ window.

![Close1](https://github.com/Kvitekvist/FUS/blob/main/Mantella/xvasynth%20close%201.png?raw=true)

9. Click on the jiggsaw icon in the top right (Plugins).

![Plugins](https://github.com/Kvitekvist/FUS/blob/main/Mantella/xvasynth%20plugins%20icon.png?raw=true)

10. Now tick the checkbox to enbable ".lip and .fuz file maker"
11. Click apply in the bottom right.

![Enable all plugins](https://github.com/Kvitekvist/FUS/blob/main/Mantella/xvasynth%20enable%20plugins.png?raw=true)

12. Press Close on the new popup, then press Esc on the keyboard to close the Plugins window.

That is all the required setting complete. You can now close the program.


# Now, everything is installed and ready to use.