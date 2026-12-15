# Ultimate Controller Studio 0.17.0 — build 17.3

Development preview for Apple silicon Macs, macOS 13 or later.

## Protect local work during updates

- Postpone an update restart while a Mapping Studio profile, VMU artwork/animation or input trace still needs saving.
- See the affected work before choosing to keep working or explicitly install and restart without retaining it.
- Keep unsaved changes protected after a cancelled or failed export, and when edits occur while an export or restart confirmation is open.
- Save the complete VMU document with Export animation JSON. Exporting one PBM/RAW frame or wire preview does not save an entire animation.
- Use one shared VMU workspace across main application windows.
- Read the updated complete offline manuals in English, Portuguese (Portugal), Spanish, French and German.

## Moving to this build

Build 17.2 can receive this version through Sparkle. Save its VMU artwork and mapping profiles before installing: the new protection is available after build 17.3 starts. Version 0.16 and the inactive build 17.1 still require one initial manual installation of a channel-enabled preview.

Automatic checking and optional automatic download/installation remain available in Release Centre. The new protection covers the named workspaces during updater-triggered restart; it is not automatic saving of every workspace or a general quit-recovery system.

## Development status

This preview uses the existing Apple Development identity and is **not notarized by Apple**. It is not a stable release. Controller firmware, EEPROM, rumble output, native commands and physical memory-card writes remain disabled.

Application source remains in the separate private repository. This public channel distributes installers, the signed feed, release notes and checksums.
