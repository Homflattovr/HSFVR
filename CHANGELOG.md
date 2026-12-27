# Changelog

## 0.6.2 (2026-12-27)

Three problems that players reported. Tested in the game on the flat screen with simulated controllers, not in a headset.

### Fixed
- Manipulation: after the skill worked, there could be no cursor and no way to give the order, unless your right hand still pointed at the person. Now the order step always starts: the game's cursor shows in the middle of your view, look at an object and press **A**. It also shows with the crosshair switched off in the game's settings. Tested in the mission "Sabotage": DeMarcus and the door, the guard and the fan.
- Other mods that read the controller (Starphone for example) saw D-pad presses when you only moved the left stick. They now see the same buttons as the game.
- Valve Index: the left stick click starts the sprint more reliably. A click just before the push, or a stick that drops back for a moment, no longer loses the sprint while you keep the stick pressed in.

### Good to know
- Manipulation can fail, the scanner shows the chance. A person on whom it failed cannot be manipulated again. That is the game's own rule.
- Right after the skill, the game can show a message that the person cannot or will not do that. You can still give the order.

### Not tested yet
- All of this in a headset, and the sprint with real Index controllers. If it still fails for you, please send your `vr_log.txt`.
- The Starphone mod itself. Only what other mods read from the controller was checked.

## 0.6.1 (2026-12-26)

Tested in the game on the flat screen with simulated hands, not in a headset. What could not be tested that way is listed at the end.

### New
- Surface map on the wrist: turn your left wrist toward you and touch **MAP** under the watch with your right index finger. The ground around you opens as a hologram in front of your chest, with places, objectives, your ship and your vehicle. Close a hand in it to move it, both hands to zoom and turn. Touch a place, then TRAVEL, then CONFIRM to fast travel. It follows the game's own rules for fast travel, and it works inside your landed ship too. F11 has a switch.
- Immersive Helmet, still **experimental: only for testing, not intended for gameplay**, and off by default:
  - The planet's temperature, name, oxygen, gravity and dangers are written on the left of the glass.
  - Frost grows from the edges of the glass in great cold. An open hand wipes it off.
  - Helmets are drawn with their real inside, and the joints between glass panels are thin.
- New slider "Hands Inward / Outward" in F11 > Controllers & Calibration > Hands and Arms.

### Fixed
- Very low frame rate and climbing graphics memory after opening a menu, mostly right after a workbench.
- The helmet stays on while you use the scanner and after it.
- Star map in the cockpit: it no longer switches itself off when another mod changes the game's landing function. A player reported this.
- Star map in the cockpit: when a jump cannot start because the grav drive has no power, the map says so.
- Hands moved twice when `sfvr_controllers.txt` has an offset line and you do the T-pose or press "Hands on My Controllers". If you did the T-pose on 0.6 with such a line, do it once more.

### Not tested yet
- All of this in a headset, first of all the surface map and the helmet.
- The new hand slider, and the offset line itself, in the game. Only their calculation was tested.
- Frost that comes by itself: in the test it was switched on by hand, not by a cold planet.
- The star map together with a mod that changes the landing function: tested without the real mod.

## 0.6 (2026-12-26)

Everything since 0.5. The author played most of it in the headset (Quest 3, Virtual Desktop). The last changes were only tested on the flat screen, see "Not tried in a headset yet".

### New
- Spaceship HUD: a joystick by your right leg, a center panel with speed, shield, hull and a key for each weapon, the health of each ship system on the power panel, and most of the game's own cockpit HUD hidden (F11 has a switch).
- Star map in the cockpit: the Map key opens a hologram that you touch and carry with your hands. It shows objectives, cities and your outposts. Jumps, travel and landings follow the rules of the game's own map.
- Cruise: three switches to flip before the Cruise key works (F11 has a switch), and an Autopilot key that flies to the marker you aim at.
- Immersive Helmet, **experimental: only for testing, not intended for gameplay**. Off by default, in F11 > HUD / Menu. On foot, where the suit is needed, you look out of the helmet you wear. Rain, snow and dust gather on its glass, and an open hand wipes them off.
- Hold B on foot to put the weapon away, and again to draw it.
- Roomscale: steps in your room walk the character, and walls stop you. The view recenters by itself once at the start.
- Rover: a red dot where the vehicle's gun shoots.
- Left trigger + right stick is the D-pad wherever nothing else uses it.
- Shorter delay between your head and the picture (F11 > Display, on).
- Experimental tab, everything off by default: even frame pacing, "Draw Only What the Lenses Show", and foveated shading, which moved there.

