# Autodesk for Claude

**English** · [Français](README.fr.md)

The **Claude directory** plugin that connects Claude Desktop or Claude Code to the Autodesk **Claude Assistant** plug-ins: Claude talks directly to the AutoCAD drawing (then the Revit model) open on the user's computer.

> **Status: planned.** This plugin comes after version 1 of the AutoCAD plug-in ([ClaudeAssistant-forAutocad](https://github.com/Aggio-Labs/ClaudeAssistant-forAutocad)) and Anthropic's answer on the terms of use. This repository is reserved for it.

## What is planned

- **One server reference per application**: the plug-in's local MCP server (`aggiolabs-autocad`, then `aggiolabs-revit`), reached through the core's stdio bridge.
- **One skill per application**: how to work with an AutoCAD drawing or a Revit model.
- **The privacy page.**

## Security

The plug-in must be installed and open in AutoCAD or Revit. The connection of an external Claude client is approved by the user in the application, and every write is still approved one by one, as in the palette.

## The Claude Assistant family

| Repository | Role |
|---|---|
| [ClaudeAssistant-Core](https://github.com/Aggio-Labs/ClaudeAssistant-Core) | The shared core, independent of any Autodesk software |
| [ClaudeAssistant-forAutocad](https://github.com/Aggio-Labs/ClaudeAssistant-forAutocad) | The AutoCAD plug-in |
| [ClaudeAssistant-forRevit](https://github.com/Aggio-Labs/ClaudeAssistant-forRevit) | The Revit plug-in (later) |
| [Autodesk-forClaudeAssistant](https://github.com/Aggio-Labs/Autodesk-forClaudeAssistant) | The Claude directory plugin |

## License

Copyright © 2026 Aggio Labs. Released under the GNU General Public License, version 3 ([GPL v3](LICENSE)): anyone may use, modify and redistribute this code, provided that any distributed version stays under GPL v3 with its source code.

