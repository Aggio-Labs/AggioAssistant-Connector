# Connecteur Autodesk pour Claude

[English](README.md) · **Français**

Le plugin de l'**annuaire de Claude** qui relie Claude Desktop ou Claude Code aux plug-ins Autodesk de l'**Assistant Aggio Labs** : Claude parle directement au dessin AutoCAD (puis au modèle Revit) ouvert sur l'ordinateur de l'utilisateur.

> **État : prévu.** Ce plugin vient après la version 1 du plug-in AutoCAD ([Assistant-forAutocad](https://github.com/Aggio-Labs/Assistant-forAutocad)) et la réponse d'Anthropic sur les conditions d'utilisation. Ce dépôt est réservé pour lui.

## Ce qui est prévu

- **Une référence de serveur par logiciel** : le serveur MCP local du plug-in (`aggiolabs-autocad`, puis `aggiolabs-revit`), atteint par le pont stdio du cœur.
- **Une skill par logiciel** : comment travailler avec un dessin AutoCAD ou un modèle Revit.
- **La page de confidentialité.**

## Sécurité

Le plug-in doit être installé et ouvert dans AutoCAD ou Revit. La connexion d'un client Claude externe est approuvée par l'utilisateur dans le logiciel, et chaque écriture reste approuvée une à une, comme dans la palette.

## La famille de l'Assistant Aggio Labs

| Dépôt | Rôle |
|---|---|
| [Assistant-Core](https://github.com/Aggio-Labs/Assistant-Core) | Le cœur commun, sans dépendance à un logiciel d'Autodesk |
| [Assistant-forAutocad](https://github.com/Aggio-Labs/Assistant-forAutocad) | Le plug-in AutoCAD |
| [Assistant-forRevit](https://github.com/Aggio-Labs/Assistant-forRevit) | Le plug-in Revit (plus tard) |
| [AutodeskConnector-forClaude](https://github.com/Aggio-Labs/AutodeskConnector-forClaude) | Le plugin de l'annuaire de Claude |

## Licence

Copyright © 2026 Aggio Labs. Distribué sous la licence publique générale GNU, version 3 ([GPL v3](LICENSE)) : chacun peut utiliser, modifier et redistribuer ce code, à condition que toute version distribuée reste sous GPL v3 avec son code source.

