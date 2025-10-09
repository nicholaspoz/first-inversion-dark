# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a VS Code color theme extension called "First Inversion Dark" - a dark theme with carefully crafted colors for editor UI and syntax highlighting.

## Project Structure

- `package.json` - Extension manifest defining the theme location and base theme
- `themes/First Inversion Dark-color-theme.json` - Complete theme definition with colors and tokenColors
- `.vscode/launch.json` - Debug configuration for extension development

## Development Commands

### Testing the Theme
Press `F5` to launch the Extension Development Host with the theme loaded. This opens a new VS Code window where you can:
- Select the theme via `File > Preferences > Theme > Color Theme` or `Ctrl+K Ctrl+T`
- Changes to the theme file are automatically reflected in the Extension Development Host

### Inspecting Token Scopes
To debug syntax highlighting, use `Developer: Inspect Editor Tokens and Scopes` from the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`) to see which scopes are assigned to text tokens.

## Theme Architecture

The theme JSON has two main sections:

1. **`colors`** - UI element colors (144 properties):
   - Editor background, foreground, selection, cursor
   - Activity bar, sidebar, status bar, tabs
   - Terminal ANSI colors
   - Git decorations, diff colors, bracket highlighting
   - Widget backgrounds (suggestions, hover, peek view)

2. **`tokenColors`** - Syntax highlighting rules (array of scope mappings):
   - Language-specific scopes (Python, JavaScript, TypeScript, Java, PHP, Rust, Go, C/C++, etc.)
   - General token types (keywords, strings, comments, functions, variables)
   - Markup languages (Markdown, HTML, CSS)
   - Special constructs (regex, template expressions, decorators)

## Color Palette

Key colors used throughout the theme:
- `#23272e` - Main editor background
- `#1e2227` - Sidebar/panel background
- `#ABB2BF` - Default foreground
- `#FF66DD` - Keywords
- `#99C0FE` - Functions
- `#88EECC` - Variables, tags
- `#FFBB77` - Strings
- `#D19A66` - Numbers, constants
- `#56B6C2` - Operators, special types
- `#FFC0FF` - Classes, types
- `#7F848E` - Comments (italic)

## Modifying the Theme

When editing `themes/First Inversion Dark-color-theme.json`:
- Changes apply immediately in the Extension Development Host
- Use TextMate scope naming conventions for `tokenColors`
- Test with multiple languages to ensure consistent highlighting
- Reference VS Code's theme color documentation for UI element names
