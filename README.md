# PSYCHRONIC_MegaOptionsMZ

**RPG Maker MZ Plugin**

Expand the Options Menu with categories and customizable options

## What It Does

This plugin expands the Options Menu into a more elegant looking menu with category organization and extensive customization potential. You can add custom options with full control over how they appear and behave.

## Plugin File

- `PSYCHRONIC_MegaOptionsMZ.js`
- Version: `1.0.1`
- Target: RPG Maker MZ
- Author: Psychronic
- URL: https://psychronic.itch.io

## Parameter Summary

- AllCategoryName: Display name for the "All" category (supports text codes like \i[x])
- ExitCategoryName: Display name for the "Exit" category (supports text codes like \i[x])
- OptionCategories: Configure categories for organizing options. Use the + button to add categories and options.
- CategoryWindowX: X position of the category window
- CategoryWindowY: Y position of the category window
- CategoryWindowWidth: Width of the category window (0 = auto)
- OptionsWindowX: X position of the options window (0 = auto)
- OptionsWindowY: Y position of the options window (0 = auto)
- OptionsWindowWidth: Width of the options window (0 = auto)
- StatusWidth: Width of the status column in options window
- VolumeOffset: Amount volume changes per button press (1=1%, 5=5%, 10=10%, 20=20%)
- Name: Name of the category (supports text codes)
- HelpDesc: Help text shown when category is highlighted
- OptionsList: List of options in this category
- Name: Name of the option (supports text codes or EVAL: code)
- HelpDesc: Help text shown when option is highlighted
- Symbol: Unique symbol identifier for this option
- DefaultValue: Default value for this option. For on/off: "true" or "false". For volumes: "100". Only applies to new games!
- MetaSwitchId: Game switch to sync with this option (0 = none)
- MetaVariableId: Game variable to sync with this option (0 = none)
- ShowHide: JavaScript code to determine if option is visible
- Enable: JavaScript code to determine if option is enabled
- Ext: JavaScript code for extension value
- MakeCommandCode: JavaScript code to add the command to the list
- DrawItemCode: JavaScript code to draw the option. See help for full default code.
- Additional parameters are documented in the plugin header/help text.

## Installation

1. Download `PSYCHRONIC_MegaOptionsMZ.js`.
2. Place it in your RPG Maker MZ project's `js/plugins/` folder.
3. Enable it from the RPG Maker Plugin Manager.
4. Configure any plugin parameters or commands listed below.

## Full Plugin Help

### Introduction

This plugin expands the Options Menu into a more elegant looking menu
with category organization and extensive customization potential. You can
add custom options with full control over how they appear and behave.

### Instructions - Option Categories

This plugin adds 'Option Categories' to organize your options. The 'All'
and 'Exit' categories are built-in, but you can add custom categories.

Category Parameters:
- Name: How the category appears (supports text codes like \i[x] and \c[x])
- Help Description: Text shown in the help window when highlighted
- Options List: The options that appear when this category is selected

IMPORTANT - Adding Options:
The code parameters have EMPTY defaults by design. This prevents RPG Maker
MZ's parameter editor from causing issues. All the code you need is provided
in the EXAMPLES section below - simply copy and paste!

### STEP BY STEP
1. Open the plugin parameters
2. Go to "Option Categories"
3. Click the "+" button to add a new category
4. Set the category name (e.g., "General" or "\i[83]General")
5. In "Options List", click "+" to add options to that category
6. Fill in Name, Symbol, Help Description, and Default Value
7. For the code parameters, refer to the EXAMPLES section below
8. Copy and paste the appropriate code into each field

### Instructions - Option List

Each option has the following parameters:

Name: Display name (use text codes, or "EVAL: code" for dynamic names)
Help Description: Help text shown when option is highlighted
Symbol: Unique identifier for the option
Default Value: Default state for this option (IMPORTANT - see below!)
Meta Switch ID: Game switch to sync with this option (0 = none)
Meta Variable ID: Game variable to sync with this option (0 = none)
Show/Hide: Code determining if option is visible (default: "show = true;")
Enable: Code determining if option is enabled (default: "enabled = true;")
Ext: Extension value for additional data (default: "ext = 0;")

Default Value Usage:
- For ON/OFF options: Use "true" or "false"
- For volume options: Use a number like "100" (0-100)
- For other options: Use any appropriate value
- ONLY affects NEW GAMES - saved games keep their existing values

Meta Switch/Variable Usage:
- Meta Switch ID: Automatically syncs boolean options with a game switch
- Meta Variable ID: Automatically syncs numeric options with a game variable
- Set to 0 or leave blank to disable syncing
- Perfect for content toggles, unlocks, or tracking option states in events
- Example: Pixel Nudity option with Meta Switch ID 860 will automatically
keep switch 860 in sync with the option's ON/OFF state

Advanced Parameters (JavaScript):

The following parameters use JavaScript code to control option behavior.
If you don't know JavaScript, copy the default code examples below.

---

Show/Hide Code:
- JavaScript code to determine if this option is visible in the list.

The default code:
show = true;

---

Enable Code:
- JavaScript code to determine if this option can be selected.

The default code:
enabled = true;

---

Ext Code:
- Extension value for additional data. Usually not needed.

The default code:
ext = 0;

---

Make Command Code:
- JavaScript code to add the option to the command list.

The default code:
this.addCommand(name, symbol, enabled, ext);

---

