# AZI Protocol (Android)

> An online third-person team shooter for Android, built with Unity and Photon PUN 2.

Players create or join a room, are split into two teams and fight a timed match. This is the Android version of AZI Protocol, with touch controls and an onboarding flow.

## Features

- Online rooms with a room browser, player list and usernames (up to 10 players by default)
- Automatic balancing into blue and red teams
- Shooting with ammo, reloading and a scope
- Health, respawning and spawn protection
- Match timer and team scores synchronised through Photon
- On-screen joystick and buttons for moving, sprinting, jumping, firing, reloading and aiming
- Intro video, onboarding, loading screens and in-game dialogue

## Files

- `Assets/Game/Scripts/Multiplayer/` - connection, rooms, teams and player spawning
- `Assets/Game/Scripts/PlayerControls/` - input handling, including touch buttons
- `Assets/Game/Scripts/PlayerMovement/` - movement, camera, animation and health
- `Assets/Game/Scripts/ShootingController/` - weapon firing and reloading
- `Assets/Game/Scripts/UIScripts/` - scoreboard, timer and name tags
- `Assets/Scripts/` - audio, dialogue, loading and video scenes
- `Assets/Scenes/` - Loading, MainMenu, OnBoarding, Game and End; the build uses the Viking Village map for matches

## Getting started

```bash
git clone --depth 1 https://github.com/DURKESH-KUMAR/AZI-PROTOCOL-ANDROID.git
cd AZI-PROTOCOL-ANDROID
git lfs pull
```

The repository is large (about 1.4 GB), so `--depth 1` skips the older history. Large files are stored with [Git LFS](https://git-lfs.com/), so install it first.

1. Install Unity **6000.3.18f1** through Unity Hub.
2. In Unity Hub choose **Add project from disk** and select the project folder.
3. Open `Assets/Scenes/Loading.unity` and press **Play**.
4. Create a Photon PUN app at [photonengine.com](https://www.photonengine.com/) and enter its App ID in **PhotonServerSettings**.
5. To build, switch to **Android** in Build Profiles and choose **Build and Run**.

## Related project

[AZI Protocol for Windows](https://github.com/DURKESH-KUMAR/AZI-PROTOCOL-WINDOWS)

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
