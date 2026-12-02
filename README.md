# Horizon Launcher

A calm, retro "engraved ink poster" home screen for Android. The home screen is a poster that shows the time, date, weather, battery, sunrise and sunset over a layered scene (mountain highway, city, oasis, lake, beach and more), with a retro room on page 2. The sky follows the real sun, moon and weather for your place.

- Package: `com.horizon.launcher`
- Android 8.0 or newer (minSdk 26, targetSdk 36), phones only
- Current version: **6.15.3** (code zip v6.15 + `HorizonPatch_v6_15_03.zip`)
- No extra permissions, no AndroidX, no ads, no tracking

## What it does

- **Page 1, the poster home:** big clock and date, sunrise and sunset, weather line, greeting, battery and signal rows, and a six-tile app grid (Phone, Messages, Browser, Gallery, Camera, Files).
  - Swipe up for All Apps.
  - Swipe down on the left half for notifications, on the right half for quick settings.
- **Scenes:** layered artwork that changes with the day. Lake, peaks, oasis, islands, city, palms, Himalaya, beach, Taj, Jal Mahal, Mehrangarh, highway, Red Fort and India Gate. Moving traffic, boats, walkers, festival lights and tap surprises are drawn in code.
- **Sky:** painted, Crayon or Real Sky themes, with the sun, moon phases, stars and clouds placed from your location and the time.
- **Page 2, the room:** a retro room whose window shows the same weather as page 1.
- **Battery saver look:** below 15% battery the whole screen switches to plain black and white ink, and returns to colour at 20%.
- **Lock screen:** the same artwork as the home screen.

## How this repository works

The repository holds only zip files plus the build workflow. GitHub Actions unpacks them and builds the signed APK.

```
.github/workflows/build.yml      the build (assembles the zips, compiles, signs)
HorizonLauncher_v6_15.zip        the app code and shared pictures
HorizonScene_<name>.zip          one zip per scene (14 scenes)
HorizonTheme_crayon.zip          the built-in Crayon theme art
HorizonPatch_v6_15_03.zip        small fixes for the code zip above
README.md                        this file
```

The zips unpack on top of each other in this order: **code, scenes, themes, patches**.

| Zip | What it holds | When you change it |
|---|---|---|
| `HorizonLauncher_v<version>.zip` | Java code, resources, gradle files, fonts, the signing key, shared pictures | A new full version. The newest by version number is used, so keep only the latest. |
| `HorizonScene_<name>.zip` | The pictures and notes of one scene | Upload the same file name to replace that scene. |
| `HorizonTheme_crayon.zip` | Painted skies, water, moon phases, sun discs, clouds | Upload the same file name to replace it. |
| `HorizonPatch_<code tag>_<nn>.zip` | Only the files that changed since the code zip | Add the new patch and delete the older one for the same code zip. Each patch is cumulative. |

Notes:
- A patch applies only to the code zip whose tag it names (`v6_15` in `HorizonPatch_v6_15_03.zip`). When the next full code zip is added, delete the old patches.
- Scene names map to scene ids in the code: oasis is `dunes`, islands is `sea`, beach is `andaman`.
- The Real Sky theme is not in the repository. It is an import pack (`RealSky_photos_*.zip`) that you load on the phone with **IMPORT THEME (ZIP)**.
- Any other zip in the root is ignored. If a scene or theme zip the app expects is missing, the build stops with "Missing zip(s)". A manual run with `allow_missing` ticked builds anyway, for tests only.
- Files such as this README are not zips and are ignored by the build.

## Building and installing

1. Upload or replace the zips in the repository root (drag them in on the GitHub web page and commit). When replacing a patch, delete the old one in the same commit.
2. The push starts **Build APK** under the Actions tab. When it finishes, download the APK from the run's artifacts.
3. Install the APK on the phone (allow installs from your browser or file manager if asked). It updates in place because every build is signed with the same key.
4. Set Horizon as the home app when Android asks.

## Signing key

Every build is signed with `app/horizon.keystore` inside the code zip. Never change or lose this file. A different key means the phone refuses to update the installed app, and you would have to uninstall it first.

## Importing themes and scenes

New themes and scenes are first tried through **IMPORT THEME (ZIP)** in the app. Only the ones that work well are built in later as zips in this repository.

## More detail

`README_HORIZON.md` inside the code zip (project root) describes the zip layout, the source structure, the design rules and the scene behaviour in full.
