# What changed

## Savage Loader 1.7.0

- **Host with certain mods.** A new button in Multiplayer > Host a game. It lists every mod on your PC with a switch, so you can leave out the big ones before you host. The others stay off until you press All back on in the main menu or start the game again. Your MODS page stays as it is.
- **Mods you got from hosts.** Back on the main menu after somebody else's game, a list shows what you downloaded for it. Keep what you like, delete the rest from your PC.
- **Pick what you send.** F2 as a guest shows your mods with a switch each. Only the ones you switch on are offered to the host.
- **Revert to last version.** A new button on the main menu lists the older versions of the loader and switches to the one you pick.
- When an update is offered, the question lists what is new and what was fixed.
- Joining players are no longer asked to get Workshop mods that the host has switched off.

## Savage Loader 1.6.1

- **Full speed.** Below 60 fps the game went into slow motion: you walk, drive and dig slower than you should. Now it keeps its right speed down to about 30 fps. It has a switch in Mods & plugins.
- The FPS meter (F3) shows the game speed. 100% is right, less is slow motion.
- It cannot make a frame faster: when a mod or a map takes more time than your PC has, the game is still slow.

## Savage Loader 1.6.0

- **Loose dirt limit.** Lots of loose dirt is what slows big jobs down most. When the game gets slow, dirt lying still now turns back into solid ground sooner, and the game does less work on the rest. No dirt is taken away. When the game runs well again, everything goes back to normal.
- **Smoother frames.** A late frame is shown right away instead of waiting for the screen's next beat.
- **FPS meter** on F3: frame rate, longest frame, loose dirt, and the slowest mod. The key can be changed in `mod_configs\mod_loader.ini`.
- The first two have a switch in Mods & plugins.
- Each player's game handles its own dirt, so everybody in the lobby should update.

## Savage Loader 1.5.1

- The Mods & plugins list is black and white now, and every mod and plugin has an on and off switch.
- A switch that needs a restart shows the new setting right away, and the list says to start the game again.

## Savage Loader 1.5.0

- The loader updates itself. When a new version is out it asks on the main menu, downloads it, checks its signature, and starts the game again. The version you had stays as version.dll.old.
- Turn it off with loader updates = false in mod_configs\mod_loader.ini.
- Everybody has to install this version by hand once. After that, updates come by themselves.

## Savage Loader 1.4.1

- The lobby key is F2 now. F8 is the game's own key for a debug dump, so every press also froze the game for a moment and saved a dump. A settings file that still says F8 is changed to F2 at the next start.
- When a guest offers mods, the question opens by itself on the host's screen. No key is needed.
- Fixed: "its list did not arrive (0 of ...)". A guest keeps the offer until the host has answered, tells the host again until it was heard, and the host asks again for anything that got lost on the way.
- The log says which version of Savage Loader the other player has.

## Savage Loader 1.4.0

- Outfits are taken out: the outfits folder, the F6 list and Savage's Custom Outfits. An old plugins\savage_outfits is no longer loaded or shared and can be deleted, like the outfits folder.
- Fixed: a guest who joined again while the host had not answered yet took the offered mods back, and the host saw "The mods did not arrive".

## Savage Loader 1.3.2

- Fixed: a guest's offer was lost when the guest took more than three minutes to press Offer, and could never be made again.
- A guest can press the lobby key (F8) at any time to offer mods and outfits to the host again. Both sides are told when an offer did not arrive.

## Savage Loader 1.3.1

- Fixed: joining asked for the same mods again after every restart when Windows refused to load one of them. They are left out now and the join goes on.
- The list says when Windows' app control or the antivirus blocks a mod.

## Savage Loader 1.3.0

- Outfits: a new outfits folder. Drop a zip in, start the game, press F6 (plugin Savage's Custom Outfits 3.0, included).
- The folder has a guide that an AI can follow, an example, and the game's body as a model to work on. Outfits can be colours, pictures, or 3D models (.obj); the loader adds the skeleton.
- Everybody sees what the others wear, also who joins later. Missing outfits are downloaded before joining, from anybody, because there is no program code in them. A guest can ask the host to let an outfit in.
- Outfits do not count when the game compares its data with the host's: different outfits no longer keep players from joining.
- SDK version 6: Tell and Told (short texts between the players' plugins), Outfits and Outfit.


## Savage Loader 1.2.1

- "Host a game" on the Multiplayer sheet: friends only, public or locked, the name, the passcode, and HOST / HOST NEW.
- DLLs are checked before they run and when they are downloaded: by the PC's antivirus, and for things a mod rarely needs. The player is asked about those; what the antivirus flags is blocked.
- The key for waiting questions and for who can join is F8 now (lobby key). F7 was taken by another mod.
- The Workshop is not asked again for an item Steam already has.

## Savage Loader 1.2.0

- Multiplayer sheet on the main menu: games of Steam friends, public and locked games, joined without opening Steam.
- The host chooses who can join: friends only (default), public, or locked with a passcode. F7 changes it while playing.
- Mods are compared and downloaded before the game connects, with a progress bar. "Restart and join" starts the game again and goes back to the host.
- Workshop machines are subscribed to and downloaded in the background, for joiners and for what guests bring. No Workshop page opens.
- Every message is drawn inside the game. In a site, a question waits as a note until F7 is pressed.
- Connections go through Steam's relay servers only ("relay only"), so players do not see each other's IP address.
- A game hosted as "friends only" no longer lets in strangers with an invite link.

## Savage Loader 1.1.2

- A mod the host runs that you have switched off is switched on again when you say yes, without a download.
- A window shows the download and says not to close the game before it is through.

## Savage Loader 1.1.1

- Fixed: who joined through a Steam friend was never offered the host's mods. The game then connects to the host without entering the lobby; the loader now goes by that connection.
- Players the game turns away ("your game data differs from the host's") are offered the mods they lack, and told which of their own the host does not run.
- Fixed: `.skin` files of a mod were left out when it was shared.
- The host's log names the mods everybody needs to have.

## Savage Loader 1.1.0

- Fixed: loader mods of the host were never offered to who joined. The game leaves the Steam lobby the moment it knows the host; the loader now works with that.
- New: a guest can bring mods, plugins and machines into the host's game. The host is asked, and they load at the host's next start.
- Both sides need 1.1.0 for sharing.

## Savage Loader 1.0.1

- Fixed: the game could crash when a map loads, most often when hosting. Guarded memory reads were not guarded in the 1.0.0 build.
- The log of the start before is kept as `mods/modloader.prev.log`.

## Savage Loader 1.0.0

Based on Dirt Town Mod Loader 4.1.3 (veilednet), with the mod list of the Dirt Town Community Loader 4.0.12 (Fabinext), both MIT. The numbers below this entry are theirs.

- A `plugins` folder next to `mods`: a plain DLL, a folder or a zip. A plain DLL needs no mod.toml and loads while the game runs.
- The list on the main menu switches mods and plugins on and off.
- A plugin that stops the game twice while it loads is switched off.
- Auto update: support for new game builds is downloaded as addresses, checked against the game's bytes, used at the next start.
- Mod sharing: who joins a lobby can download the host's loader mods.
- Supports the game builds, F10 menu and SDK (API v5) of Dirt Town Mod Loader 4.1.3.

