---
name: first-inversion-dark
description: "Dark Visual Studio Code theme for editor UI and syntax highlighting."
---

## Overview

- Provides First Inversion Dark as a selectable dark theme in Visual Studio Code.
- Defines workbench colors and syntax highlighting rules in a single theme file.
- Uses a JSON extension manifest, TextMate scopes, and the VS Code Extension Development Host for local preview.

## Status (as of 21-11-2026)

- Local HEAD `44af5c2` (2025-10-09) updated the [theme definition](themes/First%20Inversion%20Dark-color-theme.json) and its development notes.
- The [extension manifest](package.json) declares version `0.0.1`, while the [changelog](CHANGELOG.md) lists the initial release as unreleased.

## Directory Structure

```text
first-inversion-dark/                   # VS Code color theme extension
├── .vscode/                            # Extension-development settings
│   └── launch.json                     # Extension Development Host configuration
├── themes/                             # Theme definitions
│   └── First Inversion Dark-color-theme.json # UI colors and syntax token rules
├── package.json                        # Extension manifest and VS Code compatibility
└── CHANGELOG.md                        # Release notes
```
