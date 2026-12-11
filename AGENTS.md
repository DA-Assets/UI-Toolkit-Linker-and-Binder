# UI Toolkit Linker & Binder (UPM Package)

## Overview

`com.da-assets.ulb` is a Unity Package Manager (UPM) package providing visual element linking and two-way data binding between UI Toolkit `VisualElement` controls and C# script fields or properties.

## Structure

- `package.json` — UPM manifest (`name`: `com.da-assets.ulb`, `displayName`: `UI Toolkit Linker & Binder`, `version`: `3.1.0`, `unity`: `2021.3`, `license`: `MIT`).
- `README.md`, `LICENSE.md` — package overview and MIT license.
- `Documentation~/` — package manual (`Manual.txt`) and version info (`VERSION_INFO.txt`).
- `Runtime/` — runtime linker, two-way binding components, query extensions, and `VisualElement` wrappers (`DA_Assets.ULB`, assembly GUID `18f4a329dd82a544b9708a339d2ef8c9`).
- `Editor/` — custom inspectors, member binding drawer, UI Builder context menu helpers, and UXML C# wrapper generator (`DA_Assets.ULB.Editor`, assembly GUID `cad72a16780d00e4b9ccc0e966d85404`).
- `Samples~/Example/` — UPM example scene, UXML template, panel settings, and sample script.

## Invariants

- Do not alter assembly GUIDs in `.asmdef.meta`.
- Keep runtime types in `DA_Assets.ULB` and editor types in `DA_Assets.ULB` / `DA_Assets.ULB.Editor`.
- Keep demo scenes and example assets inside `Samples~/`.
- Preserve Unity version preprocessor guards (minimum supported Unity version: `2021.3`).
