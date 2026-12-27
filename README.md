# HSFVR: Starfield in VR

A VR mod for Starfield with real stereo rendering, motion controllers and a body.

**OpenXR only with only VDXR tested**

Version 0.6.2. What changed: [CHANGELOG](CHANGELOG.md).

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/homard47885)

## Features

**Rendering**
- True stereo: both eyes are rendered by the game in the same frame.
- 6DoF head tracking, roomscale (steps in your room walk the character), world scale.
- Resolution scale, DLSS and TAA fix, optional foveated shading.
- DLSS 310.9.16 included, with a choice of preset (J, K, L or M) in the Display tab. K is the default.
- Experimental tab, everything in it off by default: even frame pacing, drawing only what the headset's lenses show, foveated shading, and quad-view foveated DLSS (a sharp picture for the centre of the lens and a lighter one for the rest).

**Controllers**
- Motion controllers with built-in gamepad emulation. No driver to install.
- Button prompts match the buttons printed on your controllers.
- Valve Index: press the left trackpad for the game menu.

**Weapons**
- The weapon is in your hand and shoots where it points.
- Two-handed hold, virtual stock, weapon sling.
- Recoil in the hand, weaker with both hands on the weapon. F11 has the switch and the strength.
- Red dot aiming aid.
- Scopes show a real magnified picture inside the scope. Reflex and holographic sights work as parallax sights.
- Optional manual reload by hand gestures.
- Grenades thrown by hand: the equipped grenade hangs on your chest.
- Melee by hand: swing a blade to strike, hold it across your chest to block, punch with your fists, thrust a gun forward to bash.

**Hands**
- Your hands, forearms and the weapon you hold are stopped by walls and tables, and push loose objects.
- Grab loose objects with either hand, carry them, pass them from one hand to the other, throw them.
- The fingers of an empty hand follow your trigger, grip and thumb.
- Healing by hand: a med pack hangs on your right chest.
- Powers by gestures of the empty left hand. The Powers tab in F11 gives each gesture its power.

**Body**
- Hands only, arms (IK), or full body with arms.
- T-pose calibration.
- Duck in the room to sneak.
- Free arms in the pilot seat.

**Menus and HUD**
- Immersive Menu: game menus on a panel in the world, with a laser pointer.
- Immersive HUD: watch and health on your left wrist, ammunition on the weapon.
- Surface map: a MAP button on your left wrist opens the ground around you as a hologram that you move, zoom and touch with your hands.
- Gesture for flashlights and scanner.
- Spaceship HUD: a throttle, a joystick, weapon keys, a power panel, ship buttons and a star map around the pilot seat, worked with your hands.
- Immersive Helmet (**experimental, only for testing, not intended for gameplay**): look out of the helmet you wear, with the planet's temperature and dangers on the glass, and rain, snow, dust and frost that your hand wipes off. Off by default, in F11 > HUD / Menu.

**Comfort**
- Snap turn, movement direction from the head or the left hand, decoupled pitch.

All options are in the mod's menu: press **F11**.

## Requirements

- Starfield on Steam, version **1.16.244**. Other versions are not tested and may not work.
- A PC VR headset with an **OpenXR** runtime set as the active runtime.

Tested on a Quest 3 through Virtual Desktop. Other headsets are supported but not tested.

## Install

