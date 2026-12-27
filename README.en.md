# WristShot Support

[简体中文](README.md)

WristShot is a standalone Apple Watch app that starts and stops recording on DJI action cameras over a direct Bluetooth connection. This page covers version 0.6.0.

## Compatibility

- Cameras: Osmo Nano, Osmo Action 4, Osmo Action 5 Pro, Osmo Action 6 and Osmo 360 (1st generation). Osmo Nano and Action 5 Pro have been tested on real cameras. The other models are implemented but not yet field-tested, so feedback is welcome.
- Not supported: Osmo 360 II and the Pocket series.
- Watch: watchOS 11 or later; Apple Watch Series 6 or later, SE (2nd generation) or later, all Ultra models.
- Double Tap: built in on Series 9 or later, Ultra 2 or later, and SE (3rd generation). On Series 6–8, SE (2nd generation) and Ultra (1st generation), use AssistiveTouch gestures.

## Install it on your watch

WristShot runs only on Apple Watch. After you get it from the App Store on iPhone, no icon appears on the iPhone Home Screen, and it may not install on your watch automatically. If WristShot isn't on your watch, use any of these:

- **From your purchases on the watch** (no searching): Open the App Store on your watch, scroll to the bottom, tap Account > Purchased, then find WristShot and download it.
- **From your iPhone**: Open the Watch app on your iPhone, tap My Watch > Apps, then scroll down to Available Apps. If WristShot is listed, tap Install next to it.
- **Search on the watch**: Search for "WristShot" in the App Store on your watch, then tap Get.

To have watch apps you get on your iPhone install automatically in the future, open the Watch app on your iPhone, tap My Watch > App Store, and turn on Automatic Downloads.

## Getting started

1. Make sure the camera is activated, turned on, charged and in video mode.
2. Open WristShot on your Apple Watch and allow Bluetooth access. It searches automatically; tap **Find camera** to search again.
3. Select your camera. The one you connected to last is listed first. If the camera asks for authorization the first time, confirm it on the camera. Osmo Nano may need its Vision Dock attached for this first step.
4. Once the camera reports its actual status, tap **Start recording**, then **Stop recording** when you are done. The watch vibrates after the camera confirms each one.
5. On watches with Double Tap, the gesture can connect to the first camera in the list and start or stop recording. On other watches, use the buttons or AssistiveTouch.

No iPhone relay is needed while recording, and the Nano's Vision Dock can be detached and turned off. The camera has to stay reachable, and WristShot has to stay open on the watch.

## Open it from the Smart Stack or watch face (0.6.0 or later)

- **Smart Stack**: From the watch face, turn the Digital Crown up, scroll to the bottom, tap Edit, then tap the add button and choose WristShot.
- **Watch face**: Touch and hold the face, tap Edit, swipe left to the end, tap a complication, turn the Digital Crown to choose WristShot, then press the crown to save.

Tapping it opens WristShot and searches for your camera. The widget doesn't show connection or recording status and can't start or stop recording; always check the status in the app.

## Before long recordings, set up your watch

- **Return to Clock**: Go to Settings > General > Return to Clock, tap WristShot, then choose Custom > After 1 hour. Otherwise, about 2 minutes after the screen dims, WristShot returns to the watch face and disconnects from the camera.
- **Wake Duration**: Go to Settings > Display & Brightness > Wake Duration and choose 70 seconds. While connected, the screen stays on for about 70 seconds after each Double Tap, so you can double tap again to start or stop recording.
- **Wake on Wrist Raise**: Keep it on (it's on by default). Double Tap doesn't work after the screen dims or turns off. Raise your wrist, then double tap within 4–5 seconds. Turning the Digital Crown also wakes the screen.

## FAQ

**I downloaded WristShot on my iPhone but can't find it.** It installs only on the watch, so there is no icon on the iPhone. If it isn't on your watch either, see "Install it on your watch" above.

**The watch went back to the watch face after a few minutes. How do I stop recording?** The camera keeps recording. Reopen WristShot, select the camera and stop from the watch, or stop it on the camera itself. The Return to Clock setting above prevents this.

**Can't find the camera?** Check its battery, distance and Bluetooth connection. If the camera is asleep or off, turn it on by hand first. If it is connected to another remote, release that connection, then search again.

**The button is greyed out, or the watch shows "Recording status unknown or outdated"?** WristShot needs authorization and a fresh status from the camera before it can start or stop recording. Make sure the camera is in video mode (WristShot can't start or stop recording in photo or playback mode), keep the app open and stay close to the camera. If it doesn't recover, disconnect and connect again.

**No 4K30 readout?** Resolution and frame rate appear only after they are read reliably from the camera. They are not shown for Osmo 360. Recording time appears once recording is confirmed.

**Is my camera supported?** See Compatibility above. If the watch says "Camera model not supported yet (device ID 0x…)", please send us a screenshot.

## Feedback

[Open an issue on GitHub](https://github.com/callmepopo/WristShot-support/issues/new) with your watch model, watchOS version, camera model, firmware version and the steps you took. You can also scan the QR code under **User guide > Feedback** in the app; that survey is in Chinese. Please don't post serial numbers, pairing credentials or other private information in public issues.

[Privacy policy (in Chinese)](privacy.md). An English version is in the app under **User guide > Privacy policy**.

WristShot is an independent third-party tool. It is not affiliated with, authorized by or endorsed by DJI. DJI, Osmo and related names are trademarks of their respective owners.
