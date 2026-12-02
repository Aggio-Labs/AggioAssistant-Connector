# Autodesk Connector for Claude

**English** · [Français](README.fr.md)

The **Claude directory** plugin that connects Claude Desktop or Claude Code to the Autodesk plug-ins of the **Aggio Labs Assistant**: Claude talks directly to the AutoCAD drawing (then the Revit model) open on the user's computer.

> **Status: planned.** This plugin comes after version 1 of the AutoCAD plug-in ([Assistant-forAutocad](https://github.com/Aggio-Labs/Assistant-forAutocad)) and Anthropic's answer on the terms of use. This repository is reserved for it.

## What is planned

- **One server reference per application**: the plug-in's local MCP server (`aggiolabs-autocad`, then `aggiolabs-revit`), reached through the core's stdio bridge.
- **One skill per application**: how to work with an AutoCAD drawing or a Revit model.
- **The privacy page.**

## Security

The plug-in must be installed and open in AutoCAD or Revit. The connection of an external Claude client is approved by the user in the application, and every write is still approved one by one, as in the palette.

## The Aggio Labs Assistant family

| Repository | Role |
|---|---|
| [Assistant-Core](https://github.com/Aggio-Labs/Assistant-Core) | The shared core, independent of any Autodesk software |
| [Assistant-forAutocad](https://github.com/Aggio-Labs/Assistant-forAutocad) | The AutoCAD plug-in |
| [Assistant-forRevit](https://github.com/Aggio-Labs/Assistant-forRevit) | The Revit plug-in (later) |
| [AutodeskConnector-forClaude](https://github.com/Aggio-Labs/AutodeskConnector-forClaude) | The Claude directory plugin |

## License

Copyright © 2026 Aggio Labs. Released under the GNU General Public License, version 3 ([GPL v3](LICENSE)): anyone may use, modify and redistribute this code, provided that any distributed version stays under GPL v3 with its source code.

