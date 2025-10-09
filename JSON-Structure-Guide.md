# Modern Help Menu JSON Structure Guide

This document provides a comprehensive guide to the JSON structure used by Modern Help Menu. For practical examples, refer to the `ModernHelpMenuExample.json` file included in the Example Help Menu downloads.

## Table of Contents

- [Metadata](#metadata)
  - [Requirements](#requirements)
- [Categories](#categories)
  - [Category Objects](#ctegory-objects)
- [Pages](#pages)
  - [Page Objects](#page-objects)
- [Translations and Localization](#translations-and-localization)
- [Best Practices & Common Pitfalls](#best-practices-&-common-pitfalls)
- [Complete Minimal Example](#complete-minimal-example)

## Legend

| Symbol | Description |
| :-: | - |
| ✅ | **Required:** This element must be included. |
| ◧ | **Mutually Exclusive:** You must include one of the available options. |
| ❌ | **Optional:** This element is not required. |

## Metadata

The root of the JSON file must contain metadata to provide information about what requirements should be met to display the help pages.

| Key | Type | Required | Description
| - | - | :-: | - |
| `"minMHMVersion"` | Float | ✅ | The minimum required Modern Help Menu version. |
| `"requirements"` | Array | ❌ | Defines conditions for the menu to be displayed. See [Requirements](#requirements). |
| `"categories"` | Map | ✅ | Contains all help menu categories for the mod. See [Categories](#categories). |

## Requirements

* `"plugin"`: Check if a mod ESM or ESP is enabled via [IsModLoaded](https://geckwiki.com/index.php?title=IsModLoaded)
* `"file"`: Check if a file is exists via [FileExists](https://geckwiki.com/index.php?title=FileExists). Path is relative to the `Data\` folder.
* `"folder"`: Check if a folder is exists via [FileExists](https://geckwiki.com/index.php?title=FileExists). Path is relative to the `Data\` folder.
* `"dll"`: Check minimum xNVSE plugin version via [GetPluginVersion](https://geckwiki.com/index.php?title=GetPluginVersion). Requires numeric `"version"` element.
* `"nvse"`: Check minimum xNVSE version via [GetNVSEVersionFull](https://geckwiki.com/index.php?title=GetNVSEVersionFull). Requires numeric `"version"` element.
```json
"requirements": [
    { "type": "plugin", "file": "SomeMod.esp" },
    { "type": "file", "file": "Config/SomeMod.ini" },
    { "type": "folder", "file": "Menus/SomeMod" },
    { "type": "dll", "file": "JohnnyGuitarNVSE", "version": 510 },
    { "type": "nvse", "version": 6.40 }
]
```

You can also nest an array of requirements. This creates an **"OR"** block; the requirement is met if **at least one** of the conditions inside the nested array is true. This allows a single menu file to support multiple mod configurations.

```json
"requirements": [
    [
        { "type": "plugin", "file": "SomeMod.esp" },
        { "type": "file", "file": "NVSE/plugins/scripts/ln_SomeMod.txt" }
    ]
]
```

You can use a combination of the regular requirements maps and nested arrays for more complex logic.
```json
"requirements": [
	{ "type": "plugin", "file": "SomeMod.esp" },
    [
        { "type": "plugin", "file": "SomeOtherMod.esp" },
        { "type": "file", "file": "NVSE/plugins/scripts/ln_SomeOtherMod.txt" }
    ]
]
```

## Categories

Each help menu page is organized into separate dropdown categories. Multiple mods can add pages to the same category.

### Category Objects

Category objects can include the following key-value pairs:

| Key Name | Value Type | Required | Description | Extra Info
| - | - | :-: | - | - |
| `"title"` | String | ✅ | Specifies the Help Menu category | --
| `"pages"` | Map | ✅ | Map containing all the individual pages for this category | [Pages](#pages)

## Pages

Inside each category object, the `"pages"` map lists all the individual help menu pages for that category. These are sorted by string integer keys ("0", "1", "2", etc.). These integer keys have a minimum value of "0".

See [Page Objects](#page-objects) below for examples of all supported page types.

### Page Objects

Page Objects define which type of help page to display:

#### Message Form

Set page name and description from a `Message` type form.

* `"message"` Baseform of the message. (Editor ID String)
* `"messageXbox"`: (Optional) Overrides the `"message"` element when using a controller.

```json
{
	"message": "HelpGeneral",
	"messageXbox": "HelpGeneralXbox"
}
```
#### Custom Text

Set page name and description from custom text strings.

* `"title"` Title string.
* `"text"`: Description string.
* `"textXbox"`: (Optional) Overrides the `"text"` element when using a controller.

```json
{
	"title": "Custom Text",
	"text": "Custom page description.",
	"textXbox": "Custom page description displayed for controller users."
}
```

#### Custom XML

Display an injected XML file instead of a traditional help page description.

* `"title"` Title string.
* `"xml"`: XML filepath.
* `"xmlXbox"`: (Optional) Overrides the `"xml"` element when using a controller.

```json
{
	"title": "Custom XML",
	"xml": "Data/Menus/Prefabs/YourCustomHelpPage.xml",
	"xmlXbox": "Data/Menus/Prefabs/YourCustomHelpPageXbox.xml"
}
```

#### Custom Pastebin

> **⚠️ Important:** Your mod must require [SUP NVSE](https://www.nexusmods.com/newvegas/mods/73160) for `Pastebin` type pages to display in the help menu.

Display an string from a [Pastebin.com](Pastebin.com) paste as the help page description.

* `"title"` Title string.
* `"pastebin"`: [Pastebin.com](Pastebin.com) paste ID.
* `"pastebinXbox"`: (Optional) Overrides the `"pastebin"` element when using a controller.

```json
{
	"title": "Custom Pastebin",
	"pastebin": "8MLszMxi",
	"pastebinXbox": "8MLszMxi"
}
```

## Translations and Localization

Modern Help Menu supports localization, allowing you to provide translations for any string in your help pages. This is handled by pairing specially formatted JSON strings with a corresponding translation file.

The process involves two steps:

### 1. Mark Strings for Translation in JSON

To mark a string value in your JSON file as translatable, prefix it with a dollar sign ($). This can be used for any string value, such as the help menu category, page name, or page description.

Example: You want to translate your mod's help menu:

```json
"listTitle": "$SectionName",
"entries": {
	"0": {
		"title": "$PageTitle",
		"text": "$PageDescription"
	}
}
```

### 2. Create the Translation File

Next, you must provide a file containing the translated text.

* **Location:** This file must be placed in the `Data\HelpMenu\translations\` directory.

* **Filename:** The name of this file must exactly match the Help Menu .JSON file name with an .ini extension. For example, if your JSON is "MyAmazingMod.JSON", your translation file must be named MyAmazingMod.ini.

* **Format:** Inside this file, create a section called `[Translations]`. Under this section, define each translation key from your JSON file (including the $) and set its value to the desired text.

### Translation File Example
Based on the JSON example above, the corresponding `MyAmazingMod.ini` might look like this:
```ini
[Translations]
$SectionName = Custom Help Section
$PageTitle = Custom Help Page
$PageDescription = Custom help description.
```

When the JSON is loaded, Modern Help Menu will find any string value starting with $ and replace it with the corresponding text from your translation file.

## Best Practices & Common Pitfalls

To ensure your Modern Help Menu JSON is valid and works as expected, keep the following points in mind:

* **Numeric Keys are Strings:** All keys in the `categories` and `entries` maps must be strings, even if they are numbers (e.g., use `"1"`, not `1`).
* **Case Sensitivity:** The JSON parser is case-sensitive. Always match the casing shown in this guide.
* **Path Separators:** When defining file paths in keys like `"saveFile"` or for requirements, it is safest to use forward slashes (`/`) (e.g., `"Config/MyMod.ini"`). While backslashes (`\`) may work, forward slashes are more universally compatible.

## Complete Minimal Example

Here is a complete example of a minimal, valid JSON file for a single help menu page. This demonstrates how the metadata, requirements, and a single help page using custom strings are structured together.

```json
{
    "minMHMVersion": 1.0,
    "requirements": [
        { "type": "plugin", "file": "MyAmazingMod.esp" }
    ],
	"categories": {
		"0": {
			"listTitle": "Custom Section",
			"entries": {
				"0": {
					"title": "Custom Page",
					"text": "This is a custom help page description for keyboard and mouse users.",
					"textXbox": "This is a custom help page description for controller users."
				}
			}
		}
	}
}
```