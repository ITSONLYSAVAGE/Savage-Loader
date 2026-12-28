![Savage Loader: 8 player multiplayer, unlimited modding](images/header.jpg)

# Savage Loader

A mod loader for **Dirt Town**. Play with up to 8 people, run plugins, and share mods with the friends who join you.

Made by **Savage**, TikTok [@\_onlysavage\_](https://www.tiktok.com/@_onlysavage_)

**[Download Savage Loader 1.7.0](https://github.com/ITSONLYSAVAGE/Savage-Loader/raw/main/download/Savage_Loader_for_Friends.zip)** (zip, with an install guide) · [What changed](CHANGELOG.md) · [Report a problem](https://github.com/ITSONLYSAVAGE/Savage-Loader/issues)

> Unofficial. Not made or supported by the developers of Dirt Town.

## What it does

- **Lobbies for 8.** 8 players instead of 4. The game itself has 8 player slots, so 8 is the limit.
- **Multiplayer menu.** See friends' games and public games, join them, or host your own: Friends only, Public, or Locked with a passcode.
- **Mods come along.** Before you join, the loader compares your mods with the host's and offers to get the missing ones.
- **Bring your own.** A guest can offer mods to the host. The question opens by itself on the host's screen.
- **Plugins.** Drop a DLL into `plugins`, even while the game runs. Switch mods and plugins on or off in "Mods & plugins" on the main menu.
- **Works with existing mods.** Runs mods made for the Dirt Town Mod Loader 4.1.3 and the Community Loader, folder or zip.
- **DLL check.** Before a DLL runs, your antivirus is asked, and the file is looked at for things a mod rarely needs.
- **Updates itself.** Asks you when a new version is out. It also downloads support for new game versions.
- **Host with certain mods.** Pick which mods are on before you host. Fewer mods load faster.
- **You choose what moves.** Send single mods to the host with F2, and keep or delete a host's mods after the game.
- **Go back any time.** Revert to an older version of the loader from the main menu.
- **No slow motion.** Below 60 fps the game itself slows down. The loader keeps you walking, driving and digging at the right speed, down to about 30 fps.
- **Faster with lots of dirt.** Big piles of loose dirt settle back into the ground sooner when the game gets slow. F3 shows an FPS meter.
- **Your IP stays hidden from other players.** Connections go through Steam's relay servers.

## Downloads

| File | For |
| --- | --- |
| [Savage_Loader_for_Friends.zip](https://github.com/ITSONLYSAVAGE/Savage-Loader/raw/main/download/Savage_Loader_for_Friends.zip) | **Most people.** The loader with a step by step install guide |
| [Savage_Loader.zip](https://github.com/ITSONLYSAVAGE/Savage-Loader/raw/main/download/Savage_Loader.zip) | The same loader without the guide |
| [Savage_Loader_Plugin_SDK.zip](https://github.com/ITSONLYSAVAGE/Savage-Loader/raw/main/download/Savage_Loader_Plugin_SDK.zip) | People who make plugins |

The `updates` folder is for the loader itself. You do not need anything from it.

## Install

1. Close Dirt Town.
2. Download [Savage_Loader_for_Friends.zip](https://github.com/ITSONLYSAVAGE/Savage-Loader/raw/main/download/Savage_Loader_for_Friends.zip). Right-click it > Properties, and tick **Unblock** if the box is there. Then unzip it.
3. In Steam, right-click Dirt Town > Manage > Browse local files.
4. Open the folder "COPY THESE INTO DIRT TOWN" from the zip. Copy `version.dll` and the `plugins` folder from it into the game folder, next to `dirttown.exe`. Already have a `version.dll` from another loader? Rename it to `version.old` first.
5. Start the game. The main menu says "Savage Loader 1.7.0 loaded".

Everybody who plays together should have the same version.

## Updates

When the game starts, the loader looks at this page for a newer version and asks: **Update** or **Not now**. Nothing is changed without your yes.

- Every update is signed. A file that is not signed with Savage's key is refused, even if it is on this page.
- The version you had stays next to the new one as `version.dll.old`. To go back, delete `version.dll` and rename `version.dll.old` to `version.dll`.
- Turn it off with `loader updates = false` in `mod_configs\mod_loader.ini`.
- Versions before 1.5.0 cannot update themselves. Install 1.5.0 by hand once.

## If Windows blocks it

`version.dll` has no Windows code signing certificate yet. Smart App Control on Windows 11 can refuse to load files like that, and then **the game does not open** while `version.dll` is in the folder.

- Delete or rename `version.dll` and the game opens again. Your saves are not touched.
- Smart App Control has no exception for a single file. While it is on, the loader may not run on that PC.
- Did your antivirus name a threat? Do not put the file back. [Open an issue](https://github.com/ITSONLYSAVAGE/Savage-Loader/issues) with the exact name it shows.

## Playing together

- **Join or host:** "Multiplayer" on the main menu. To host, pick a site on the job ticket first.
- **F2 in a game:** as the host, change who can join. As a guest, offer your mods to the host again.
- **Mods with a DLL** come from Steam friends only, and only when you tick the extra box. A DLL is a program: only take one from somebody you trust.
- **Mods you get** load the next time the game starts.
- **Kick or ban:** use the game's own player list.

## Where things go

| Folder | What is in it |
| --- | --- |
| `mods\` | mods, as a folder or a zip |
| `plugins\` | plugins: a DLL, a folder or a zip |
| `mod_configs\` | settings, one file per mod |
| `mods\modloader.log` | what loaded, what did not, and why |

## Settings

In `mod_configs\mod_loader.ini`:

| Setting | Default | What it does |
| --- | --- | --- |
| `lobby key` | `F2` | see "Playing together". Not F8 or F9, the game uses those |
| `lobby name` | `Dirt Town game` | what others see in the list |
| `loader updates` | `true` | look for a new Savage Loader |
| `auto update` | `true` | download support for new game versions (addresses only, never program code) |
| `share mods` | `true` | let players who join get your mods |
| `relay only` | `true` | connect through Steam's relay servers |
| `check mods` | `true` | look into DLLs before they run |
| `live plugins` | `true` | load plugins while the game runs |
| `spawner menu` | `F10` | the machine menu |

## Uninstall

Close the game. Delete `version.dll` and `plugins\player_limit.dll`. Your mods and saves stay.

## For mod makers

- [Savage_Loader_Plugin_SDK.zip](https://github.com/ITSONLYSAVAGE/Savage-Loader/raw/main/download/Savage_Loader_Plugin_SDK.zip) has everything for making plugins: an example, the header files and the guides.
- Mods made for the Dirt Town Mod Loader work as they are.
- `share = false` in `mod.toml` keeps your mod from being passed on to other players

## Credits

- **Savage**, TikTok [@\_onlysavage\_](https://www.tiktok.com/@_onlysavage_): Savage Loader
- **veilednet / keemm4**: the [Dirt Town Mod Loader](https://github.com/veilednet/DirtTownModLoader), which this is based on
- **Fabinext**: the Dirt Town Community Loader, which this is also based on
- **Omar Cornut**: [Dear ImGui](https://github.com/ocornut/imgui)

Free to use. License texts: [LICENSE.txt](LICENSE.txt).
