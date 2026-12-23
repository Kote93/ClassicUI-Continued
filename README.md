# ClassicUI Continued

ClassicUI Continued is a fork of [ClassicUI](https://github.com/millanzarreta/ClassicUI)
by millanzarreta (also on [CurseForge](https://www.curseforge.com/wow/addons/classicui)).

All credit for the original idea, design and core code goes to millanzarreta.

## Why this fork exists

The original ClassicUI throws Lua errors on the WoW 12.2.0 client and hasn't been
updated for it yet. This fork continues the project:

- Fixed deprecated `GetAddOnMetadata` and `LoadAddOn` (moved to the `C_AddOns` namespace)
- Fixed the errors that broke the addon on the new client
- Added a lightweight diagnostics layer: errors in individual blocks are printed
  to the chat without stopping the rest of the addon

## Installation

Download from [CurseForge — ClassicUI Continued](https://www.curseforge.com/wow/addons/classicui-continued) or copy the
`ClassicUI` and `ClassicUI_ClassicBlizzGuildUI` folders into `Interface/AddOns`.

## License

GNU General Public License v3 — the same license as the original project.
