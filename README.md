# HSFVR: Starfield in VR

A VR mod for Starfield with real stereo rendering, motion controllers and a body.

**OpenXR only with only VDXR tested**

Version 0.1.3 alpha. What changed: [CHANGELOG](CHANGELOG.md).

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