1. Download the zip of the latest version from the [Releases page](https://github.com/Homflattovr/HSFVR/releases).
2. Unzip it into the Starfield folder, next to `Starfield.exe`. The files are:
   - `dxgi.dll` and `openxr_loader.dll`: the mod.
   - `nvngx_dlss.dll`: NVIDIA's DLSS 310.9.16. It replaces the game's older file; say yes when Windows asks. Skip it if you don't use DLSS.

   The usual folder is `C:\Program Files (x86)\Steam\steamapps\common\Starfield`.
3. Start your headset's PC link and make sure its OpenXR runtime is the active one.
4. Start Starfield.
5. Press **F11** for the mod's menu.

Nothing else is needed. Weapon reload data, scope and sight data, controller hand poses and the default settings are built into `dxgi.dll`. The mod writes its settings file `vr_config.txt` on first start.

**Updating:** unzip the new version over the old one. Your settings are kept.

**Game settings**
- Frame Generation: off. It does not work with the mod.
- VSync: off.
- Dynamic Resolution: off.
- Motion Blur and Depth of Field: off.
- Display: windowed.

**Uninstall:** delete `dxgi.dll` and `openxr_loader.dll` from the Starfield folder. To get the game's own DLSS file back, use *Verify integrity of game files* in Steam. The mod also writes `vr_config.txt`, `vr_log.txt`, `vr_ui.ini` and `sfvr_*.txt` files there. You can delete them too.

**If something goes wrong:** the mod writes `vr_log.txt` in the Starfield folder. The log names your Windows version, graphics card, screen, headset, the game's display settings and the path of the game folder. It stays on your disk until you share it.

## Performance

- **Frame generation:** the game's own does not work with the mod. The mod has been tested with [OFXR Bridge](https://github.com/tig3rmast3r/OFXR-Bridge), a separate program, set to Hybrid FidelityFX frame generation with its foveated DLSS on. The performance gain is good.
- **One foveated DLSS at a time:** use OFXR Bridge's, or the mod's own in F11 > Experimental, not both.
- With OFXR Bridge's foveated DLSS, leave *Draw Only What the Lenses Show* (F11 > Experimental) off, as it is by default. Together they can make parts of the picture blurry.
- In the game's display settings, use DLSS upscaling. In F11 > Display, a lower Resolution Scale is faster.

## Controls

Button names are those of Quest (Touch) controllers. On a Valve Index, X and Y are the left controller's A and B. Everything here is the default setup.

### Gestures and D-pad

**Gestures**

| To do this | Do this |
|---|---|
| Hold the weapon | Hold the **right grip** at the weapon. Let go and it goes to the sling on your chest. |
| Take it back | Reach to your chest and hold the **right grip**. |
| Hold it with two hands | Hold the **left grip** at the foregrip, or at the grip of a pistol. |
| Throw a grenade | Take it from the left side of your chest with a **grip**, swing, let go. See *Grenades* below. |
| Use a power | Push your open left palm fast to the front. Or, with the left hand away from the weapon, hold the **left grip** and pull **both triggers**. See *Powers* below. |
| Melee attack | Swing the melee weapon. A fast, wide swing is a power attack. |
| Block | Hold the melee weapon level across your upper chest. |
| Punch | With your fists up and the **grip** closed, punch forward with either hand. |
| Gun bash | Thrust the gun forward along its barrel. |
| Sneak | Duck: lower your head about 26 cm. Stand up to leave sneak. The stick and **B** still work. |
| Grab an object | Put a hand on it and hold that hand's **grip**. Let go to drop or throw it. |
| Loot an object you hold | Let go of it over your shoulder or behind your lower back. A short buzz tells when the hand is in place. |
| Pass an object to the other hand | Put the other hand on it and hold that hand's **grip**, then let go with the first. |
| Heal | Take the med pack from the right side of your chest with a **grip**, pull it off, then press it on your other forearm or on your chest until the pulse ends. |
| Flashlight | With an empty hand, hold it at the front of your headset and pull the **trigger**. |
| Scanner | With an empty hand, press the **grip** next to your ear, right hand at the right ear or left hand at the left ear. It works on foot, in the rover and in the pilot seat. |
| Pick up, open, talk | Point your right hand at it and press the button shown (usually **A**). |
| Watch and health | Turn your left wrist toward you. |
| Surface map | Turn your left wrist toward you and touch **MAP** under the watch with your right index finger. See *Surface map* below. |
| Ammunition | Tilt the weapon to see its side. |
| Use a scope | Hold the weapon with both hands and bring the scope to your eye. |

**Grenades**

The grenade you have equipped hangs on the left side of your chest. The game's own grenade is what flies: damage, fuse and count are unchanged.

1. Reach to the grenade and hold a **grip**: it is in that hand. Either hand works.
2. Throw it as you would a ball and let go of the grip. It leaves along the motion of your hand.

To aim instead of throwing by feel, hold the grenade in the right hand, hold the **left grip** and point with the left hand. An arc shows where the grenade will land. Let go of the right grip and it goes there.

The F11 menu has a switch for the chest grenade, the strength of a throw and how far in front of the chest the grenade hangs. With the switch off, the grenade is on the left grip + right trigger instead.

**Powers**

These gestures are made with the empty left hand. The palm push uses the power selected in the game. The three others do nothing until you give each one a power in F11 > Powers. You can practise there: no power is used while the menu is open.

| Gesture | How |
|---|---|
| Palm push | Open hand, palm flat to the front: push it away from you, fast. |
| Palm lift | Open hand, palm facing up: raise it fast. |
| Palm down | Open hand, palm facing the ground: press it down fast. |
| Fist pull | Fist in front of you with the arm stretched out: pull it back fast. |

**Surface map**

The map floats in front of your chest and stays with you when you walk. Touch **MAP** again, or **CLOSE**, to put it away.

- **Move it**: close a **grip** in it and drag. Close both hands in it to zoom and turn.
- **Choose a place**: touch its pin, or its line on the card at the right.
- **Fast travel**: touch **TRAVEL**, then **CONFIRM**. When the game does not allow it, the card says why.
- **Keys below it**: center on yourself, next objective, next place, your ship, north up, close.

It needs *Immersive HUD* switched on. The scanner's own surface map still works. F11 > HUD / Menu has the switch *Surface Map on the Wrist*.

**Spaceship HUD**

These controls appear around the pilot seat while the game shows its own ship HUD. The sticks and buttons keep working.

- **Throttle**, by your left leg: close a **grip** on the bar and push or pull it.
- **Joystick**, by your right leg: close a **grip** on it and lean it to steer. Its hand's trigger fires the first weapon, the other hand's trigger the second.
- **Center panel**, ahead of you: speed, shield and hull, and a key for each weapon. A weapon fires as long as you touch its key.
- **Power panel**, on your right: touch plus or minus of a system with a fingertip. It also shows the health of each system.
- **Ship keys**, on your left: boost, cruise, scanner, star map, dock and repair.
- **Cruise**: flip the three switches from red to green, then touch Cruise. In cruise, aim at a marker and touch Autopilot, or press **Y**.
- **Star map**: the Map key opens a hologram over the middle console. Touch a star to choose it and again to see its planets. Close a hand in it to carry it, both hands to zoom. A jump starts once the grav drive has power. F11 has a switch to use the game's own map instead.

While it is shown, most of the game's own cockpit HUD is hidden. F11 has a switch for that too.

Close to a panel your hand points its index by itself. F11 > HUD / Menu > Spaceship HUD has the switch and the place of each part.

**Manual reload**

1. Press **B**: the magazine drops.
2. Take a new one at your left hip: hold the **left grip** or the **left trigger** there.
3. Push it into the weapon.
4. If the weapon was empty, grip the bolt or charging handle with the left hand, pull it back and let go. **B** does it too.

- **B twice, quickly**: the game's own automatic reload.
- **Pump shotguns**: after each shot, grip the pump with the left hand and work it. Old Earth Shotgun and Pacifier: forward, then back.
- **Old Earth Shotgun**: B opens it, shells go in one at a time, and pulling the pump back (or B) closes it.
- **Razorback, Regulator and Coachman**: B opens the weapon. Once it is loaded, close it with B or a quick flip up or down. The Coachman takes as many shells as you fired.

**D-pad**

VR controllers have no D-pad, so the sticks do it:

| Where | D-pad |
|---|---|
| On foot | Hold **X**: the quickslot wheel opens. Pick with the **right stick**, **A** equips, **X** or **B** closes. Or hold the **left trigger**, then push the **right stick**. |
| Menus, dialogue, ship builder, building mode | Hold the **left trigger** and push either stick. |
| In front of a container (loot list) | Hold the **left trigger** and push the **right stick** up or down. |
| Scanner | Hold the **left trigger** and push either stick. Up and down zoom. |
| Pilot seat | Hold the **left trigger** and push the **left stick**: left and right pick a system, up and down change its power. The Spaceship HUD does it by touch. |
| Star map | No D-pad: the triggers zoom. |

### All keybinds

**On foot**

| Control | Action |
|---|---|
| Left stick | Move |
| Left stick click | Sprint |
| Right stick left / right | Turn (snap turn by default) |
| Right stick up | Jump, hold for the boost pack |
| Right stick down | Crouch |
| Right stick click | Melee |
| Right trigger | Fire |
| Right grip | Hold the weapon, let go for the sling |
| Left grip | Hold the weapon with the second hand, take a magazine, work the bolt or pump |
| Either grip at the chest grenade | Take the grenade, let go to throw |
| Either grip at the med pack | Take it, let go to put it back |
| Either grip at a loose object | Grab it, let go to drop or throw |
| Left grip + both triggers | Power (left hand away from the weapon) |
| A | Interact |
| A, after using Manipulation on someone | Give the order for the thing you look at. A cursor shows in the middle of your view. |
| B | Drop the magazine. Twice: automatic reload. Crouch when no weapon is in your hand. Hold: put the weapon away, or draw it. |
| X | Tap: the game's X action. Hold: quickslot wheel, or the hold action when the prompt on screen has one. |
| Y | Jump, hold for the boost pack |
| Menu button | Game menu |
| Left grip + menu button | Change the view (first or third person) |
| Scanner open: left trigger + right stick click | Photo mode |
| Scanner open: left trigger, then right trigger | Surface map |

**Menus and building mode**

| Control | Action |
|---|---|
| Right controller | Laser pointer on the menu panel |
| Right trigger | Click |
| Left grip / right grip | LB / RB: change tab, change lockpick |
| Left trigger + stick | D-pad |
| A, B, X, Y | As shown on screen |
| Star map and ship builder: right trigger | Short press: click. Hold: zoom in. |
| Star map and ship builder: left trigger | Zoom out. In the ship builder with a stick pushed it is the D-pad. |
| Building mode: left trigger + right stick click | Change the view (first person or from above). A line on the HUD says so when building mode opens. |
| Building mode: right stick click | The game's precise placement mode |
| Building mode, view from above | A ring shows where you point |

**Ship**

| Control | Action |
|---|---|
| Left stick | Throttle and roll |
| Right stick | Steer |
| Left stick click | Boost |
| Right stick click | Repair |
| Right trigger | Weapon 1 |
| Right grip | Weapon 2, unless the hand is at the throttle or a panel of the Spaceship HUD |
| Y | Weapon 3 |
| Left grip, tap | Scanner |
| Left grip, hold | Cruise mode, only with the Spaceship HUD switched off or not shown. Otherwise use its Cruise key. |
| Left grip + right trigger | Change flight mode. In cruise mode: autopilot. |
| Left trigger + left stick | Ship power |
| A, B, X | As shown on screen |

**Mod menu**

| Control | Action |
|---|---|
| F11, or both stick clicks together | Open or close the mod's menu |
| Right trigger or A | Click |
| Right stick up / down | Scroll |

**Other controllers**
- Valve Index: press the left trackpad for the menu button.
- Vive wands: the trackpad is the stick. Press its bottom for A (right) or X (left), its outer side for B (right) or Y (left), its top for the stick click.

## Acknowledgments

- [starfield2vr](https://github.com/mutars/starfield2vr) by mutars and its contributors, including [Fribur](https://github.com/Fribur/starfield2vr). This mod is built on it.
- [vrframework](https://github.com/Fribur/vrframework) and [REFramework](https://github.com/praydog/REFramework) by praydog, which vrframework is based on.
- [CommonLibSF](https://github.com/mutars/CommonLibSF) and the Starfield reverse-engineering community.
- [VirtualDesktop-OpenXR](https://github.com/mbucchia/VirtualDesktop-OpenXR) by mbucchia, for the controller pose reference.
- The [OpenXR SDK](https://github.com/KhronosGroup/OpenXR-SDK) by Khronos (`openxr_loader.dll`).
- Dear ImGui, MinHook, safetyhook, kananlib, spdlog, glm, DirectXTK and NVIDIA Streamline.

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for licenses.

This is a fan project. It is not affiliated with or endorsed by Bethesda Softworks.

## License

MIT. See [LICENSE](LICENSE).
