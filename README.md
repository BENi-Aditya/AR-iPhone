# Namma Space · AR iPhone

**Powai, Mumbai**  /  Lift lobby → Hall & corridors → Juspay PS-9

[Download the complete iPhone project](https://github.com/BENi-Aditya/AR-iPhone/archive/refs/heads/main.zip) · [Field testing](FIELD-TESTS.md) · [Parent project](https://github.com/BENi-Aditya/Namma-Space/tree/feature/powai-navigation)

Try the route in a reconstructed Powai office using your iPhone as the camera. Both textured spaces, the floor plan, navigation graph and landmark images are bundled. No backend, model import or training step is required.

> This is an Xcode source project. Open the ZIP on a Mac. The iPhone application appears as **Namma Space** after you run it from Xcode.

## Run on your iPhone

You need a Mac with Xcode that supports your phone's iOS version, an Apple Account, a data cable and an ARKit-capable iPhone running iOS 17 or later. The development device was an iPhone 15 Pro.

1. Download and unzip the project. Double-click **PowaiAR.xcodeproj**. If Xcode asks to install the iOS platform, finish that first.
2. In **Xcode → Settings → Accounts** (or **Apple Accounts**), sign in with your own Apple Account. A free Personal Team can test on your own device.
3. Connect and unlock the iPhone. Accept the trust prompt if asked. Under **Settings → Privacy & Security → Developer Mode**, enable Developer Mode if needed, restart and confirm on the phone.
4. In Xcode, select the blue **PowaiAR** project, then **Targets → PowaiAR → Signing & Capabilities**. Enable automatic signing and select your team. Replace the bundle identifier with a unique reverse-domain name, for example `com.yourname.nammaspace.powai`, replacing `yourname`.
5. Choose your iPhone in the run destination menu. Press **⌘R**. Keep the phone unlocked and allow camera access when asked.
6. If iOS reports an untrusted developer, open **Settings → General → VPN & Device Management** and trust your own developer identity. Run again.

## First test · Anywhere

Select **Testing → Lift lobby → Juspay PS-9** and tap **Start**. Hold the phone upright and pan slowly in good light. ARKit uses the camera and motion sensors to track the phone. The screen shows the reconstructed building. Tilt down slightly to see the next one or two arrows. Tap the minimap to expand it.

Stay seated with clear space for your hands. Your real surroundings are hidden in this view. Try **3×** and move the phone forward 20 cm for about 60 cm of virtual travel. Tap **Pause** before bringing the phone back. **Resume** keeps your virtual position. Turn the phone to steer. Use **Hall & corridors** to start closer to the office or the reset arrow to start again.

## Live AR · On-site pilot

Live AR shows the camera view. It waits for a recognised reference image or a saved ARKit map. A missing location fix away from Powai is expected. The physical landmark alignment, route clearance and glazed gate still need on-site validation. Do not rely on this prototype for visitor navigation. For a stationary reference test, see [FIELD-TESTS.md](FIELD-TESTS.md) and [Pilot.html](Pilot.html).

## Troubleshooting

| Symptom | Check |
|---|---|
| Signing fails | Choose your own team and a unique bundle ID for the app target. |
| iPhone is unavailable | Unlock it, check the cable and confirm Xcode supports the installed iOS release. |
| Tracking pauses | Point at textured surfaces in good light. Avoid blank walls. Pause and resume. |
| App stops opening after a week | Free Personal Team profiles last seven days. Connect the phone and run again. |

## Development notes

Run `bash test.sh` on macOS for route, cue, motion and tracking checks. Run `bash build.sh` for an unsigned iOS compile check. Device signing is local. The Swift project uses the checked-in files in `Resources/`.

The optional reconstruction scripts depend on the [Namma Space source tree](https://github.com/BENi-Aditya/Namma-Space/tree/feature/powai-navigation/Juspay-AR) and original captures. Skip those scripts to run this app. See [how the textures were mapped](https://github.com/BENi-Aditya/Namma-Space/blob/feature/powai-navigation/Juspay-AR/Architectural-Reconstruction/V4/Share/UV-MAPPING.md).
