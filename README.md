# CabDeck: CarPlay-style screen & GPS for Euro Truck Simulator 2

A free CarPlay-style infotainment screen on your truck's own display: live GPS, toll and roundabout alerts, Spotify and other music, a simulated phone and Discord buttons. It is a plugin, so there is no mod to activate, and it is made to work with any map. For ETS2 1.62.

**[Download CabDeck](https://github.com/agustinfolla/CabDeck/releases)** (get the ZIP, not "Source code")

This is a beta. Guides: [Español](LEEME.txt) · [Português](LEIAME.txt)

Found a problem? [Open an issue](https://github.com/agustinfolla/CabDeck/issues) with your truck, your map and `CabDeck.log`.


## Screens

Own design for each truck brand. These are the plugin's real screens with sample data, not in-game screenshots.

**Home**
![Home screen for each brand](images/home.png)

**Navigation and route alerts** (sample map; in the game you see its own GPS)
![Navigation screen for each brand](images/navigation.png)

**Music**
![Music screen for each brand](images/music.png)

**Phone**
![Phone screens for each brand](images/phone.png)

## Requirements
- Windows 10 or 11, 64-bit.
- Euro Truck Simulator 2, 64-bit, DirectX 11. Tested on version 1.62.

## Install
1. Close the game.
2. In Steam: right click Euro Truck Simulator 2 > Manage > Browse local files.
3. Go to  bin\win_x64  and open the  plugins  folder. Create it if it is not there.
4. Copy  CabDeck.dll  into it (only that file).
5. Start the game and accept the "advanced SDK features" notice.


## Update
Close the game and replace the file.

## Uninstall
Close the game and delete CabDeck.dll, CabDeck.ini, CabDeck.log and the
CabDeck_gps folder. Nothing else is left behind.

## Controls
- Gamepad: L1 + R1 opens the control, d-pad moves, Cross selects, Circle exits
  (Xbox: LB + RB, A and B). Steam Input must be enabled.
- Keyboard and mouse: F8 opens and closes the control; use the mouse to select.
- Shift + F8 hides or shows the tablet.

## Features
- Navigation: the game's GPS on a big screen, with zoom and terrain of the road driven.
  It uses the game's own picture, so it does not depend on which map you play.
- Route alerts up to about 10 km ahead (GPS kilometers): tolls, roundabouts, borders, ferries,
  workshops and rest areas.
- Music: shows and controls what is playing in Spotify, your browser and other apps.
- Simulated phone: dispatch, workshop, customer and home talk to you using real trip data.
- Microphone and deafen buttons for Discord.
- Climate with sound (cosmetic), cabin light, trip and truck data.
- Own designs for Scania, Volvo, DAF, MAN, Mercedes-Benz, Renault Trucks and IVECO.
- English, Spanish and Portuguese: Screen > Language.

## Trucks
- Modern trucks: it shows on the truck's own display.
- Other trucks: a small tablet you can move: Screen > Adjust the tablet.
- Not where you want it? Screen > Try the next screen.

## Discord (optional)
1. In Discord: Settings > Keybinds > Add a Keybind. Action: Toggle Mute.
2. Open "Discord setup.cmd", choose 1 and click "Record Keybind" in Discord. Wait 10 seconds.
3. Repeat with the Toggle Deafen action and option 2.

## Convoy and multiplayer
- Convoy: other players do not need it; only you see it.
- TruckersMP: do not use it without asking their support first. We don't know if it is allowed.

## Troubleshooting
- Nothing shows up: check the file is in bin\win_x64\plugins, not win_x86.
- The game closes while starting: open it again. After two in a row the plugin turns itself off once.
- It closes with other plugins that draw on screen: try disabling the Steam Overlay for ETS2
  (right click the game > Properties > General).
- Wrong or missing alerts: some maps change the GPS icons.
- Antivirus warning: it has no paid Windows certificate and it draws inside the game. Download it only from the
  official page and compare the published SHA-256.
- To report a problem: send CabDeck.log, your truck, your map and a screenshot.

## Protection
- The file is signed: if someone modified it or it got damaged, it does not load. Get the official one.
- Settings are changed on the screen. If CabDeck.ini is edited, they go back to the defaults.
- Free to use, but not to modify, sell or re-upload. See LICENSE.txt.

## Privacy
It sends nothing over the internet. In its folder it keeps the settings, a log and up to 12 GPS
pictures per session, used to fix the alerts.

Independent project. Not affiliated with SCS Software, Apple, Discord, Spotify or the truck makers. CarPlay is a trademark of Apple Inc.
Use at your own risk.


## Checksums (0.20 beta)

- ZIP: `93cda215f7e02d3465a23f691b1e55ae389f33aa7de8d6adf76a66b21d6ab260`
- DLL: `cc85918c819b94ea9c1b0183bc3d31234e17cd163b1637c5462584da30b2e764`
