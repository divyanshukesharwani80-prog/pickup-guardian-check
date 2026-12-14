# Guardians and faces: 1:1 verify

Compares a live capture with one reference photo for the guardian and says pass or fail, with the reason.

Usable as a starting point; not hardened for production.

## Run it

1. Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
2. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
3. Sync Gradle in Android Studio (JDK 17).
4. Use a physical device; liveness needs a real camera.
5. Pick a reference photo and a live photo; the result shows up under the buttons.

## Before you use this for real

- [ ] Get consent and write down how long you keep each guardian's face
- [ ] Measure the threshold on your own devices and lighting (the numbers here are a first guess)
- [ ] Provide a path for people the camera fails; a face check should never be the only way in
- [ ] Remove `allowBackup`-style leaks: check where the gallery and logs end up on the device
- [ ] Re-test after every SDK update, and pin the aar version you ship
- [ ] A false accept here is the expensive mistake, so the threshold is deliberately high and any doubt goes to a staff member.

## Credits

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