### Changed
- The HUD goes with your head on foot, so that it stays sharp when you turn. The main menu is much lighter to draw.
- The laser pointer is drawn for each eye and is there in the main menu too. The dark sheet behind six menus is gone.
- The hit marker hides together with the center crosshair.
- With a scanner open, the right stick click alone no longer opens photo mode: hold the left trigger with it.
- Foveated shading was on by default in 0.5. A setting that you already have is kept.

### Fixed
- Arms that looked too long after the T-pose calibration. The T-pose now moves the hands and the weapon onto your real palms and fits the arms to them. Do it once more to get this: without a new T-pose the hands stay where they were. New sliders in F11 > Controllers & Calibration > Hands and Arms.
- Brief flashes of the whole picture with DLSS, mostly indoors.
- The Manipulation skill: its order is aimed by looking, and the press that uses the skill no longer gives the order too.
- A press of B during a freeze could put the weapon away.

### Not tried in a headset yet
- Landing and jumping from the cockpit's star map: one landing and one jump were done on the flat screen.
- The new T-pose fit and the hand sliders.
- "Draw Only What the Lenses Show" after its last corrections (stars in the right eye, and blurry parts together with OFXR Bridge's foveated DLSS). Leave it off if anything looks wrong.

## 0.5 (2026-12-23)

Everything since 0.4.2. The author played it in the headset (Quest 3, Virtual Desktop) before the release, except for the default places of the panels, which were set afterwards from that session.

### New
- Spaceship HUD: holographic controls around the pilot seat. Take the throttle by your left leg with a grip and push or pull it. Touch the panel on your right with a fingertip to share the ship's power, with a plus and a minus for each system. The keys on your left are boost, cruise, scanner, star map, dock and repair.
- F11 > HUD / Menu > Spaceship HUD has the switch, the place of each part and buttons to put them back.
- Free arms in the pilot seat: your arms follow your controllers instead of the game's seated pose. Your arms and the panels are locked to the cabin, so they stay in place when the ship turns.
- Powers by gestures of the empty left hand: palm push, palm lift, palm down and fist pull. The palm push uses the power selected in the game. The three others do nothing until you give each one a power in the new Powers tab of F11, where you can also practise.
- When the game refuses a power, a line on the HUD says why, with the energy left.

### Changed
- While the Spaceship HUD is shown, holding the left grip no longer starts cruise mode: use the Cruise key. With the Spaceship HUD switched off, the left grip works as before.
- The view no longer leans by itself into the ship's turns.
- Scanner gesture: the hand must be right at the ear. A fist raised beside the head could open the scanner before.

### Fixed
- Valve Index controllers: sprinting that stopped at once. The stick's click can drop out while you push the stick, and the game takes its return as a second click. That is the likely cause of a player's report. The player has not confirmed the fix yet.
- A weapon that was drawn before you sat down in a seat or a vehicle, or used a workbench, is drawn again afterwards. It could be missing from your chest.
- The world behind a menu that leaned to one side, seen at a research station. The cause is likely, not proven.
- `vr_log.txt` has new lines about the stick click and sprinting, and about the graphics memory of the game and of other programs.

## 0.4.2 (2026-12-23)

One fix, for players whose graphics memory still filled up with 0.4.1. It was tested on the flat screen only.

### Fixed
- Graphics memory that kept growing each time a menu was used, with DLSS at high headset resolutions. The game does not free large pieces of DLSS memory (above 128 MB), and 0.4.1 frees the DLSS memory of menus often, so about 1.5 GB was lost each time on a Pimax Dream Air with preset L. These pieces are now really freed. In a test at that headset's picture size, memory came back to 8.9 GB after each of three menu rounds, where it had climbed to 14.7 GB before. The player has not confirmed it yet.

## 0.4.1 (2026-12-23)

A small update for a memory problem that a player reported. It was tested on the flat screen only.

### Fixed
- Graphics memory filling up in the menus with DLSS, on headsets whose picture width is not a multiple of 8. Each 3D view in a menu took its own DLSS memory, about 2 GB each on a Pimax Dream Air, until the game slowed to a crawl. These views no longer use DLSS, as was already the case on a Quest 3. The player has not confirmed it yet.
- When the graphics card is nearly full, the DLSS memory of closed menus is given back after 10 seconds instead of a minute.
- The world no longer shows for a moment between a question box (fast travel, for example) and the loading screen. Other short flashes around loading can remain.

### Changed
- Flashlight gesture: the hand must be right at the headset, within about 22 cm in front of your eyes. It was 40 cm.

## 0.4 (2026-12-22)

Everything since 0.2.3. The build was played for an hour in the headset (Quest 3, Virtual Desktop). Many of the changes were otherwise tested on the flat screen only.

### New
- Weapon recoil: the weapon kicks up and back in your hand at each shot and settles again. Your view does not move. Both hands on the weapon make it weaker, and each kind of weapon has its own strength. F11 > Weapons & Gestures has the switch and the strength.
- Healing by hand: a med pack hangs on the right side of your chest. Take it with a grip, pull it off and press it on your other forearm or on your chest. The used pack drops to the ground. At full health it is not used.
- Let go of a held object over your shoulder or behind your lower back to loot it.
- The scanner gesture (grip at an ear) also works in the rover and in the pilot seat.
- Outpost building from above: a ring shows where you point.
- Experimental tab in F11 with quad-view foveated DLSS, off by default. Each eye is upscaled as a sharp centre and a lighter whole view. It can lower the cost of DLSS at headset resolution, and it can cost more at low resolutions: the tab shows both times. Known problem: short flashes were seen around loading screens with it on.

### Better
- HUD and menus go to the headset on a layer of their own, so they stay sharp and steady when you turn your head. The HUD is drawn finer.
- Opening and closing menus, loading and landing: the picture fades instead of flashing, and both eyes come back together.
- Held objects follow the hand and your walking exactly, also aboard ships, and the fingers close on the object.
- Melee: slashes and hard swings are told apart, and knives have a better hold.
- The red dot looks more like a laser and gets smaller with distance.
- Reload hints stay on the weapon.
- Coachman: each barrel has its own shell. As many are thrown out, taken and put in as you fired.
- Kodama: the hand takes the handle at the reload, not the moving cover.

### Fixed
- Shots that left beside the barrel when someone stood close in front of your eyes, or when a wall or the ground had turned the weapon.
- Immersive HUD cut off: its parts are now found by asking the game's HUD, not by places measured on one headset.
- Immersive menus that opened upside down in space.
- Immersive HUD and menus on computers where the game does not run its sharpening pass. This comes from two players' logs and is not confirmed by them yet. The game's Sharpening is kept at 1% or more.
- Memory: DLSS memory that the data menu used was kept for the whole session. It is now given back a minute after you leave the menu.
- `vr_log.txt` tells once a minute how much memory the game uses.

## 0.2.3 (2026-12-21)

Played one session in the headset. The causes given for the menu and the right eye are likely, not all confirmed.

### New
- The scanner gesture works on both sides: left grip at the left ear, like right grip at the right ear.
- F11 menu, next to Fixed Foveated Shading: "Game's Adaptive Shading in the Centre". It is off by default (see below). Turn it on if you want the frame rate it gave.
- `vr_log.txt` tells every 10 seconds where you are (on foot, pilot seat, in space, menu), how long the game waits for the headset each frame and how much graphics memory is in use, also in the pilot seat. It helps to explain a slow moment.

### Fixed
- Arms that stretched far forward in Full Body mode. The shoulder now goes with the hand before the arm gets longer, and what is left is shared by the upper arm and the forearm.
- The weapon on the chest sling could only be gripped in front of the model. The grip zone is now on the weapon you see.
- Immersive menus that opened off to one side after a head turn: the panel is placed in front of your eyes at the moment it opens.
- Immersive menus where the two eyes did not match after quick changes of menu: both eyes of the background picture now use the cameras of the same frame.
- Edges cut into squares in the right eye (bars, slats, thin shadows). With Fixed Foveated Shading on, everything inside the lens edge is now shaded at full rate, instead of leaving the centre to the game's own variable rate shading. This can cost a little frame rate.

## 0.2.2 (2026-12-21)

Only the log changes. Tested on the flat screen.

### New
- `vr_log.txt` now tells, near its top, your Windows version, graphics card and driver, and the game's own display settings (window mode, upscaler, dynamic resolution, frame generation, VSync and the like). It helps to find why something works on one computer and not on another. Nothing is sent anywhere: it is only written to the log file you choose to share.

## 0.2.1 (2026-12-21)

Melee by hand and duck to sneak are new and little tested. Both have a switch in the F11 menu. The changes to the log were tested on the flat screen only.

### New
- Melee by hand: swing a melee weapon to strike (a fast, wide swing is a power attack), hold it level across your upper chest to block, punch with your fists, thrust a gun forward to bash. F11 has the switch, a switch for the gun bash and a sensitivity slider.
- Duck to sneak: lowering your head in the room puts you in sneak, standing up leaves it. F11 has the switch and the height.

### Fixes
- `vr_log.txt` no longer holds zero bytes. They made a log sent as text stop 12 seconds after launch, so reports could not be read. With an older version, send the log as a zip.
- `vr_log.txt` is about 1,000 lines shorter at the start and lists the mod's options near the top.
- Opening and closing menus: DLSS is kept ready between the game and its menus, for a shorter hitch.
- Wrist HUD: less work each frame once the watch is found.

## 0.2 (2026-12-20)

Grenades, physical hands and grabbing were played in a headset in earlier builds. The last changes to grabbing and to the builder buttons were tested on the flat screen only. Only Quest Touch controllers were tried by hand.

### New
- Grenades are thrown by hand. The equipped grenade hangs on the left side of your chest: take it with a grip, swing, let go. With the grenade in the right hand, hold the left grip and point the left hand to see where it will land. The README explains the gesture.
- Physical hands: your hands, forearms and the weapon you hold are stopped by walls and tables, and push loose objects.
- Grab loose objects with either hand: put a hand on the object and hold the grip. The fingers close around it. You can carry it, pass it to the other hand and throw it.
- The fingers of an empty hand follow your trigger, grip and thumb.
- A weapon in the sling shows on your chest right after loading.

### Controls
- Powers: with the left hand away from the weapon, hold the left grip and pull both triggers.
- Loot lists: hold the left trigger and push the right stick up or down to pick an item.
- Ship builder: hold the right trigger to zoom in (a short press still clicks), pull the left trigger to zoom out.
- Building mode: hold the left trigger and click the right stick to change the view. The right stick click alone is the game's precise placement mode. A line on the HUD names the buttons when building mode opens.

### Fixes
- Two-handed aim: the weapon no longer points aside depending on how the left hand took it (Maelstrom).
- Manual reload: a magazine the game kept hidden is shown again (Grendel, laser rifles), and a magazine left far from the weapon goes back to its seat.
- The body and magazines are drawn again when the renderer had hidden them.
- Shadows of lamps are the same in both eyes, and the square cut-outs seen in the right eye's picture should be gone.
- Wrist HUD and menu panel: their places are worked out from the shape of your headset's picture. They should now be in view on headsets where they were not.

### Changes
- New default positions for the sling and the body.

## 0.1.3 alpha (2026-12-17)

The fix for the invisible magazine is new and not yet tested in the game. The rest was in a build played in a headset, but not every fix was checked one by one.

### New
- DLSS 310.9.16 comes with the mod, and the Display tab has a DLSS preset choice: J, K, L or M. K is the default.
- The README has a Controls section: gestures, D-pad and all keybinds.

### Fixes
- Manual reload: bolts and charging handles are always pulled backward (Urban Eagle, Novalight).
- Pump shotguns (Old Earth Shotgun, Pacifier): after a shot the pump goes forward, then back, as in the game's own animation.
- Old Earth Shotgun: B opens it, shells go in one at a time, and pulling the pump back (or B) closes it.
- Manual reload: the Razorback and the Regulator have no rack any more. B opens them and drops the cylinder; with the new one in, B or a quick flip up or down closes them.
- Manual reload: a B press made during an automatic reload no longer drops the magazine afterwards and leaves the weapon dead.
- Manual reload: the magazine no longer gets stuck far from the weapon.
- Manual reload: the magazine should no longer stay invisible after one of the game's own reloads was cut short (Grendel and many others).
- Resting a hand on the charging handle no longer stops the weapon from firing.
- Ship builder: left trigger and right stick up or down work as the D-pad.

## 0.1.2 alpha (2026-12-16)

These changes were tested on the flat screen only, not yet in a headset.

### Fixes
- Wrist HUD: the watch stays on the wrist when the game moves its compass after a menu closes.
- Wrist HUD: no more flicker when a menu opens. The HUD goes back on the wrist once the menu is fully closed.
- Scanner: its zoom now shows in the headset, in both eyes.
- Hand positions checked against the game's own grip poses. Fixes the Lawgiver's left hand.
- Two-handed aim follows where your left hand actually holds the weapon. The Grendel no longer turns aside.
- Manual reload: the Razorback's cylinder is handled as a magazine, the Lawgiver's cover opens, and the Bridger's pump only counts when your left hand slides it. Pulling the trigger while the pump is due now lights up the pump.
- Red dot: hidden only for the eye that looks through the scope. The other eye keeps it.
- Pressing F10 (next to F11) no longer freezes the game for several seconds.

### Changes
- Building menu: placed lower by default, with new X and Y position sliders in the F11 menu.
- F11 menu: every slider that is not at its default has a Reset button.

### Controls
- X on a prompt with a hold action (for example deleting an outpost beacon): holding X now does the game's action instead of opening the quickslot wheel.
- Scanner: hold the left trigger and push either stick to zoom (works as the D-pad).
- The F9 / F10 debug captures now need Ctrl (Ctrl+F9 / Ctrl+F10).

## 0.1.1 alpha (2026-12-13)

- Valve Index: press the left trackpad for the game menu.

## 0.1 alpha (2026-12-13)

- First release.
