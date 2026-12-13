# HSFVR: Starfield in VR

A VR mod for Starfield with real stereo rendering, motion controllers and a body.

**OpenXR only.** The mod talks to your headset through OpenXR. OpenVR is not supported. SteamVR can be used only as an OpenXR runtime.

Build of 2026-12-13.

## Features

**Rendering**
- True stereo: both eyes are rendered by the game in the same frame.
- 6DoF head tracking, roomscale, world scale.
- Resolution scale, DLSS and TAA fix, optional foveated shading.

**Controllers**
- Motion controllers with built-in gamepad emulation. No driver to install.
- Button prompts match the buttons printed on your controllers.
- Controllers are detected automatically (Quest Touch, Index, Vive, Windows Mixed Reality, Pico and others).

**Weapons**
- The weapon is in your hand and shoots where it points.
- Two-handed hold, virtual stock, weapon sling.
- Red dot aiming aid.
- Scopes show a real magnified picture inside the scope. Reflex and holographic sights work as sights.
- Optional manual reload by hand gestures.

**Body**
- Hands only, arms (IK), or full body with arms.
- T-pose calibration.

**Menus and HUD**
- Immersive Menu: game menus on a panel in the world, with a laser pointer.
- Immersive HUD: watch and health on your left wrist, ammunition on the weapon.
- The flashlight follows your head.

**Ship and building**
- Cockpit controls mapped to the controllers.
- Ship decorating and outpost building stay in 3D.

**Comfort**
- Snap turn, movement direction from the head or the left hand, decoupled pitch.

All options are in the mod's menu: press **F11**.

## Requirements

- Starfield on Steam, version **1.16.244**. Other versions are not tested and may not work.
- A PC VR headset with an **OpenXR** runtime set as the active runtime (for example Virtual Desktop, Meta Quest Link, or SteamVR in OpenXR mode).
- A high-end graphics card. The game is rendered twice per frame at headset resolution.

Tested on a Quest 3 through Virtual Desktop. Other headsets are supported but not tested.

## Install

1. Download this repository (**Code > Download ZIP**) and unzip it.
2. Copy the two files from the `mod` folder into the Starfield folder, next to `Starfield.exe`:
   - `dxgi.dll`
   - `openxr_loader.dll`

   The usual folder is `C:\Program Files (x86)\Steam\steamapps\common\Starfield`.
3. Start your headset's PC link and make sure its OpenXR runtime is the active one.
4. Start Starfield.
5. Press **F11** for the mod's menu.

**Game settings**
- Frame Generation: off. It does not work with the mod.
- VSync: off.
- Dynamic Resolution: off.
- Motion Blur and Depth of Field: off.
- Display: windowed.

**Uninstall:** delete `dxgi.dll` and `openxr_loader.dll` from the Starfield folder. The mod's own settings and log are `vr_config.txt`, `vr_log.txt` and the `sfvr_*.txt` files in the same folder. You can delete them too.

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
