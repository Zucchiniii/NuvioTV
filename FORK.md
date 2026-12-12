# This fork

Zucchiniii's fork of [NuvioTV](https://github.com/youngchris29-art/NuvioTV). It follows the original and adds a few patches of its own.

## Where the code lives

| Repo | Branch | What it holds |
|---|---|---|
| [Zucchiniii/NuvioTV](https://github.com/Zucchiniii/NuvioTV) | `main` | This folder. Its `NuvioMobile` submodule points at the branch below. |
| [Zucchiniii/NuvioMobile](https://github.com/Zucchiniii/NuvioMobile) | `zucchiniii` | The app: the original `tvos-shared-extraction` branch plus the app patches. |
| [Zucchiniii/AetherEngine](https://github.com/Zucchiniii/AetherEngine) | `nuvio` | The Aether playback engine: release 7.71.2 plus the engine patches. |

## Patches

| Patch | Repo |
|---|---|
| Settings › Player › Use Apple TV caption style (Aether, off by default). On, Aether's text subtitles look the way Apple TV Settings › Accessibility › Subtitles & Captioning › Style sets them. Also offered to the original as [youngchris29-art/NuvioMobile#6](https://github.com/youngchris29-art/NuvioMobile/pull/6). | NuvioMobile |
| A video above 60 fps switches the TV to a rate that divides it evenly: 120 fps plays at 60 Hz instead of 24 Hz. | AetherEngine |
| With Use Apple TV caption style on, Aether's picture subtitles (PGS, DVB, DVD) follow its Text Size, shrink with the picture on a wide film as its text does, and stay on the line the disc puts them on. Also offered to the original as [youngchris29-art/NuvioMobile#7](https://github.com/youngchris29-art/NuvioMobile/pull/7). | NuvioMobile |

## Clone

```bash
git clone --recurse-submodules https://github.com/Zucchiniii/NuvioTV.git
```

Then follow "Development" in [README.md](README.md): the QuickJS build, `NuvioMobile/local.properties`, and Xcode.

In each clone, add the original as `upstream` once:

```bash
git -C NuvioMobile remote add upstream https://github.com/youngchris29-art/NuvioMobile.git
git remote add upstream https://github.com/youngchris29-art/NuvioTV.git
```

## Add an app patch

1. In `NuvioMobile/`, on branch `zucchiniii`: change, commit, then `git push origin zucchiniii`.
2. In this folder: `git add NuvioMobile`, commit, `git push`.

## Add an engine patch

1. In a clone of Zucchiniii/AetherEngine, on branch `nuvio`: change, commit, `git push origin nuvio`.
2. In Xcode: File › Packages › Update to Latest Package Versions. The app follows the `nuvio` branch, and `Package.resolved` records the exact commit.
3. Commit the changed `Package.resolved` in `NuvioMobile/` and follow "Add an app patch".

## Take updates from the original

- App: in `NuvioMobile/`, `git fetch upstream`, then `git rebase upstream/tvos-shared-extraction` on `zucchiniii`, and `git push --force-with-lease origin zucchiniii`. Once the original merges PR 6, the rebase drops that commit; if it stops on a conflict there instead, `git rebase --skip` keeps the original's version.
- Engine: when the original app moves to a newer engine release, rebase `nuvio` onto that tag (`git rebase --onto <new tag> 7.71.2 nuvio`) and push it the same way.
- This folder: `git pull upstream main`. Keep this fork's `.gitmodules` URL and branch if the merge asks.

## Build an unsigned IPA

From `NuvioMobile/`:

```bash
xcodebuild -project iosApp/iosApp.xcodeproj -scheme NuvioTV -configuration Release -destination 'generic/platform=tvOS' -derivedDataPath iosApp/build/DerivedDataDevice CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY=""
```

Then copy `iosApp/build/DerivedDataDevice/Build/Products/Release-appletvos/NuvioTV.app` into a folder named `Payload`, delete `Payload/NuvioTV.app/PlugIns` (Sideloadly breaks its signature), and zip `Payload` as `NuvioTV.ipa`.
