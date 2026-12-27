![Linux Hammer Launcher](./assetssrc/hammerlauncher_logo_darkmode.png)

A launcher, installer and updater for [Hammer++](https://ficool2.github.io/HammerPlusPlus-Website/index.html) & [Tools++](https://ficool2.github.io/HammerPlusPlus-Website/tools.html) (VBSP++, VVIS++, VRAD++) on Linux, for many different Source Engine games.

Created by ![endercatcore icon](./assets/buttonicons/credit_end.png)[EnderCatCore](https://endercatcore.neocities.org) & ![tamasina icon](./assets/buttonicons/credit_tam0.png)[Tamasina](https://tamasina.com).

<details>
<summary>Screenshots</summary>

![A screenshot of Hammer++ for TF2 running on Linux using Linux Hammer Launcher](./assetssrc/screenshot1.png)
![A screenshot of Hammer++ for TF2 running on Linux using Linux Hammer Launcher](./assetssrc/screenshot2.png)

</details>

## Requirements
- Wine *(while LHL automatically installs Wine 9, Wine is still required on your system for it to work properly)*
- Winetricks
- Zstd
- Python 3
- At least 4 GB of free disk space for initial setup

You can install the required dependencies on Debian-based distros by running these comamnds:
```
sudo apt update
sudo apt install wine winetricks zstd python3
```
For Fedora-based distros:
```
sudo dnf update
sudo dnf install wine winetricks zstd python3
```


Please note that immutable distros (such as SteamOS and Bazzite) will most likely **not** work with Linux Hammer Launcher. You can try, but don't be surprised if it won't launch or run correctly. 

## Game support
| Game | Works with Hammer++? | Has update detection? | Sets up Tools++? | Launches game on compile? | Launches map on compile? |
| :--- | :--: | :--: | :--: | :--: | :--: |
| Half-Life 2 | Yes | Yes | No | Yes | Yes |
| Half-Life 2: Episode 1 | Yes | Yes | No | Yes | No | 
| Half-Life 2: Episode 2 | Yes | Yes | No | Yes | No |
| Half-Life 2: Deathmatch | Yes | Yes | Yes | Yes | No |
| Half-Life: Deathmatch Source | Yes | Yes | Yes | Yes | No |
| Team Fortress 2 | Yes | Yes | Yes | Yes | No |
| Portal | Yes | Yes | Yes | Yes | Yes |
| Portal 2 | Yes | Yes | No | Yes | Yes |
| Garry's Mod **(x86-64 branch ***ONLY***)** | Yes | Yes | **NO** ([More info](https://github.com/EnderCatCore/linuxhammerlauncher/issues/11)) | Yes | Yes | Yes |
| Day of Defeat: Source | Yes | Yes | Yes | Yes | No |
| Left 4 Dead | **NO** | N/A | N/A | No | No |
| Left 4 Dead 2 | Yes | Yes | No | Yes | Yes |
| Counter-Strike: Source | Yes | Yes | Yes | Yes | No |
| Black Mesa | **NO** | N/A | N/A | No | No |

Any games that do **NOT** support Hammer++ MUST have the "Use vanilla Hammer in setup" option enabled or else it will not work.

If a game that supports launching on compile doesn't launch, it may be due to your Steam client being installed using Flatpak or that LHL couldn't find Steam.

---

If a game is not listed here, you can still try setting up Hammer/Hammer++ for it.
Don't be suprised if Hammer/Hammer++ does not run though.

## Running Linux Hammer Launcher
Go to [Releases](https://github.com/EnderCatCore/linuxhammerlauncher/releases/latest) and download the latest zip, and extract the zip anywhere.
Then give the Linux Hammer Launcher binary executable permissions, then open it to start the launcher.

If you can't change executable permissions using your file manager, try running this command in the LHL folder.

```
chmod +x ./Linux\ Hammer\ Launcher
```

## Running Linux Hammer Launcher from source
If you can't run Linux Hammer Launcher's binary version for any reason, or you want to modifiy LHL, or you're using a system that isn't x86-64... you can run it from source.

### Prerequisites
Debian-based distros:
```
sudo apt update
sudo apt install git wine winetricks zstd python3 python3-tk python3-requests python3-pip
```

Fedora-based distros:
```
sudo dnf update
sudo dnf install git wine winetricks zstd python3 python3-tkinter python3-requests python3-pip
```

### PIP Dependencies
If you want the Browse button to work during Hammer setup, you also have to install crossfiledialog.
```
python3 -m pip install crossfiledialog
```

### Using Linux Hammer Launcher from source
```
git clone https://github.com/EnderCatCore/linuxhammerlauncher.git
cd linuxhammerlauncher
python3 ./hammer_launcher.py
```

## Setting up a Hammer/Hammer++ instance
**BEFORE SETTING UP ANY GAME, YOU MUST LAUNCH IT ON STEAM AT LEAST ONCE FIRST! USING FRESH INSTALLS OF GAMES CAN CAUSE ISSUES.**

**IF YOU'RE MAPPING FOR THE ORIGINAL LEFT 4 DEAD OR BLACK MESA YOU MUST ENABLE THE VANILLA HAMMER OPTION IN THE SETTINGS BEFORE SETTING THEM UP!** 

**GARRY'S MOD REQUIRES THE x86-64 BRANCH TO BE ENABLED IN STEAM!**

You can set up a Hammer/Hammer++ instance by pressing the *Set up Hammer* button.

You will then be prompted to enter the game directory of the game you want to make maps for. You can do this by hitting the "Browse" button. If the "Browse" button doesn't work, you can copy and paste the path to the game into the textbox instead.

If you're not already using Proton for a game, you'll need to enable Proton for that game **temporarily** in Steam. This is so required files for Hammer to work is available.

To do that, right-click on the game in your library and select *Properties*, then choose *Compatability* in the popup dialog, then enable the checkbox for forcing Steam Play, and finally set the dropdown to any Proton version.

Once you do so, close the popup and click on *Update*. Linux Hammer Launcher will automatically continue setup when it detects the needed files.

**NOTE:** If you're setting up Portal 2, Left 4 Dead or Left 4 Dead 2, you'll be also required to download the authoring tools for that game.
You can download and install the authoring tools for your game in Steam by searching for it in your library. 

If you're using a supported game, all setup from this point should be automatic. Hammer will auto launch itself at some points to help set itself up.

If not, you'll need to manually download Hammer++ (and Tools++ if your game supports it) for your game from the [Hammer++ website](https://ficool2.github.io/HammerPlusPlus-Website/) and install it yourself by copying it into the bin (and binwin folder if it's there.)

Once Linux Hammer Launcher is done setting up, you can safely disable Proton by following the steps you did before for enabling Proton, but this time *disabling* the checkbox for forcing Steam Play.
 
You can now launch the Hammer/Hammer++ instance for your game. If an update is available for that Hammer++ instance, you will be asked if you want to install it. You can disable update prompts in the Settings.

## Deleting a Hammer/Hammer++ Instance
**WARNING!!! DELETING A HAMMER INSTANCE WILL COMPLETELY REMOVE EVERYTHING RELATED TO HAMMER++ AND DELETE THE ENTIRE BINWIN FOLDER USED BY LHL FOR THAT GAME. USE WITH CAUTION!**

If you're having any issues with a Hammer/Hammer++ instance, you can delete it entirely.

To do so, select the *Delete Hammer* button on the main menu. Linux Hammer Launcher will then enter Delete Mode.

Once you select any Hammer/Hammer++ instance, a popup will ask you if you want to delete that instance. If you're 100% sure, select *Continue*. Linux Hammer Launcher will automatically delete that instance for you.

You can then select *Exit Delete Mode* to return to the main menu.

## Changing Settings

If you'd like to change some settings in Linux Hammer Launcher, you can do so by pressing the *Settings* button on the main menu.

---

| Setting | Options *(default marked in ***BOLD***)* | Only used during setup? |
| :--- | :---: | :---: |
| Use vanilla Hammer in setup | Yes/**NO** | **YES** |
| Disable Hammer++ update check | Yes/**NO** | No |
| Use 'mapsrc' folder instead of 'maps' folder | **YES**/No | **YES** |
| Use System Wine | Yes/**NO** | No |
| Disable Linux Hammer Launcher update check | Yes/**NO** | No |
| Current Theme | **VGUI**, SFM | No |

- Use vanilla Hammer in setup: If you don't want to use Hammer++, you can enable this to use the stock version of Hammer already included with your game. Please note that using this on games that already support Hammer++ is **not recommended** and you may run into issues.
- Disable Hammer++ update check: If you want to stay on a specific Hammer++ version, you can enable this to launch Hammer++ instances without being asked to update. **This applies to all instances of Hammer++, but not Linux Hammer Launcher itself.**
- Use 'mapsrc' folder instead of 'maps' folder: If you prefer your default VMF location to use the *maps* folder instead of the *mapsrc* folder, you can enable this before you set up a Hammer instance. **Disabling this may cause issues for some games.**
- Use System Wine: If you don't want to use Linux Hammer Launcher's built-in Wine, enable this to use your system's Wine binaries. **You will run into issues when using your system's Wine binaries, but it is usually required for non x86-64 systems.**
- Disable Linux Hammer Launcher update check: If you don't want Linux Hammer Launcher to check for the latest version, you can enable this to open Linux Hammer Launcher without being asked to update. **This does not disable Hammer++ update checking.**
- Current Theme: Click on this to swap between the VGUI or SFM theme. 

---

Once you're done changing things to how you like, you can select the *Back* button to return to the main menu.

## Troubleshooting
- If a recent game/Hammer++ update broke that game's Hammer instance, you should try running the setup for your game again. **Make sure to enable Proton (and use the correct branch for Garry's Mod) for your game before running setup again, or else the game's files won't be properly be copied to binwin!**
- If a Hammer++ instance isn't properly updating, you might have to manually update it. Make sure to copy the contents of the zip into the binwin folder as well, if it exists.
- If Hammer++ is crashing on launch, it might be worth deleting the wineprefix LHL uses in ~/.config/linuxhammerlauncher/prefix. **You ***MUST*** run setup for a game again before launching the Hammer++ instance.**
- If Linux Hammer Launcher's appimage isn't working, it may be because you overwrote/merged the old release with the new one. You must delete the old release (_internal folder & Linux Hammer Launcher.appimage) if you are putting the new release in the same folder. If that doesn't fix it, try cloning the repository and run LHL from source.
- If your Hammer instances are having rendering issues or not launching correctly, make sure Use System Wine is off (if using a x86-64 system).
- A fix for your issue may not be in a release yet. Try cloning the repository and running LHL from the source code.
- If you are using a system that isn't x86-64, make sure that Wine is installed, and Use System Wine is enabled. **The releases are only for x86-64 systems, so make sure to run LHL from source. Hammer/Hammer++ is likely to crash and/or freeze on non x86-64 systems.**

If these steps don't work, please create an issue and tell us which game you're using LHL with alongside your issue. If you're using a non x86-64 system, please include that in your issue. **If we can't figure out how to fix something, we won't be able to provide support. We cannot guarantee that we can fix every issue. If you have a fix for an issue, feel free to open a pull request.**
