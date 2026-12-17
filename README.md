# HSFVR: Starfield in VR

A VR mod for Starfield with real stereo rendering, motion controllers and a body.

**OpenXR only with only VDXR tested**

Version 0.1.4 alpha. What changed: [CHANGELOG](CHANGELOG.md).

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/homard47885)

## Features

**Rendering**
- True stereo: both eyes are rendered by the game in the same frame.
- 6DoF head tracking, roomscale, world scale.
- Resolution scale, DLSS and TAA fix, optional foveated shading.
- DLSS 310.9.16 included, with a choice of preset (J, K, L or M) in the Display tab. K is the default.

**Controllers**
- Motion controllers with built-in gamepad emulation. No driver to install.
- Button prompts match the buttons printed on your controllers.
- Valve Index: press the left trackpad for the game menu.

**Weapons**
- The weapon is in your hand and shoots where it points.
- Two-handed hold, virtual stock, weapon sling.
- Red dot aiming aid.
- Scopes show a real magnified picture inside the scope. Reflex and holographic sights work as parallax sights.
- Optional manual reload by hand gestures.

**Body**
- Hands only, arms (IK), or full body with arms.
- T-pose calibration.

**Menus and HUD**
- Immersive Menu: game menus on a panel in the world, with a laser pointer.
- Immersive HUD: watch and health on your left wrist, ammunition on the weapon.
- Gesture for flashlights and scanner.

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

**If something goes wrong:** the mod writes `vr_log.txt` in the Starfield folder.

## Controls

Button names are those of Quest (Touch) controllers. On a Valve Index, X and Y are the left controller's A and B. Everything here is the default setup.

### Gestures and D-pad

**Gestures**

| To do this | Do this |
|---|---|
| Hold the weapon | Hold the **right grip** at the weapon. Let go and it goes to the sling on your chest. |
| Take it back | Reach to your chest and hold the **right grip**. |
| Hold it with two hands | Hold the **left grip** at the foregrip, or at the grip of a pistol. |
| Throw a grenade | Left hand away from the weapon: hold the **left grip**, pull the **right trigger** to aim, let go to throw. |
| Use a power | Left hand away from the weapon: hold the **left grip** and pull **both triggers**. |
| Flashlight | With an empty hand, pull the **trigger** in front of your face. |
| Scanner | With an empty hand, press the **grip** next to your right ear. |
| Pick up, open, talk | Point your right hand at it and press the button shown (usually **A**). |
| Watch and health | Turn your left wrist toward you. |
| Ammunition | Tilt the weapon to see its side. |
| Use a scope | Hold the weapon with both hands and bring the scope to your eye. |

**Manual reload**

1. Press **B**: the magazine drops.
2. Take a new one at your left hip: hold the **left grip** or the **left trigger** there.
3. Push it into the weapon.
4. If the weapon was empty, grip the bolt or charging handle with the left hand, pull it back and let go. **B** does it too.

- **B twice, quickly**: the game's own automatic reload.
- **Pump shotguns**: after each shot, grip the pump with the left hand and work it. Old Earth Shotgun and Pacifier: forward, then back.
- **Old Earth Shotgun**: B opens it, shells go in one at a time, and pulling the pump back (or B) closes it.
- **Razorback, Regulator and Coachman**: B opens the weapon. Once it is loaded, close it with B or a quick flip up or down.

**D-pad**

VR controllers have no D-pad, so the sticks do it:

| Where | D-pad |
|---|---|
| On foot | Hold **X**: the quickslot wheel opens. Pick with the **right stick**, **A** equips, **X** or **B** closes. |
| Menus, dialogue, ship builder, building mode | Hold the **left trigger** and push either stick. |
| Scanner | Hold the **left trigger** and push either stick. Up and down zoom. |
| Pilot seat | Hold the **left trigger** and push the **left stick**: left and right pick a system, up and down change its power. |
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
| Left grip + right trigger | Grenade (left hand away from the weapon) |
| Left grip + both triggers | Power (left hand away from the weapon) |
| A | Interact |
| B | Drop the magazine. Twice: automatic reload. Crouch when no weapon is in your hand. |
| X | Tap: the game's X action. Hold: quickslot wheel, or the hold action when the prompt on screen has one. |
| Y | Jump, hold for the boost pack |
| Menu button | Game menu |
| Left grip + menu button | Change the view (first or third person) |

**Menus and building mode**

| Control | Action |
|---|---|
| Right controller | Laser pointer on the menu panel |
| Right trigger | Click |
| Left grip / right grip | LB / RB: change tab, change lockpick |
| Left trigger + stick | D-pad |
| A, B, X, Y | As shown on screen |
| Star map: right trigger | Short press: click. Hold: zoom in. |
| Star map: left trigger | Zoom out |

**Ship**

| Control | Action |
|---|---|
| Left stick | Throttle and roll |
| Right stick | Steer |
| Left stick click | Boost |
| Right stick click | Repair |
| Right trigger | Weapon 1 |
| Right grip | Weapon 2 |
| Y | Weapon 3 |
| Left grip, tap | Scanner |
| Left grip, hold | Cruise mode |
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