Draw Item Code:
- JavaScript code that draws the option on screen.

The default code (for ON/OFF options):
var rect = this.itemLineRect(index);
var statusWidth = this.statusWidth();
var titleWidth = rect.width - statusWidth;
this.resetTextColor();
this.changePaintOpacity(this.isCommandEnabled(index));
this.drawOptionsName(index);
this.drawOptionsOnOff(index);

---

Process OK Code:
- JavaScript code that runs when OK/Enter is pressed on the option.

The default code (toggles ON/OFF):
var index = this.index();
var symbol = this.commandSymbol(index);
var value = this.getConfigValue(symbol);
this.changeValue(symbol, !value);

---

Cursor Right Code:
- JavaScript code that runs when RIGHT is pressed on the option.

The default code (sets to ON/true):
var index = this.index();
var symbol = this.commandSymbol(index);
this.changeValue(symbol, true);

---

Cursor Left Code:
- JavaScript code that runs when LEFT is pressed on the option.

The default code (sets to OFF/false):
var index = this.index();
var symbol = this.commandSymbol(index);
this.changeValue(symbol, false);

### EXAMPLES - Copy-Paste Ready Option Configurations

Copy the code from these examples into your plugin parameters.
Simply click "Edit" on each code field and paste the appropriate code.

--- EXAMPLE 1: Basic ON/OFF Option (Always Dash) ---

Name: Always Dash
Help Description: Choose whether the player always dashes.
Symbol: alwaysDash
Default Value: true
Meta Switch ID: 0
Meta Variable ID: 0

Show/Hide Code:
show = true;

Enable Code:
enabled = true;

Ext Code:
ext = 0;

Make Command Code:
this.addCommand(name, symbol, enabled, ext);

Draw Item Code:
var rect = this.itemLineRect(index);
var statusWidth = this.statusWidth();
var titleWidth = rect.width - statusWidth;
this.resetTextColor();
this.changePaintOpacity(this.isCommandEnabled(index));
this.drawOptionsName(index);
this.drawOptionsOnOff(index);

Process OK Code:
var index = this.index();
var symbol = this.commandSymbol(index);
var value = this.getConfigValue(symbol);
this.changeValue(symbol, !value);

Cursor Right Code:
var index = this.index();
var symbol = this.commandSymbol(index);
this.changeValue(symbol, true);

Cursor Left Code:
var index = this.index();
var symbol = this.commandSymbol(index);
this.changeValue(symbol, false);

--- EXAMPLE 2: Volume Option (BGM Volume) ---

Name: BGM Volume
Help Description: Adjust the background music volume.
Symbol: bgmVolume
Default Value: 100

Show/Hide, Enable, Ext, and Make Command Code are the same as Example 1.

Draw Item Code:
var rect = this.itemLineRect(index);
var statusWidth = this.statusWidth();
var titleWidth = rect.width - statusWidth;
this.resetTextColor();
this.changePaintOpacity(this.isCommandEnabled(index));
this.drawOptionsName(index);
var symbol = this.commandSymbol(index);
var value = this.getConfigValue(symbol);
var rate = value / 100;
var color1 = this.textColor(28);
var color2 = this.textColor(29);
this.drawOptionsGauge(index, rate, color1, color2);
this.drawText(value + '%', rect.x + titleWidth, rect.y, statusWidth, 'right');

Process OK Code:
var index = this.index();
var symbol = this.commandSymbol(index);
this.changeVolume(symbol, true, true);

Cursor Right Code:
var index = this.index();
var symbol = this.commandSymbol(index);
this.changeVolume(symbol, true, false);

Cursor Left Code:
var index = this.index();
var symbol = this.commandSymbol(index);
this.changeVolume(symbol, false, false);

Simply copy and paste the code from the examples above into your plugin
parameters. Click "Edit" on each code field and paste - it's that simple!

@param ---Categories---
@default

@param AllCategoryName
@text All Category Name
@desc Display name for the "All" category (supports text codes like \i[x])
@type text
@default All

@param ExitCategoryName
@text Exit Category Name
@desc Display name for the "Exit" category (supports text codes like \i[x])
@type text
@default Exit

@param OptionCategories
@text Option Categories
@desc Configure categories for organizing options. Use the + button to add categories and options.
@type struct<OptionCategory>[]
@default []

@param ---Windows---
@default

@param CategoryWindowX
@text Category Window X
@desc X position of the category window
@type number
@default 0

@param CategoryWindowY
@text Category Window Y
@desc Y position of the category window
@type number
@default 0

@param CategoryWindowWidth
@text Category Window Width
@desc Width of the category window (0 = auto)
@type number
@default 240

@param OptionsWindowX
@text Options Window X
@desc X position of the options window (0 = auto)
@type number
@default 0

@param OptionsWindowY
@text Options Window Y
@desc Y position of the options window (0 = auto)
@type number
@default 0

@param OptionsWindowWidth
@text Options Window Width
@desc Width of the options window (0 = auto)
@type number
@default 0

@param StatusWidth
@text Status Width
@desc Width of the status column in options window
@type number
@default 120

@param VolumeOffset
@text Volume Increment
@desc Amount volume changes per button press (1=1%, 5=5%, 10=10%, 20=20%)
@type number
@min 1
@max 100
@default 5

## Source

This standalone repository is generated from the latest PSYCHRONIC plugin source in the RPG Reactor Complex template.

## License

MIT. See `LICENSE`.
