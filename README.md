# Ultimate Controller Studio for Mac — Preview Updates

This repository distributes development previews of Ultimate Controller Studio for Apple silicon Macs. Application source code is maintained separately in a private repository.

## Install a preview

Download the DMG from [Releases](https://github.com/MiSTer-LLAPI/Ultimate-Controller-Studio-Mac-Updates/releases). Open it and copy **Ultimate Controller Studio.app** to Applications. The preview requires an Apple silicon Mac and macOS 13 or later.

These are development builds signed with an Apple Development identity. They are **not notarized by Apple** and are not stable releases. macOS may require explicit approval before opening a downloaded preview. Do not disable Gatekeeper or change system security settings to install it.

Version 0.16 and the inactive 0.17 build 17.1 require an initial manual installation of a preview with its update channel enabled. Subsequent previews can be obtained from **Check for Updates…** or **Release Centre**. Automatic download and installation is optional. Application updates do not update controller firmware.

## Signed update channel

- Channel: `preview`.
- Feed: [preview/appcast.xml](https://raw.githubusercontent.com/MiSTer-LLAPI/Ultimate-Controller-Studio-Mac-Updates/main/preview/appcast.xml).
- Bundle identifier: `com.ultimatemister.controllerstudio`.
- Sparkle Ed25519 public key: `Z88g3D9Gw9wzQDiP3OJ5bEaLfKLW7NqkxBEcJcSJiFk=`.

Sparkle verifies both the feed and update archives before installation. The feed is signed and bound to this application. Release checksums are provided alongside the downloads. Signing keys and credentials are not stored in this repository.

The update service uses HTTPS to check this public channel and fetch a selected application archive. Controller reports and calibration profiles are not included in update requests. Saved profiles remain in Application Support. From build 17.3, the guarded update-restart path also reviews unsaved Mapping Studio profiles and VMU artwork/animations, alongside input recordings and specified active operations. Save VMU/mapping work manually before updating from build 17.2. This is not a general Quit or crash-recovery mechanism.

## Studio environment

Build 17.4 brings the MiSTer SDCard Studio visual family to Controller Studio: a demoscene header, native Light/Dark surfaces, rounded task cards and four navigation groups. All eighteen workspaces remain available, with User manual and Updates quick actions. The five offline manuals are revision 0.17-r4.

## Documentation and notices

Complete offline manuals are included in English, Portuguese (Portugal), Spanish, French and German. Third-party license notices, including Sparkle's license, are included in the application bundle. Release notes and repository documentation are in English.

The ZIP release asset is the signed application archive consumed by Sparkle. The DMG provides the initial manual installation. A signed feed with no compatible newer item correctly reports that no update is available.
