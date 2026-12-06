# ScriptCards

| | |
|---|---|
| **API Script Author** | Kurt J. |
| **Documented Version** | 4.0.0 |
| **Dependencies** | None |
| **Conflicts** | None |
| **GitHub Repository** | https://github.com/kjaegers/ScriptCards/ |
| **Changelog** | [ScriptCards_API/changelog.txt](https://github.com/kjaegers/ScriptCards/blob/main/ScriptCards_API/changelog.txt) |
| **ScriptCards Discord** | https://discord.gg/jSB4wTNpXb |

This document is the **reference manual** for the ScriptCards scripting language. If you are brand new to ScriptCards, start with [Introduction to ScriptCards](Introduction%20to%20ScriptCards.md) and the tutorials listed under [Learning Resources](#learning-resources), then come back here when you need the details.

---

## Table of Contents

**Getting started**
1. [Overview](#overview)
2. [Installation & Setup](#installation--setup)
3. [Learning Resources](#learning-resources)
4. [Script Structure](#script-structure)
5. [Statement Type Quick Reference](#statement-type-quick-reference)

**The language**

6. [Variables](#variables) (roll variables, string variables, arrays, hash tables, DataGrids, and pointers)
7. [References: the `[...]` Syntax](#references-the--syntax)
8. [Dice Rolling](#dice-rolling)
9. [Control Flow](#control-flow) (labels, GOTO, procedures, conditionals, code blocks, case statements, loops, and exit)
10. [Output & Card Formatting](#output--card-formatting)
11. [Card Settings Reference (`--#`)](#card-settings-reference---)

**Interacting with the game**

12. [User Interaction](#user-interaction) (information requests, buttons, and reentrant scripts)
13. [Object Modification & Creation (`--!`)](#object-modification--creation---)
14. [Repeating Sections](#repeating-sections)
15. [Built-in Functions (`--~`)](#built-in-functions---)
16. [Persistent Storage](#persistent-storage)
17. [Other Statement Types](#other-statement-types) (API calls, echo, audio, visual effects, wait, data, and console log)

**Advanced topics**

18. [Libraries](#libraries)
19. [Triggers](#triggers)
20. [Running Scripts from Handouts](#running-scripts-from-handouts)
21. [Beacon Sheet Support (D&D 2024 and other new sheets)](#beacon-sheet-support-dd-2024-and-other-new-sheets)
22. [Debugging & Performance](#debugging--performance)
23. [Chat Command Reference](#chat-command-reference)
24. [For Mod Developers](#for-mod-developers)
25. [Coming from PowerCards](#coming-from-powercards)
26. [Known Limitations & Quirks](#known-limitations--quirks)
27. [Version History Highlights](#version-history-highlights)

---

## Overview

ScriptCards is a Roll20 Mod (API Script) that implements a scripting language interpreter. When you send a ScriptCards script to chat, whether typed directly, pasted, or run from a macro or character ability, the interpreter executes it line by line. A script can use variables, loops, branching, procedures, and built-in functions. It can also read and modify game objects such as tokens, characters, attributes and handouts.

The usual result is a formatted **card** in the chat window. Attack rolls, spell effects, status reports and menus are typical uses. Output can also be suppressed entirely when a script only changes tokens, attributes, or other game state.

Key characteristics:

- **System neutral.** ScriptCards contains no game-system-specific logic. The community has built extensive libraries and examples for D&D 5E (2014), and ScriptCards can also read and write Roll20's newer "Beacon" sheets, including D&D 2024 (see [Beacon Sheet Support](#beacon-sheet-support-dd-2024-and-other-new-sheets)).
- **Its own dice engine.** ScriptCards rolls dice with its own parser so that roll results can be stored in variables and reused in later lines. It does **not** process Roll20 inline rolls (`[[ ]]`) as rolls (see [Inline rolls](#roll20-inline-rolls)).
- **The successor to PowerCards.** ScriptCards fixes many structural limitations of PowerCards. The two scripts can coexist in the same game.
- **Infinite-loop protection.** Execution stops after 40,000 executed lines by default (configurable with [`--#executionlimit`](#card-settings-reference---)).

> As with all Roll20 Mods, ScriptCards requires a Roll20 subscription tier that includes API/Mod access (Pro at the time of writing).

---

## Installation & Setup

1. From your game's **Mod (API) Scripts** page, either:
   - search for **ScriptCards** in the Roll20 script library and click **Add Script** (installs the OneClick version, with updates), or
   - **import** `scriptcards.js` from the [GitHub repository](https://github.com/kjaegers/ScriptCards/tree/main/ScriptCards_API) to get the latest development or experimental build. New features appear on GitHub first.
2. Save the script. The API console will log a line such as `-=> ScriptCards - <version> by Kurt Jaegers Ready <=-`. Experimental builds also whisper a warning to the GM when the sandbox starts.

### Optional helper objects

Several features are switched on by creating specially named objects in your game. All names are **case sensitive**. Except for library handouts, these objects are detected when the **sandbox starts**, so restart the sandbox after creating them.

| Object | Type | Purpose |
|---|---|---|
| `ScriptCards_Storage` | Character | Holds variables saved with the typed save/load statements (`--s$`, `--s&`, and so on). See [Persistent Storage](#persistent-storage). |
| `ScriptCards_Triggers` | Character | Its abilities become event handlers. See [Triggers](#triggers). |
| `ScriptCards_TemplateMule` | Character | Its abilities define custom [override templates](#override-templates). Reload with `!sc-reloadtemplates`. |
| `ScriptCards Library <name>` | Handout | Holds a procedure library that scripts can include with `+++<name>+++`. Library handouts are re-read automatically whenever a handout changes. See [Libraries](#libraries). |

### Beacon (D&D 2024) sheets

Reading and writing Beacon-based character sheets requires the setting `--#beaconsheet|1` in your script. The Beacon sheet functions are available in Roll20's default sandbox (Sandbox 1.5). See [Beacon Sheet Support](#beacon-sheet-support-dd-2024-and-other-new-sheets).

---

## Learning Resources

- **[Introduction to ScriptCards](Introduction%20to%20ScriptCards.md)**: a beginner's guide that builds up a working attack script step by step.
- **[Hosweay's ScriptCards tutorials](https://github.com/Hosweay/roll20_scriptcards_tutorial)**: a series of beginner-friendly tutorials.
- **[ScriptCards_Examples](https://github.com/kjaegers/ScriptCards/tree/main/ScriptCards_Examples)**: hand-written example scripts (D&D 5E, AD&D 1E, system-neutral, trigger examples) and reusable [libraries](#libraries).
- **[Nick Olivo's YouTube channel](https://www.youtube.com/@NickOlivo)**: videos that build Roll20 macros and utilities, many of them with ScriptCards.
- **[ScriptCards Discord](https://discord.gg/jSB4wTNpXb)**: the community is active and helpful. Ask in the #scriptcards channel.

---

## Script Structure

### Invoking a script

A script is an API command whose body is wrapped in double curly braces:

```
!script {{
  --#title|Hello World
  --+Hello|World
}}
```

`!script`, `!scriptcard`, and `!scriptcards` are interchangeable, and the space before `{{` is optional. The smallest possible script, `!script {{ }}`, produces an empty card titled "ScriptCards".

### Lines, tags, and content

Every statement in a script looks like this:

```
--<type><tag>|<content>
```

| Part | Meaning |
|---|---|
| `--` | Starts every statement. ScriptCards splits the script into statements on `--`. |
| `<type>` | A single character that identifies the statement type, for example `#` (setting), `+` (output) or `=` (roll). See the [quick reference](#statement-type-quick-reference). Letter types are case-insensitive (`--X` and `--x` are the same). |
| `<tag>` | Everything between the type character and the first `\|`. What it means depends on the statement type: a setting name, a variable name, a label, a condition, and so on. It is often optional. |
| `\|` | **Required on every line**, even when there is no content (for example `--X\|` or `--<\|`). A line without a `\|` is ignored and logs an error. |
| `<content>` | Everything after the first `\|`. Its meaning also depends on the statement type. |

Example breakdown of `--#title|Longsword Attack`:

- `--` starts the statement.
- `#` is the statement type (a card setting).
- `title` is the tag (which setting to change).
- `Longsword Attack` is the content (the new value).

### Whitespace and line breaks

Line breaks are removed before the script is parsed, so the layout of a script is purely cosmetic. Leading and trailing spaces around each tag and content are trimmed. These two scripts are identical:

```
!script {{
  --#title|Stealth Check
  --=Roll|1d20 + @{selected|stealth}
  --+Stealth|@{selected|token_name} rolled [$Roll]
}}
```

```
!script{{--#title|Stealth Check--=Roll|1d20 + @{selected|stealth}--+Stealth|@{selected|token_name} rolled [$Roll]}}
```

Because statements are split on `--`, a literal `--` inside your content starts a new statement. To include `--` (or other text that would otherwise be parsed), use a [literal block](#literal-text-blocks), or use `_` where ScriptCards converts it for you (in [button actions](#buttons) and [`--@` API calls](#api-calls---)).

### Order of processing

1. **Roll20's chat server** runs first. Before ScriptCards ever sees the script, Roll20 replaces `@{...}` attribute references and asks every `?{...}` roll query, **wherever they appear in the script**, even in code that will never execute. (To ask a question only when needed, use an [information request](#information-requests---i).) Roll20 inline rolls (`[[...]]`) are also evaluated at this point.
2. **Pre-processing.** ScriptCards removes line breaks, inserts any [libraries](#libraries), extracts the outermost `{{ ... }}` block, splits it into statements, records all [labels](#labels-and-goto), and loads all [`--d!` data](#data-statements---d) lines.
3. **Execution.** Statements run from top to bottom unless redirected by branching. For each statement, variable [references](#references-the--syntax) in the tag and content are resolved immediately before the statement executes.
4. **Output.** When execution ends (at the end of the script or at `--X|`), the card is assembled and sent to chat. GM-only lines are sent separately.

### Escaping special characters

| You want | Write | Notes |
|---|---|---|
| A literal `\|` inside a tag or in `--!a`, `--!t`, `--!c`, `--c` values | `\\\|` | Replaced with `\|` after the line is split. |
| Literal `[` or `]` | `\\[` and `\\]` | Converted to `[` and `]` before processing. This also avoids Roll20 treating `[[`/`]]` as an inline roll. |
| Literal `{{` or `}}` inside the script | `!{!{` and `!}!}` | For example, to embed one ScriptCard inside another. |
| A block of text that must not be split on `--` or have references resolved | `${ ... $}` | See below. |

#### Literal text blocks

Text between `${` and `$}` is protected. It is not split into statements, its references are not resolved, and `{{`/`}}` inside it are ignored when ScriptCards looks for the script body. The markers themselves are removed from output and object-modification values. This is the standard way to store one script inside another, for example in a token tooltip or a button action:

```
!script {{
  --&TID|@{target|token_id}
  --+Display|${Don't -- split --+here|ok? $}
  --!t:[&TID]|tooltip:${ !script !{!{ --+Hello|Tooltip! !}!} $}|name:Just For Fun
  --+Embedded|This is an embedded ${!script !{!{ --+|Hello !}!} $} scriptcard!
}}
```

### Comments

`--/` lines are comments and are never processed. The tag and content are free text:

```
--/|Script Name: Magic Missile v2.1
--/|Prompts for spell level and target count
```

Comments cost nothing at run time, so use them freely. A comment block at the top describing the script's purpose and flow, and a comment before each procedure describing its parameters, make scripts far easier to maintain.

> `--/` (comment) is different from `--\` (write to the API console log). See [Console log](#console-log---).

---

## Statement Type Quick Reference

| Type | Name | Tag | Content | Details |
|---|---|---|---|---|
| `--/` | Comment | ignored | ignored | [Comments](#comments) |
| `--\` | Console log | ignored | text to log | [Console log](#console-log---) |
| `--log` | Console log (alternate form) | `log` | text to log | [Console log](#console-log---) |
| `--#` | Card setting | setting name | value | [Card Settings](#card-settings-reference---) |
| `--+` | Direct output | bold label (optional) | output text | [Output](#output-lines----and---) |
| `--*` | GM-only output | bold label (optional) | output text | [Output](#output-lines----and---) |
| `--=` | Roll variable assignment | variable name | roll expression | [Roll Variables](#roll-variables) |
| `--&` | String/array element assignment | variable name (or `Array(index)`) | value | [String Variables](#string-variables) |
| `--h` | Hash table assignment | `:Table("Key")` | value | [Hash Tables](#hash-tables) |
| `--P` | Pointer read/set | `r` (read) or `s` (set) | `Pointer::ObjectID::Property` | [Pointers](#pointers) |
| `--:` | Label | label name | unused (comment) | [Labels](#labels-and-goto) |
| `--^` | GOTO | label name | unused | [Labels](#labels-and-goto) |
| `-->` | GOSUB (call procedure) | label name | `;`-separated parameters | [Procedures](#procedures-gosub) |
| `--<` | Return from procedure | unused | unused | [Procedures](#procedures-gosub) |
| `--?` | Conditional | condition | `TrueAction\|FalseAction` | [Conditionals](#conditionals---) |
| `--]` | End code block | unused | empty, or `[` to start an else block | [Code Blocks](#code-blocks) |
| `--c` | Case statement | value to test | `match:action\|match:action...` | [Case Statements](#case-statements---c) |
| `--%` | Loop start / end / break | loop variable (start), empty (end), `!` (break) | loop definition (start) | [Loops](#loops---) |
| `--X` | Exit script | unused | unused | [Exit](#exiting-a-script---x) |
| `--~` | Built-in function | result variable name (optional) | `category;function;params...` | [Built-in Functions](#built-in-functions---) |
| `--!` | Object modification/creation | `type:id` | `property:value\|property:value...` | [Object Modification](#object-modification--creation---) |
| `--z` | Z-order | `:graphic:id` | `tofront` or `toback` | [Z-order](#z-order---z) |
| `--R` | Repeating section access | subcommand | parameters | [Repeating Sections](#repeating-sections) |
| `--i` | Information request | `Prompt;ButtonCaption` | `type;var;prompt\|\|...` | [Information Requests](#information-requests---i) |
| `--s` | Save to persistent storage | storage type (+ prefix) | name or variable list | [Persistent Storage](#persistent-storage) |
| `--l` | Load from persistent storage | storage type (+ prefix) | name or variable list | [Persistent Storage](#persistent-storage) |
| `--@` | Call another Mod | Mod command (without `!`) | parameters (`_` becomes `--`) | [API Calls](#api-calls---) |
| `--e` | Echo to chat | "speaking as" name | chat text | [Echo](#echo-to-chat---e) |
| `--a` | Play jukebox track | unused | track name | [Audio](#audio---a) |
| `--v` | Visual effect | location type | parameters | [Visual Effects](#visual-effects---v) |
| `--w` | Wait / delayed statement | `Seconds:statement` (or empty) | content | [Wait](#wait--delay---w) |
| `--d` | Data definition / read | `!` (define), `<` (restore), or variable name | data list (for `!`) | [Data Statements](#data-statements---d) |

---

## Variables

ScriptCards has six kinds of variables. Each has its own namespace, so a roll variable and a string variable can share a name (though it is usually clearer not to). **Variable names are case sensitive.** All variables exist only while the script runs, unless you save them to [persistent storage](#persistent-storage) or the script is [reentrant](#reentrant-scripts).

| Kind | Set with | Read with | Holds |
|---|---|---|---|
| Roll variable | `--=Name\|1d20+5`, `[=Name:1d20]`, many functions | `[$Name]`, `[$Name.Property]` | A number plus details about how it was rolled |
| String variable | `--&Name\|text`, many functions | `[&Name]`, `[&Name(function)]` | Text |
| Array | `--~\|array;define;...`, `--&Name(index)\|value` | `[@Name(index)]` | An ordered list of strings |
| Hash table | `--h:Name("Key")\|value`, `--~\|hash;...` | `[:Name("Key")]` | Key/value pairs of strings |
| DataGrid | `--~\|datagrid;fromhandout;...` | `[^Name;Row;Column]` | A table loaded from CSV text |
| Pointer | `--Pr\|...` | `--Ps\|...` | A raw object property value (no parsing) |

### Roll Variables

A roll variable stores the result of a dice roll or calculation, together with information about how it was produced.

```
--=Attack|1d20 + @{selected|strength_mod} [STR] + @{selected|pb} [PROF]
--+Attack|You rolled [$Attack]
--?[$Attack.Base] -eq 20|CRITICAL
```

The content of a `--=` line is a [roll expression](#roll-expressions). Roll variables can also be set inline with [`[=Name:expression]`](#inline-rolls-), by a [conditional](#conditionals---) or [case](#case-statements---c) action (`=Name;expression`), and by several [functions](#built-in-functions---).

**Setting a property directly.** `--=Name.Property|value` overwrites one property of an existing roll variable without rolling, for example `--=Attack.Text|Overridden`. The property must already exist with a non-empty, non-zero value, and the new value is stored as text.

#### Roll variable properties

Read a property with `[$Name.Property]`. Property names are **case sensitive** (except `Raw` and `Total`).

| Property | Meaning |
|---|---|
| *(none)* | The total. In `--+`, `--*`, and `--&` lines it is shown as a formatted roll box with a hover tooltip; everywhere else it is the plain number. |
| `.Total` | Same as no suffix (formatted in `--+`, `--*`, `--&` lines; plain elsewhere). |
| `.Raw` | The total as a plain number, **never** formatted. Use this when you are building text or values from a roll. |
| `.Base` | The sum of the dice only, without flat numeric modifiers. Useful for natural-20 checks. Dice terms ending in `#` are excluded (see [dice formats](#dice-formats)). |
| `.Text` | The text representation of the roll (each die and modifier), as shown in the tooltip. For a rollable-table roll, this is the entry text (the same as `.tableEntryText`). |
| `.RollText` | The roll expression that was evaluated, after variable substitution. |
| `.Style` | The CSS style of the roll's highlight box (normal, crit, fumble, or both). |
| `.Ones` | Number of dice that rolled a 1. |
| `.Aces` | Number of dice that rolled their maximum value. |
| `.Odds` / `.Evens` | Number of dice with odd / even results. |
| `.RollCount` | Number of dice rolled. |
| `.KeptCount` / `.DroppedCount` | Number of dice kept / dropped by `kh`/`kl`/`e` modifiers. |
| `.RolledDice(N)` / `.KeptDice(N)` / `.DroppedDice(N)` | The Nth individual die result (1-based) from the rolled / kept / dropped set. |
| `.tableEntryText` | Text of the result when rolling on a rollable table (`[T#Table]`). |
| `.tableEntryImgURL` | Image URL of the table result. |
| `.tableEntryValue` | The table result's text as an integer, or `0` if it is not numeric. |
| `.tableEntryWeight` | Weight of the table entry that was rolled. |
| `.PaddingDigits` | Width set by `{PAD:N}`. |

To turn the individual dice into an array, use [`array;fromrollvar`](#array-functions).

> **Tip:** Inside a conditional, `[$Roll]` and `[$Roll.Raw]` give the same plain number. `.Raw` is still the safest choice anywhere the value is going to be reused, because it is never formatted.

### String Variables

```
--&Greeting|Hello
--&Greeting|+, World        (appends: "Hello, World")
--+Message|[&Greeting]
```

- **Assign:** `--&Name|value`. References in the value are resolved first.
- **Append:** start the value with the concatenation character (`+` by default) to add to the existing value instead of replacing it. Change the character with `--#concatenationcharacter|~` if you need values that start with a literal `+`.
- **Read:** `[&Name]`. A string variable that has never been set reads as an empty string.
- **Inline string functions:** `[&Name(function,args)]` returns a modified copy of the value without changing the variable. See [String modifiers](#string-modifiers-name).
- String variables can also be set by conditional and case actions (`&Name;value`) and by most [functions](#built-in-functions---).

**Best practice:** use string variables for any value that is not a dice roll (attribute values, counters, IDs, flags). They are simpler to work with than roll variables.

#### Building strings that Roll20 would otherwise interpret

Some character sequences are processed by Roll20's chat server before ScriptCards sees them. Build them in pieces so that they survive until they are needed (for example inside a button action):

```
--&QB|?  --&QB|+{  --&QE|}          (?{ and } for a roll query that is asked when a button is clicked)
--&AB|@  --&AB|+{                   (@{ for a deferred attribute reference)
--&obrac|\\[  --&cbrac|\\]          ([ and ])
--&SPACE|X X --&SPACE|[&SPACE(1,1)] (a single space; trailing spaces are otherwise trimmed)
--&BED|& --&BED|+# --&BED|+128719;  (an HTML entity, here an emoji)
```

#### Predefined string variables

| Variable | Value |
|---|---|
| `SendingPlayerID` | Player ID of the person who ran the script. On a reentrant pass, the person who clicked the button. |
| `SendingPlayerName` | That player's display name. |
| `SendingPlayerColor` | That player's color. |
| `SendingPlayerSpeakingAs` | The player's current "Speaking As" setting. |
| `SendingPlayerIsGM` | `1` if that player is a GM, otherwise `0`. |
| `OriginalSendingPlayerID`, `...Name`, `...Color`, `...SpeakingAs`, `...IsGM` | The same values for the player who **originally** started the script. These do not change on reentrant or resumed passes. |
| `ScriptCards_Version` | The ScriptCards version string. |
| `SC_VERSION_NUMERIC` | A numeric version for comparisons, in the form `XYYZZr` (for example `300251` for 3.0.25a). |
| `reentryval` | The parameter passed by a reentrant button. See [Reentrant Scripts](#reentrant-scripts). |
| `SC_LAST_CREATED_ROWID` | The row ID created by the most recent repeating-row creation or copy (`--!or`, `repeatingrow;...`). |

### Arrays

An array is an ordered list of string values. Indexes start at `0`.

```
--~|array;define;Fruits;Apple;Banana;Pear
--&Fruits(99)|Grape                 (adds to the end)
--+Second|[@Fruits(1)]              (Banana)
--+Count|[@Fruits(length)]          (4)
--%f|foreach;Fruits
  --+Fruit|[&f]
--%|
```

**Assigning elements with `--&`.** `--&Name(index)|value` creates the array if needed. If `index` is an existing position the value is replaced. If it is past the end of the array the value is appended. A negative index (for example `(-1)`) inserts the value at the **start** of the array.

**Reading elements.** See [Array references](#array-references-name).

**Creating and manipulating arrays.** The [`array` function category](#array-functions) defines, sorts, searches and edits arrays, and builds arrays from game data (tokens on a page, selected tokens, repeating sections, rollable tables, hash table keys, and so on).

#### Predefined arrays

| Array | Contents |
|---|---|
| `SC_SelectedTokens` | IDs of the tokens selected when the script was run (and any passed with `!sc-runhandout --select`). |
| `SC_TargetTokens` | Token IDs passed with `!sc-runhandout --target`. Otherwise empty. |
| `args` | Parameters of the current procedure call (see [Procedures](#procedures-gosub)). |

### Hash Tables

A hash table stores values by name (key) rather than by position.

```
--h:Fruits("Mango-Cost")|2sp
--h:Fruits("Mango-Size")|Medium
--&Fruit|Mango
--+[&Fruit] costs|[:Fruits("[&Fruit]-Cost")]
```

- **Set:** `--h:TableName("Key")|Value`. The double quotes around the key are required. The table is created if it doesn't exist.
- **Read:** `[:TableName("Key")]`.
- **Remove a key:** assign it an empty value (`--h:Fruits("Mango-Cost")|`).
- **Clear a table:** `--~|hash;clear;TableName`.
- Keys and values can be built from other references, as shown above.
- The [`hash` function category](#hash-table-functions) can bulk-set keys and build tables from game objects, repeating sections, JSON, jukebox tracks, and player-specific pages.
- To loop over a table, get its keys with `--~|array;fromkeys;KeyArray;TableName` and then loop over that array with `foreach`.

### DataGrids

*Added in v3.0.25 (experimental).* A DataGrid is a table of rows and named columns loaded from delimited text in a handout.

```
--~|datagrid;fromhandout;GridName;HandoutNameOrID;field;qualifier;delimiter
```

| Parameter | Default | Meaning |
|---|---|---|
| `GridName` | (required) | Name of the DataGrid to create or replace. |
| `HandoutNameOrID` | (required) | Handout name, or ID. |
| `field` | `notes` | `notes` or `gmnotes`. |
| `qualifier` | `` ` `` (backtick) | Text-qualifier character that wraps values containing the delimiter. A doubled qualifier inside a qualified value is a literal qualifier. Using `"` can confuse ScriptCards' parameter parsing, so stick with the backtick. |
| `delimiter` | `,` | Field separator. |

Parameters are positional, so to set a later one you must also supply the earlier ones. For example, to load `|`-delimited data from the GM notes:

```
--~|datagrid;fromhandout;Grid;MyHandout;gmnotes;`;|
```

The **first line is the header row** of column names. Every following non-blank line is a data row. Rows are numbered by their line position, so the first line after the header is row `1`.

**Reading values:** `[^GridName;Row;Column]`

- `Row` is either a row number, or a `Column=Value` lookup that matches the first row whose `Column` equals `Value` exactly.
- Column names are case sensitive and must match the header exactly.
- If nothing matches, the reference returns an empty string and logs an error to the console.

**Example.** Given this text in the notes of a handout named `SkillsTable`:

```
Ability,Skill,AttributeName
Strength,Athletics,Athletics
Dexterity,Acrobatics,Acrobatics
Dexterity,Sleight of Hand,SleightofHand
Dexterity,Stealth,Stealth
Intelligence,Arcana,Arcana
```

```
--~|datagrid;fromhandout;Skills;SkillsTable
```

| Reference | Result |
|---|---|
| `[^Skills;1;Skill]` | `Athletics` |
| `[^Skills;3;AttributeName]` | `SleightofHand` |
| `[^Skills;4;Ability]` | `Dexterity` |
| `[^Skills;Skill=Stealth;Ability]` | `Dexterity` |

DataGrid rows can also be copied into a character's repeating section with [`repeatingrow;copyfromdatagrid`](#repeating-row-functions).

### Pointers

Pointer variables copy an object property **directly** from one object to another, without passing the value through ScriptCards' text processing. Use them when a value contains text that would otherwise be mangled, for example an ability's macro text that itself contains ScriptCards code. (`[*O:...:ability:action]` deliberately returns an empty string for this reason.)

```
--Pr|PointerName::ObjectID::PropertyName      (read a property into the pointer)
--Ps|PointerName::ObjectID::PropertyName      (write the pointer's value to a property)
```

The `r`/`s` after `P` are case-insensitive and anything after them in the tag is ignored, so `--Pread|` and `--Pset|` also work. You don't need to give the object type. ScriptCards tries `graphic`, `text`, `path`, `card`, `character`, `handout`, `ability`, and `attribute` until the ID matches.

```
!script {{
  --Pr|TestPtr::@{selected|character_id}::name
  --Ps|TestPtr::@{target|token_id}::tooltip
}}
```

This example copies abilities, including their raw macro text, from one character to another using a [reentrant](#reentrant-scripts) menu:

```
!script {{
  --#reentrant|CopyAbilities-[&SendingPlayerID]
  --#title|Ability Copy
  --&id|@{selected|character_id}
  --&tid|@{target|character_id}
  --~|array;abilities;ability_list;[&id]
  --%abil|foreach;ability_list
    --+|[c][rbutton][*O:[&abil]:ability:name]::COPY;[&abil][/rbutton][/c]
  --%|
  --X|

  --:COPY|
  --&Name|[*O:[&reentryval]:ability:name]
  --&IsAction|[?[*O:[&reentryval]:ability:istokenaction] -eq true|y|n]
  --Pr|ActionPointer::[&reentryval]::action
  --!ob:NewID:[&tid]:[&Name]:[&IsAction]|temp
  --Ps|ActionPointer::[&NewID]::action
  --+|Copied [&Name] to [*[&tid]:character_name]
  --X|
}}
```

Pointers are saved with [reentrant](#reentrant-scripts) and [information-request](#information-requests---i) state.

---

## References: the `[...]` Syntax

A **reference** is a bracketed expression that ScriptCards replaces with a value just before a statement executes. References work in both the tag and the content of almost every statement type.

| Prefix | Refers to | Example |
|---|---|---|
| `$` | Roll variable | `[$Attack]`, `[$Attack.Base]` |
| `&` | String variable | `[&Name]`, `[&Name(touppercase)]` |
| `@` | Array element | `[@Fruits(2)]`, `[@Fruits(length)]` |
| `:` | Hash table value | `[:Fruits("Mango")]` |
| `^` | DataGrid cell | `[^Skills;2;Ability]` |
| `%` | Procedure parameter | `[%1%]` |
| `~` | Card setting value | `[~title]` |
| `=` | Inline roll | `[=1d6]`, `[=Dmg:2d6+3]` |
| `?` | Inline conditional | `[?[$Roll.Raw] -ge 15\|Hit\|Miss]` |
| `*` | Game object property | `[*S:hp]`, `[*T:t-name]`, `[*C:playerpageid]` |

### How references are resolved

- ScriptCards repeatedly finds the **innermost** reference (one that contains no other brackets), replaces it, and repeats until none are left. References can therefore be **nested**, and are resolved from the inside out:

  ```
  [&Mishap[$MishapRoll.Raw]]            (reads string variable Mishap1, Mishap2, and so on)
  [*[@SC_SelectedTokens(0)]:t-name]     (name of the first selected token)
  [:Prices("[&Item]")]
  ```

- Referencing a variable never changes it.
- An undefined string variable or procedure parameter resolves to an empty string. A missing hash table key resolves to the text `undefined`. A reference to an element of an undefined array resolves to `undefined array`.
- Text inside a [`${ ... $}` block](#literal-text-blocks) is not resolved.
- Setting `--#disablevariableexpansion|1` turns off reference resolution entirely (until it is set back to `0`).

> **Roll20 bracket gotcha.** Roll20 treats `[[` and `]]` as an inline roll. When you nest references, separate adjacent brackets with a space (`] ]` rather than `]]`), or escape them as `\\[` and `\\]`.

### String modifiers: `[&Name(...)]`

Add a function name and arguments in parentheses after the variable name. Arguments are separated by commas. Use `\,` to include a literal comma in an argument.

| Modifier | Result |
|---|---|
| `(length)` | Number of characters. |
| `(tolowercase)`, `(lower)`, `(tolower)`, `(lowercase)` | Lower case. |
| `(touppercase)`, `(upper)`, `(toupper)`, `(uppercase)` | Upper case. |
| `(totitlecase)`, `(titlecase)`, `(title)` | Title Case (first letter of each word capitalized). |
| `(reverse)` | Characters in reverse order. |
| `(contains,text)` / `(includes,text)` | `1` if the value contains `text` (case sensitive), otherwise `0`. |
| `(icontains,text)` / `(iincludes,text)` | The same, case-insensitive. |
| `(indexof,text)` / `(iindexof,text)` | Position (0-based) of the first occurrence, or `-1` (`i` = case-insensitive). |
| `(lastindexof,text)` / `(ilastindexof,text)` | Position of the last occurrence, or `-1`. |
| `(replace,find,with)` | Replaces the first occurrence. |
| `(replaceall,find,with)` | Replaces every occurrence. (If `with` contains `find`, an error is logged and the value is returned unchanged.) |
| `(before,text)` | Everything before the first `text`, or the whole value if not found. |
| `(after,text)` | Everything after the first `text`, or the whole value if not found. |
| `(split,delimiter,index)` | Splits on `delimiter` and returns piece `index` (0-based). |
| `(word,N)` | The Nth space-separated word (1-based). Negative N counts from the end. `0` returns the whole value. |
| `(numbersonly)` | Only the digits `0`–`9`. |
| `(numericonly)` | Only digits, `-` and `.`. |
| `(nonumbers)` | Removes all digits. |
| `(alphaonly)` | Only the letters `a`–`z` and `A`–`Z`. |
| `(isnumeric)` | `1` if the value consists only of digits, otherwise `0`. |
| `(start)` | Substring from 0-based position `start` to the end. A negative `start` counts from the end. |
| `(start,count)` | `count` characters from `start`. If `start` is non-negative and `count` is negative, the substring ends `count` characters before the end of the value. |

Examples, given `--&S|The quick Brown Fox jumps over the Lazy Dog`:

| Reference | Result |
|---|---|
| `[&S(length)]` | `43` |
| `[&S(4,5)]` | `quick` |
| `[&S(-3)]` | `Dog` |
| `[&S(-8,4)]` | `Lazy` |
| `[&S(word,3)]` | `Brown` |
| `[&S(word,-1)]` | `Dog` |
| `[&S(before,Fox)]` | `The quick Brown ` |
| `[&S(replace,quick,fast)]` | `The fast Brown Fox jumps over the Lazy Dog` |
| `[&S(iindexof,jumps)]` | `20` |

Given `--&T|-abc123.zyx89`: `(numbersonly)` gives `12389`, `(nonumbers)` gives `-abc.zyx`, `(alphaonly)` gives `abczyx`, and `(numericonly)` gives `-123.89`.

A second family of string functions, which store their result in a variable, is available through [`--~|string;...`](#string-functions).

### Roll variable references: `[$Name]`

See [Roll variable properties](#roll-variable-properties).

### Array references: `[@Name(...)]`

| Reference | Result |
|---|---|
| `[@Name(N)]` | Element at 0-based index N (empty if out of range). |
| `[@Name()]` or `[@Name(length)]` | Number of elements. |
| `[@Name(maxindex)]` or `[@Name(lastindex)]` | Index of the last element (length − 1). |

To append to an array: `--&Fruits([@Fruits(length)])|Papaya`.

### Hash table references: `[:Name("Key")]`

Returns the value stored under `Key`, or an empty string.

### DataGrid references: `[^Grid;Row;Column]`

See [DataGrids](#datagrids).

### Procedure parameters: `[%N%]`

Inside a procedure, `[%1%]`, `[%2%]` and so on are the parameters passed to the current call (1-based). See [Procedures](#procedures-gosub).

### Setting references: `[~setting]`

Returns the current value of any [card setting](#card-settings-reference---), for example `[~title]` or `[~usersetting3]`.

### Inline rolls: `[=...]`

`[=1d20+5]` rolls the expression and is replaced with the plain total. `[=Name:1d20+5]` also stores the full result in roll variable `Name`, so you can use `[$Name.Base]` and other properties later.

> **Colons in the expression.** The first `:` inside `[=...]` is always read as the end of a variable name. An unnamed expression that contains a colon, such as `{MIN:0}` or `{CLAMP:1:10}`, is therefore misread. Give it a variable name (a throwaway name is fine) so the colon comes after it: write `[=tmp:[*R:itemcount] / 2 {MIN:0}]`, not `[=[*R:itemcount] / 2 {MIN:0}]`.

### Inline conditionals: `[?...]`

```
[?Condition|ValueIfTrue|ValueIfFalse]
```

The condition uses the same syntax as [`--?`](#conditionals---). Inline conditionals can be nested. Remember to separate adjacent closing brackets:

```
--=Roll|1d20
--+Result|[?[$Roll.Raw] -gt 10|High|Low]
--&HitType|[?[$Roll.Base] -eq 20|Crit|[?[$Roll.Base] -eq 1|Fumble|[?[$Roll.Raw] -ge @{target|npc_ac}|Hit|Miss] ] ]
```

The separator between the parts is `|` by default and can be changed with `--#inlineconditionseparator`.

### Object references: `[*...]`

#### Character and token attributes

| Form | Looks up |
|---|---|
| `[*S:name]` | The token or character set with `--#sourcetoken`. |
| `[*T:name]` | The token or character set with `--#targettoken`. |
| `[*ID:name]` | An explicit character ID, token ID, or player ID (Roll20 IDs begin with `-`), for example `[*@{selected\|token_id}:hp]` or `[*[&CharID]:strength]`. |

When the ID is a token, attribute lookups go to the character the token represents. Modifiers on the attribute name:

| Syntax | Meaning |
|---|---|
| `[*S:hp]` | Current value of attribute `hp`. If no attribute exists, ScriptCards falls back to the sheet's default value (via `getAttrByName`) and then to a property of the character object itself (for example `name`, `avatar`, `controlledby`). |
| `[*S:hp^]` | **Max** value of the attribute. (Not `hp_max`. That is only how Roll20 *displays* the name.) |
| `[*S:hp*]` | The **object ID** of the attribute, rather than its value. |
| `[*S:t-name]` | A **token** property (any Roll20 graphic property, for example `t-left`, `t-bar1_value`, `t-statusmarkers`, `t-gmnotes`). Requires that the ID be a token. |
| `[*S:character_id]`, `[*S:character_name]` | The character's ID and name (always available). |
| `[*S:bio]`, `[*S:notes]`, `[*S:gmnotes]`, `[*S:_defaulttoken]` | Character bio, notes, GM notes, and default token JSON. |
| `[*S:hp:::0]` | A **default value**: if the lookup returns nothing (empty or missing), the text after `:::` is used instead. |
| `[*S:role->specialty->name]` | Drill into structured (JSON) attribute data with `->`. Used by Beacon sheets. See [Beacon Sheet Support](#beacon-sheet-support-dd-2024-and-other-new-sheets). |

> Note that token and character properties with the same name differ: `[*T:id]` is not the token ID. Use `[*T:t-id]` (or `[*T:t-_id]`) for the token's ID and `[*T:character_id]` for the character's.

When the ID is a **player** ID, `[*PlayerID:property]` returns that player object's property (for example `_displayname`).

Two settings change how attribute values are returned:

- `--#enableattributesubstitution|1` replaces any `@{attribute}` references inside the returned value with that character's attribute values (recursively, up to 100 times).
- `--#attemptattributeparsing|1` does the same, and also converts `floor(...)`, `ceil(...)`, `[[...]]`, and parentheses into a form ScriptCards' roll parser can evaluate. Useful for auto-calculated sheet fields.

#### Campaign, page, objects, and state

| Form | Returns |
|---|---|
| `[*C:property]` | A property of the Roll20 Campaign object, for example `[*C:playerpageid]` (alias `playerpage`), `[*C:turnorder]`. Also supports `[*C:nodeVersion]` and `[*C:sandboxVersion]`. |
| `[*P:property]` | A property of the page set with `--#activepage`, or of the player-ribbon page if none is set. For example `[*P:name]`, `[*P:snapping_increment]`. |
| `[*O:ObjectID:objecttype:property]` | Any property of any object, given its ID and Roll20 type (`graphic`, `character`, `attribute`, `ability`, `handout`, `player`, `page`, `rollabletable`, `tableitem`, `macro`, `jukeboxtrack`, and so on). `bio`, `notes`, `gmnotes`, and `defaulttoken` are read asynchronously as needed. `[*O:PlayerID:player:isgm]` returns `1` or `0`. The `action` property is intentionally not returned; use [pointers](#pointers) to copy ability actions. |
| `[*G:StateKey:key:subkey...]` | A value from Roll20's persistent `state` object, walking down the given keys. Objects are returned as JSON. Returns `StateObjectReferenceError` if a key doesn't exist. Characters other than letters, digits, spaces and `: ; , _ -` are stripped from the reference. |
| `[*R:field]` and `[*R>field]` | Repeating-section values and attribute names. See [Repeating Sections](#repeating-sections). |

---

## Dice Rolling

ScriptCards rolls dice with its own parser, which is what lets you reuse roll results in later lines. Rolls are made with [`--=`](#roll-variables) statements, `[=...]` [inline rolls](#inline-rolls-), and conditional/case `=Var;expression` actions.

### Roll expressions

A roll expression is a series of **components**:

```
--=Damage|2d6 + @{selected|strength_mod} [STR] + [$SneakAttack] [Sneak Attack] {MIN:1}
```

| Component | Example | Meaning |
|---|---|---|
| Dice | `2d6`, `4d6kh3`, `1d20` | See [Dice formats](#dice-formats). The count is required: write `1d20`, not `d20`. |
| Number | `5`, `-2`, `2.5`, `(3)` | A numeric value. Parentheses around a single number are ignored. |
| Operator | `+ - * / \ %` | Applies the next component to the running total. |
| Function | `{FLOOR}`, `{MAX:10}` | Transforms the running total. See [Math functions](#math-functions-in-roll-expressions). |
| Flavor text | `[STR]`, `[Fire Damage]` | Label shown in the roll tooltip. It does not affect the result. |
| Table roll | `[T#TableName]` | Roll on a rollable table. See [Rollable tables](#rolling-on-rollable-tables). |
| Plain text | `fire` | Copied to the roll text, ignored for the total. |

How expressions are evaluated:

- References (`[$Roll]`, `[&Bonus]`, `[*S:str_mod]`, and so on) are resolved first, so a roll variable contributes its numeric total.
- ScriptCards adds spaces around operators for you (`1d20+5` works). Function terms must be separated from what precedes them by a space: `2.9 {FLOOR}` works, `2.9{FLOOR}` does not.
- **Evaluation is strictly left to right. There is no operator precedence and no grouping with parentheses.** `2 + 3 * 4` is `(2 + 3) * 4 = 20`. Order your terms, or compute intermediate results in separate roll variables.
- Flavor text from an earlier roll does not carry over when that roll is used in a later expression. Add the label again if you want it in the tooltip:

  ```
  --=Ath|@{selected|athletics_bonus} [Athletics]
  --=Acr|@{selected|acrobatics_bonus} [Acrobatics]
  --=Total|[$Ath] [Athletics] + [$Acr] [Acrobatics]
  ```

### Operators

| Operator | Operation |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division (may produce decimals) |
| `\` | Integer division: rounds down, or up if `--#roundup\|1` is set |
| `%` | Modulo (remainder) |

### Dice formats

A dice term must be written as one unbroken token (no spaces inside, for example `4d6kh3r<1`). Modifiers must appear in the order the table lists them.

| Format | Example | Meaning |
|---|---|---|
| `XdY` | `3d8` | Roll X dice with Y sides. |
| `XdYkhZ` / `XdYklZ` | `2d20kh1`, `4d6kl3` | Keep the highest / lowest Z dice. |
| `XdYe` | `3d20e` | **Emphasis.** Keep the single die furthest from the middle of the die's range. If two dice are equally far from the middle, the higher one is kept (a 5 and a 15 on a d20 keeps the 15). |
| `XdYr<Q` / `XdYr>Q` | `10d6r<2` | Reroll any result ≤ Q (or ≥ Q), repeatedly. |
| `XdYro<Q` / `XdYro>Q` | `10d6ro<2` | Reroll a result ≤ Q (or ≥ Q) **once**, keeping the new result. |
| `XdY!` | `8d6!` | **Exploding.** Each die that rolls its maximum is rolled again and added to that die. |
| `XdY!>Q` | `8d6!>5` | Exploding on any result ≥ Q. |
| `XdY!h` | `4d6!h` | Each die explodes on its maximum, then only the highest die is kept (for example, Deadlands traits). |
| `XdYw`, `XdYws`, `XdYwx`, `XdYwsx` | `4d6w` | **Wild die** (d6 System). X−1 normal dice plus one wild die that explodes on its maximum. With `s`, a first roll of 1 on the wild die removes the wild die from the total. With `x`, a first roll of 1 on the wild die removes the highest normal die. |
| `XdY>Z` | `5d6>3` | **Success counting.** The total is the number of dice that rolled **greater than** Z. |
| `XdY>Zf<Q` | `5d10>7f<2` | Success counting, minus 1 for each die that rolled **less than** Q. Comparisons are strict, unlike Roll20's dice, where `>` means "greater than or equal". To count 4–6 as successes and 1–2 as failures on a d6, write `3d6>3f<3`. |
| `XdF` | `4dF` | **Fudge/Fate dice.** Each die is −1, 0, or +1 (shown as `-`, `0`, `+`). |
| `XuY` | `3u8` | Roll X dice with **unique** results. If X > Y, only Y dice are rolled. |
| `XmY` | `3m8` | Every die rolls its maximum (`3m8` is always 24). Use is logged to the API console. |
| `...#` | `1d20 + 1d4#` | Trailing `#`: this term doesn't affect crit/fumble highlighting and is excluded from `.Base`. Also usable on numbers (`5#`). |

Combinations such as `4d6kh3r<1` (reroll 1s, keep highest 3) are allowed as long as the modifier order above is followed.

> **Current behavior of a few formats:** `XdY<Z` counts successes the same way as `XdY>Z` (results greater than Z). `XdY!<Q` explodes on results ≥ Q, like `!>Q`. `XdY!l` should not be used; it currently never stops exploding. Use the documented forms above.

### Math functions in roll expressions

A function term applies to the **running total** at the point where it appears. Function names are case-insensitive.

| Function | Effect |
|---|---|
| `{ABS}` | Absolute value |
| `{FLOOR}` / `{CEIL}` | Round down / up |
| `{ROUND}` | Round to nearest integer |
| `{ROUND:N}` | Round to N decimal places (max 6) |
| `{NEG}` / `{NEGATE}` | Multiply by −1 |
| `{SQRT}` / `{SQUAREROOT}` | Square root |
| `{SQUARE}` | Square |
| `{CBRT}` / `{CUBEROOT}` | Cube root |
| `{CUBE}` / `{CUBED}` | Cube |
| `{SIN}`, `{COS}`, `{TAN}`, `{ASIN}`, `{ACOS}`, `{ATAN}` | Trigonometry (radians) |
| `{MIN:N}` | If the total is less than N, set it to N |
| `{MAX:N}` | If the total is greater than N, set it to N |
| `{CLAMP:N:M}` | Keep the total between N and M |
| `{PAD:N}` | Display the total zero-padded to at least N digits (`5` becomes `005`). Note that padded values compare as text in some conditionals. |

```
--=A|2.9 {FLOOR}                 → 2
--=B|2.9 {FLOOR} {NEGATE} - 3    → -5
--=C|1d8 - 3 {MIN:1}             → at least 1
```

### Rolling on rollable tables

`[T#TableName]` rolls on a Roll20 rollable table, respecting entry weights. The name is case sensitive and must not contain spaces.

```
!script {{
  --=Fruit|[T#FruitTable]
  --+|[img width=32][$Fruit.tableEntryImgURL][/img] [$Fruit.tableEntryText]
}}
```

The roll variable's `.tableEntryText`, `.tableEntryImgURL`, `.tableEntryValue` (numeric value of the text, or 0), and `.tableEntryWeight` hold the result. When every entry has weight 1, `.Total` is the position rolled. Otherwise `.Total` is 0, so use `.tableEntryValue` for numeric tables.

To pick a random element from your own list instead, roll an index: `--=Pick|1d[@List(length)] - 1` and then `[@List([$Pick.Raw])]`.

### Roll highlighting

When a roll is displayed (`[$Roll]` in an output line), it is shown in a box with a tooltip containing the roll text:

| Condition | Box style | Color setting |
|---|---|---|
| No die rolled its max or a 1 | normal | `rollhilightcolornormal` |
| Some die rolled its maximum | crit | `rollhilightcolorcrit` |
| Some die rolled a 1 | fumble | `rollhilightcolorfumble` |
| Both | both | `rollhilightcolorboth` |

Dice marked with `#`, Fudge dice, wild dice, and success-counting rolls do not affect highlighting. To override the style yourself (for example, to mark a crit on 19-20):

```
--~|roll;sethighlight;RollVariableName;crit
```

Valid styles are `none` (normal), `crit` (or `critical`), `fumble`, and `both`. The function name can be `sethighlight`, `sethilight`, `setrollhighlight`, `sethighlightmode`, or `sethilightmode`, and the category can be `roll`, `rollvar`, or `rollvariable`.

Settings `--#nominmaxhighlight|1` (always the normal style) and `--#norollhighlight|1` (no box) turn highlighting off. `--#explodingonesandaces|1` also counts 1s and maximums rolled on explosion rerolls in `.Ones` and `.Aces`.

To show something that *looks* like a roll without rolling, use the [`[roll]...[/roll]`](#inline-formatting) formatting tag.

### Roll20 inline rolls

ScriptCards does not use Roll20's dice engine. If a script contains a Roll20 inline roll (`[[1d20+5]]`), Roll20 rolls it before ScriptCards runs, and ScriptCards replaces it with the **final total** as plain text (for a table roll, the item name). Inline rolls cannot use ScriptCards variables. Use `--=` statements instead.

---

## Control Flow

Statements normally run top to bottom. Labels, GOTO, procedures, conditionals, case statements, and loops change that.

### Labels and GOTO

```
--:LabelName|optional comment
--^LabelName|optional comment
```

- `--:` defines a label. The content is ignored, which makes it a handy place to document a procedure's parameters.
- `--^` jumps directly to a label. There is no way to return to the jump point (use `-->` for that).
- Labels are **case sensitive**. All labels are found before execution starts, so you can jump forward or backward.
- If a label is defined twice, the console logs a warning and the **last** definition is used. Labels that differ only in capitalization also produce a warning.
- Jumping to an undefined label logs an error and execution continues with the next line.

### Procedures (GOSUB)

```
!script {{
  -->SayHello|World;"Kurt J."
  --+Back|We're back from the procedure
  --X|

  --:SayHello|Parameters: greeting target; author
  --+Hello|[%1%]
  --+From|[@args(1)]
  --<|
}}
```

- `-->Label|param1;param2;...` pushes a return point and jumps to `Label`.
- Parameters are separated by semicolons (or the current [`parameterdelimiter`](#card-settings-reference---)). Wrap a parameter in double quotes if it contains the delimiter. Use `\"` for a quote inside a quoted parameter.
- Inside the procedure, parameters are available as `[%1%]`, `[%2%]`, ... (1-based) and as the [array](#arrays) `args` (`[@args(0)]` is the first parameter, `[@args(length)]` is the parameter count).
- `--<|` returns to the line after the call and restores the caller's parameters. `--<` outside a procedure does nothing.
- Procedures can call other procedures and can be recursive.
- Procedures can also be called from a [conditional](#conditionals---) or [case](#case-statements---c) action: `>Label;param1;param2`.
- Procedures share all variables with the rest of the script. There are no local variables. A common pattern is to pass the **name** of a variable for the procedure to fill in:

  ```
  -->GetModifier|Result;@{selected|strength}
  --+Modifier|[&Result]
  --X|
  --:GetModifier|ResultVar;Score
  --&[%1%]|[=[%2%] - 10 \ 2]
  --<|
  ```

> Put `--X|` before your procedures so the main script doesn't "fall into" them.

### Conditionals (`--?`)

```
--?Condition|TrueAction|FalseAction
```

The condition is the **tag**. The actions are the content. The false action is optional. If the condition is false and there is no false action, execution continues with the next line.

```
--?[$Attack.Base] -eq 20|CRITICAL
--?[$Attack.Raw] -ge @{target|npc_ac}|>Hit|>Miss
--?"@{target|npc_type}" -inc "undead"|&Type;Undead|&Type;Living
```

#### Writing conditions

- A condition is `Left Operator Right`. Each part is separated by spaces.
- **Wrap any value that contains (or might contain) spaces in double quotes.** The quotes are removed before comparing. Quoting values that don't need it is always safe.
- If both sides are numeric they are compared as numbers. Otherwise they are compared as text.
- Combine comparisons with `-and` and `-or`. They are evaluated **strictly left to right with no precedence**: `A -and B -or C` means `(A and B) or C`, and `A -or B -and C` means `(A or B) and C`.

```
--?[$Attack.Raw] -ge [&AC] -and [$Attack.Base] -ne 20|HitButNotCrit
```

#### Comparison operators

| Operator | Meaning | Text comparison |
|---|---|---|
| `-eq` | Equal | case sensitive |
| `-eqi` | Equal | case-insensitive |
| `-ne` | Not equal | case sensitive |
| `-nei` | Not equal | case-insensitive |
| `-gt`, `-ge`, `-lt`, `-le` | Greater than, greater or equal, less than, less or equal | Intended for numbers (text is compared alphabetically) |
| `-inc` | Left **includes** right | case-insensitive |
| `-ninc` | Left does **not include** right | case-insensitive |
| `-csinc` | Left includes right | case sensitive |
| `-csninc` | Left does not include right | case sensitive |
| `-match` | Right is a **regular expression** that matches left | case sensitive |
| `-imatch` | Regular expression match | case-insensitive |

For regular expressions, quote the pattern and write each `|` as `\\|`:

```
--?"[&name]" -match "(Medusa\\|Fred\\|Pixie)"|+Match;Yes|+Match;No
--?"[&name]" -imatch "^a.*n$"|+Match;Yes
```

#### Conditional actions

The same action syntax is used by the true and false actions of `--?` and by the actions of [`--c`](#case-statements---c).

| Action | Effect |
|---|---|
| `Label` | GOTO the label. |
| `>Label;param1;param2` | GOSUB to the label with parameters. |
| `<` | Return from the current procedure (useful as a guard clause: `--?[&Valid] -ne 1\|<`). |
| `[` | Start a [code block](#code-blocks) (`--?` only). |
| `%` | Loop **continue**: go straight to the next iteration of the current loop (in a `while`/`until` loop, this ends the loop). |
| `%!` | Loop **break**: leave the current loop. |
| `+Tag;Content` | Add a direct output line. |
| `*Tag;Content` | Add a GM-only output line. |
| `=Var;expression` | Set a roll variable. |
| `&Var;value` | Set a string variable (or an array element, `&Arr(3);value`). |

For `=` and `&` actions, the value ends at the next semicolon.

#### Code blocks

Use `[` as an action to run several lines conditionally, and end the block with `--]|`. To add an else block, end the true block with `--]|[` instead:

```
--?[$Roll.Raw] -ge 10|[
  --&Result|Success
  --+|You succeed!
--]|[
  --&Result|Failure
  --+|You fail.
--]|
```

`[` can also be the false action, giving a block that runs only when the condition is false:

```
--?[&HP] -gt 0|+Status;Still standing|[
  --+Status|Down!
  --!t:[&TID]|statusmarkers:dead
--]|
```

**Code blocks cannot be nested.** When ScriptCards skips a block, it jumps to the next `--]` line, so a block inside another block breaks the structure. Use [procedures](#procedures-gosub) for nested logic.

### Case statements (`--c`)

```
--cTestValue|match1:action|match2:action|...
```

The **tag** (after `c`) is the value being tested. It is almost always a reference. Each `match:action` pair is checked in order, and the first match (compared **case-insensitively**) runs its action. Actions use the [conditional action syntax](#conditional-actions), except that code blocks (`[`) are not supported. If nothing matches, execution continues with the next line.

```
--=Roll|1d4
--c[$Roll.Raw]|1:&Result;One|2:&Result;Two|3:&Result;Three|4:&Result;Four
--+Value|was [&Result]
```

```
--c?{Difficulty|Easy|Hard|Deadly}|easy:=Bonus;0|hard:=Bonus;10|deadly:=Bonus;30
```

```
--c[&Choice]|A:>DoA|B:>DoB|C:>DoC
--X|
--:DoA| --+|You picked A --<|
--:DoB| --+|You picked B --<|
--:DoC| --+|You picked C --<|
```

Notes:

- There is no default/else clause. Set a default value before the `--c` line, or put the default handling on the lines after it (a GOTO match jumps away from them).
- Because each pair is split at its first `:`, an action cannot contain `:`. Use a string variable for such values.
- Write a literal `|` in a match value as `\\|`.

### Loops (`--%`)

All loops start with `--%LoopVariable|definition` and end with `--%|`. The loop variable is a [string variable](#string-variables).

| Loop | Start line | Loop variable holds |
|---|---|---|
| For...Next | `--%i\|Start;End` or `--%i\|Start;End;Step` | the current count |
| For Each | `--%item\|foreach;ArrayName` | the current array element |
| While | `--%w\|while;Condition` | `true` |
| Until | `--%u\|until;Condition` | `true` |

#### For...Next

```
--%i|1;10;2
  --+Value|[&i]
--%|
```

Counts from Start to End (inclusive) by Step (default 1). Values must be whole numbers. Step can be negative (`--%i|10;1;-1`) but not 0.

#### For Each

```
--~|array;define;Fruits;Apple;Banana;Pear
--%fruit|foreach;Fruits
  --+Fruit|[&fruit]
--%|
```

Runs once per element, in index order.

> **Guard against empty arrays.** If the array is missing or empty, ScriptCards logs an error and does **not** start the loop. The body then runs once and the closing `--%|` has no loop to end. Check first:
> ```
> --?[@Targets(length)] -eq 0|NO_TARGETS
> ```

#### While and Until

```
--&Digits|[=1d10 - 1]
--%loop|while;[&Digits(length)] -lt 12
  --&Digits|+[=1d10 - 1]
--%|
```

- **while** checks the condition **before** each pass, including the first. The body may never run.
- **until** checks the condition **after** each pass. The body always runs at least once, and the loop ends when the condition becomes true.
- The condition uses [conditional syntax](#writing-conditions), is re-evaluated (with fresh references) each time, and cannot contain the parameter delimiter (`;`).

#### Continue and break

| Statement / action | Effect |
|---|---|
| `--%\|` | End of the loop body. Advance and loop again, or finish. |
| `--%!\|` | Break: leave the loop immediately (execution continues after the next `--%\|`). |
| `--?Condition\|%` | Continue: skip the rest of this pass. In `while`/`until` loops this ends the loop. |
| `--?Condition\|%!` | Break, from a conditional. |
| `--cValue\|match:%!` | Break, from a case statement. |

```
--%i|1;10
  --=Roll|1d20
  --?[$Roll.Base] -eq 1|%
  --+Roll [&i]|[$Roll]
  --?[$Roll.Base] -eq 20|%!
--%|
```

Loops can be nested. Each loop needs its own `--%|`, and a loop variable name should not be reused by a loop nested inside it (a warning is logged). A break searches forward for the **next** `--%|`, so issue it from the innermost loop's own body. Don't rely on a loop variable's value after its loop ends.

### Exiting a script (`--X`)

`--X|` stops execution and outputs the card. Use it to end the main script before your procedures, or to stop early. Libraries are always separated from your script by an automatic `--X|`. In a [reentrant script](#reentrant-scripts), `--X|` also saves the script's state so a button can resume it.

---

## Output & Card Formatting

### Output lines: `--+` and `--*`

```
--+Tag|Content
--*Tag|Content
```

- `--+` adds a row to the card. The tag (if any) is shown in **bold**, followed by the content. Use an empty tag (`--+|Text`) for a plain row.
- `--*` adds a row to a **separate GM-only card**, whispered to `gmoutputtarget` (`gm` by default; `self` sends it to the player who ran the script). No GM card is sent if the script has no `--*` lines.
- Rows alternate between the odd and even row colors and fonts.
- Roll references in output lines are shown as [highlighted roll boxes](#roll-highlighting). [Inline formatting](#inline-formatting) is applied.
- `--#outputtagprefix` and `--#outputcontentprefix` are added before every subsequent tag and content.
- Only `--+` and `--*` lines (and `+`/`*` conditional actions) produce output. All other statements are silent.

### Card anatomy and delivery

A card has an optional **emote** area, a **title** area (title and left/right subtitles separated by `subtitleseparator`), and the **body** rows.

- **Emote area:** shown when `emotetext` is set, or when `sourcetoken`/`targettoken` are set (their token images appear left and right). `--#emotestate|hidden` turns the emote area off. `emotesourcetokenoverride`/`emotetargettokenoverride` replace the images with any URL.
- **Delivery:** by default the card is posted publicly (via `/desc`). `--#whisper|gm`, `--#whisper|self`, or a comma-separated list of player/character names whispers it instead. `--#showfromfornonwhispers|1` shows the sender's name on public cards.
- `--#hidecard|1` suppresses the card entirely. `--#hidetitlecard|1` omits the title area.
- `--~|system;dropoutputlines;direct` (or `gmonly`, or `all`/`both`) discards the lines output so far.

### Inline formatting

Inline formatting is applied to `--+` and `--*` output, subtitles (`leftsub`/`rightsub`, but **not** `title`), handout notes created or changed with `--!oh`/`--!h`, and (if `--#formatoutputforobjectmodification|1`) to `--!t` and generic `--!` values. `--#disableinlineformatting|1` turns it off. Formatting tags cannot be nested inside another tag of the same type.

**Text**

| Tag | Result |
|---|---|
| `[b]...[/b]` | **Bold** |
| `[i]...[/i]` | *Italic* |
| `[u]...[/u]` | Underline |
| `[s]...[/s]` | Strikethrough |
| `[q]...[/q]` | Indented block quote |
| `[#F00]...[/#]`, `[#FF0000]...[/#]` | Colored text (3- or 6-digit hex) |
| `[F18]...[/F]` | Font size in pixels, as a block (starts a new line) |
| `[F:Georgia:16]...[/F]` | Font family and optional size, inline (no line break) |

**Layout**

| Tag | Result |
|---|---|
| `[c]...[/c]` | Centered |
| `[l]...[/l]` | Left-aligned |
| `[r]...[/r]` | Right-aligned |
| `[j]...[/j]` | Justified |
| `[br]` | Line break |
| `[hr]`, `[hr #3333AA]` | Horizontal rule, optionally colored |
| `[p]...[/p]`, `[p attrs]` | Paragraph |
| `[h1]...[/h1]` through `[h5]...[/h5]` | Headings |

**Tables**: `[t attrs]...[/t]`, `[tr attrs]...[/tr]`, `[th attrs]...[/th]`, `[td attrs]...[/td]`. Any attributes are passed through to the HTML tag. Everything from `[t]` to `[/t]` must be in a **single** output statement, because the card itself is a table and splitting a table across several `--+` lines breaks the layout. (The statement can still span several lines of text in your script, or you can build the table in a string variable first.) For example:

```
--+|[t border=1 width=100%][tr][th]Name[/th][th]HP[/th][/tr][tr][td]Goblin[/td][td style="text-align:right"]7[/td][/tr][/t]
```

**Media**

| Tag | Result |
|---|---|
| `[img width=64 height=64]URL[/img]` | Image. Attributes go in the opening tag. |
| `[webm]URL[/webm]` | Auto-playing, looping video. |
| `[sm]MarkerName[/sm]`, `[sm width=20]MarkerName[/sm]` | The image of a token/status marker (including custom marker sets). |

**Dice glyphs:** `[d4]N[/d4]`, `[d6]N[/d6]`, `[d8]N[/d8]`, `[d10]N[/d10]`, `[d12]N[/d12]`, `[d20]N[/d20]` show the number N as a die face, colored and sized by `dicefontcolor` and `dicefontsize`. `--#usehollowdice|1` switches to outlined dice.

**Fake rolls:** `[roll]Text[/roll]`, `[roll:c]Text[/roll]` (crit style), `[roll:f]Text[/roll]` (fumble style) wrap any text in a roll-style box with a tooltip.

### Buttons

| Tag | Clicking it... |
|---|---|
| `[button]Caption::Action[/button]` | Sends `Action` to chat (an API command, an ability call, and so on). |
| `[sheetbutton]Caption::Character::Ability[/sheetbutton]` | Runs an ability. `Character` can be a character ID, a token ID (its represented character is used), or a character name. |
| `[rbutton]Caption::Label;Value[/rbutton]` | Re-enters the current [reentrant script](#reentrant-scripts) at `Label`, with `Value` in `[&reentryval]`. |

**Per-button styling.** Add options after the tag name, separated by colons: the first `#color` is the text color, a second `#color` is the background, a value ending in `px` is the font size, and anything else is a hover tooltip.

```
[button:#FFFFFF:#8B0000:14px:Swing your sword!]Attack::!script !{!{ _+|Attack! !}!}[/button]
[rbutton:#FFF:[&BtnColor]]Toggle::TOGGLE[/rbutton]
```

Colors can come from variables, as in the second example, because references are resolved before formatting. Settings such as `buttonbackground`, `buttontextcolor`, `buttonfontsize`, `buttonfontface`, `buttonpadding`, `buttonbordercolor`, `buttonbackgroundimage` and `buttonwidth` style all later buttons.

**Writing button actions**

- In `[button]` and `[sheetbutton]` actions, an `_` at the start or after a space becomes `--`, so you can embed ScriptCards or other Mod commands: `[button]Heal::!script !{!{ _+Healed|for 5 !}!}[/button]` (`!{!{`/`!}!}` keep the inner braces from ending the outer script). Turn this off with `--#dontcheckbuttonsforapi|1`.
- To embed a full script that contains `--` or `{{ }}`, a [literal block](#literal-text-blocks) with `!{!{`/`!}!}` is often easier.
- To run an ability by name: `[button]Cast::~CharacterName|AbilityName[/button]`, or use `[sheetbutton]`.
- To run a collection macro, prefix it so that Roll20 treats it as an API command: `[button]Run::!&#13;#MacroName[/button]`.
- To ask a roll query when the button is clicked (rather than when the script runs), build `?{` from pieces (see [Building strings](#building-strings-that-roll20-would-otherwise-interpret)).

### Override templates

`--#overridetemplate|name` replaces the standard card look with an HTML template. Most visual settings are then ignored. Template names are case sensitive. An unknown name logs a warning and falls back to the standard card.

Available templates:

- Built in: `dnd5e`, `dnd1e_green`, `dnd1e_amber`.
- All of the genre templates from Keith Curtis's **Supernotes** mod, if it is installed.
- Your own templates, defined as abilities on a character named `ScriptCards_TemplateMule`. The ability name is the template name.

A custom template ability contains `key::value` pairs separated by `||`. Write `<` and `>` in HTML as `{` and `}`, so the template itself cannot contain curly braces:

```
boxcode::{div style='background-color: #18769c; display: block; padding: 5px; color: black; font-family: sans-serif;'}||
titlecode::{div style='margin: 0.5em 1em 0.25em 1em; font-size: 16px; font-variant: small-caps; font-weight: bold;'}||
textcode::{/div}{div}{div style='font-weight: normal; display: block; margin: 0 1em 0 1em;'}||
buttonwrapper::{div style='display:block;'}||
buttonstyle::style='display:inline-block; font-size: 10px; color:#000; padding: 2px; background-color: transparent; border: 1px solid black;'||
footer::
```

The required keys are `boxcode`, `titlecode`, `textcode`, `buttonwrapper`, `buttonstyle`, and `footer`. Optional style-only keys (CSS that goes inside `style='...'`) are `subtitlestyle`, `tablestyle` (used for `[tr]`), `thstyle`, `tdstyle`, and `h1style`–`h5style`. For example, `subtitlestyle::font-size:24pt; font-family:Impact; color:red;`. Run `!sc-reloadtemplates` after editing the mule.

In template mode, buttons use the template's `buttonstyle`, and per-button color/size options are ignored.

---

## Card Settings Reference (`--#`)

```
--#settingname|value
```

- Setting names are **case-insensitive**. Any name in the table below can be set. Unknown names are ignored.
- Settings take effect from the point they are executed. **Card-wide** settings (title, subtitles, whisper, card colors, and so on) use whatever value is in effect when the card is assembled at the end. **Per-line** settings (row colors, button styles, output prefixes, roll highlight colors, delimiters, and so on) affect output and statements that come after them, and can be changed between lines.
- **Boolean** settings accept `1`, `true`, `yes`, `on`, or `show` as on. Any other value is off.
- **Color** settings accept `#RGB`/`#RRGGBB`/`#RRGGBBAA` or the same digits without `#`. An empty value means transparent.
- Read a setting's current value with [`[~setting]`](#setting-references-setting) or `--~Var|system;readsetting;setting`.
- Save a group of settings for reuse with [`--ssettings`](#stored-settings-groups). A stored group named **`Default`** is applied automatically to every script.

**Aliases:** `tablebackgroundcolor` → `tablebgcolor`, `titlecardbackgroundcolor` → `titlecardbackground`, `buttonbackgroundcolor` → `buttonbackground`, `nominmaxhilight` → `nominmaxhighlight`, `concatentioncharacter` → `concatenationcharacter`, `reentry` → `reentrant`, `storagecharacterid` → `storagecharid` (3.0.27+), and `subtitleseperator` also sets `subtitleseparator`.

### Behavior and delivery

| Setting | Default | Description |
|---|---|---|
| `title` | `ScriptCards` | Card title. Not inline-formatted (use `leftsub`/`rightsub` for formatted text or images). |
| `leftsub` / `rightsub` | (empty) | Subtitles. If only one is set, it is centered. |
| `subtitleseparator` | ` ♦ ` | Text between the two subtitles. |
| `whisper` | (empty) | Whisper the card: `gm`, `self`, or a comma-separated list of names. Empty means public. |
| `gmoutputtarget` | `gm` | Recipient of `--*` lines (`self` = the sender). |
| `showfromfornonwhispers` | `0` | Show the sender's name on public cards. |
| `hidecard` | `0` | Do not send the card. |
| `hidetitlecard` | `0` | Omit the title/subtitle area. |
| `sourcetoken` / `targettoken` | (empty) | Token for `[*S:...]`/`[*T:...]` and for S/T shorthand in `--!` statements. Also shows the token image in the emote area. |
| `activepage` | (empty) | Page used by `[*P:...]` references: a page ID, or `playerpage` for the player-ribbon page. |
| `reentrant` | `0` | Name under which a [reentrant script](#reentrant-scripts) saves its state. |
| `executionlimit` | `40000` | Maximum statements executed before the script is stopped. |
| `debug` | `0` | Log details of every line, setting, and reference to the API console. |
| `functionbenchmarking` | `0` | Log procedure call counts, Beacon performance data, execution time, and lines executed when the script ends. |
| `overridetemplate` | `none` | Use an [override template](#override-templates). |
| `storagecharid` | (`ScriptCards_Storage` ID) | Character used by the typed `--s` save and `--l` load statements. Alias: `storagecharacterid` (3.0.27+). See [Typed storage](#typed-storage-on-scriptcards_storage). |
| `beaconsheet` | `0` | Enable [Beacon sheet](#beacon-sheet-support-dd-2024-and-other-new-sheets) routing. |
| `timezone` | `America/New_York` | IANA time zone for `system;date` functions. |
| `locale` | `en-US` | Locale passed to `system;date` functions. (Roll20's sandbox may ignore it.) |
| `usersetting0` – `usersetting9` | (empty) | Free settings for your own use. Not used by ScriptCards, but stored and loaded with settings groups. |

### Parsing and processing

| Setting | Default | Description |
|---|---|---|
| `parameterdelimiter` | `;` | Separator for function, procedure, loop, and action parameters. |
| `concatenationcharacter` | `+` | Leading character that makes `--&` append instead of assign. |
| `inlineconditionseparator` | `\|` | Separator inside `[?cond\|true\|false]`. |
| `deferralcharacter` | `^` | Deferral marker for meta-script syntax in [`--@` calls](#api-calls---). |
| `disablevariableexpansion` | `0` | Stop resolving `[...]` references. |
| `disableinlineformatting` | `0` | Stop applying inline formatting. |
| `disablerollprocessing` | `0` | Stop processing roll expressions. Roll assignments made while it is on do not set their variable. |
| `enableattributesubstitution` | `0` | Resolve `@{attr}` references found inside attribute values returned by `[*...]`. |
| `attemptattributeparsing` | `0` | Like `enableattributesubstitution`, and also convert `floor()`, `ceil()`, `[[ ]]` and parentheses so that calculated attributes can be used in rolls. |
| `formatinforequesttext` | `0` | Apply inline formatting to `--i` prompt text. |
| `formatoutputforobjectmodification` | `0` | Apply inline formatting to `--!t` and generic `--!` values. |
| `dontcheckbuttonsforapi` | `0` | Don't convert `_` to `--` in button actions. |
| `allowinlinerollsinoutput` | `0` | Leave `[[`/`]]` in output. Normally they are replaced with spaces so that Roll20 doesn't treat them as inline rolls. |
| `roundup` | `0` | Make `\` integer division round up. |
| `limitmaxbarvalues` | `0` | When `--!t` sets `barN_value`, cap it at `barN_max`. |
| `dontnotifyobservers` | `0` | Don't notify [observer Mods](#for-mod-developers) of token changes made by `--!t`. |
| `explodingonesandaces` | `0` | Count 1s and maximums from explosion rerolls in `.Ones`/`.Aces`. |
| `nominmaxhighlight` | `0` | Always use the normal roll style. |
| `norollhighlight` | `0` | Show rolls without a highlight box. |

### Title area

| Setting | Default |
|---|---|
| `titlecardbackground` | `#1C6EA4` |
| `titlecardbackgroundimage` | (empty). CSS `background-image` value, for example `url('...')` or `linear-gradient(to right, Lavender, Indigo)`. |
| `titlecardgradient` | `0`. Any other value applies a built-in light vertical gradient. |
| `titlecardbottomborder` | `2px solid #444444;` |
| `titlefontface` | `Contrail One` |
| `titlefontsize` | `1.2em` |
| `titlefontlineheight` | `1.2em` |
| `titlefontweight` | `strong` |
| `titlefontstyle` | `normal` |
| `titlefontcolor` | `#FFFFFF` |
| `titlefontshadow` | `-1px 1px 0 #000, 1px 1px 0 #000, 1px -1px 0 #000, -1px -1px 0 #000;` |
| `titletextalign` | `center` |
| `subtitlefontface` | `Tahoma` |
| `subtitlefontsize` | `13px` |
| `subtitlefontcolor` | `#FFFFFF` |

### Card body

| Setting | Default |
|---|---|
| `tablebgcolor` | `#EEEEEE` (card background, normally hidden by rows) |
| `tableborder` | `2px solid #000000;` |
| `tableborderradius` | `6px;` |
| `tableshadow` | `5px 3px 3px 0px #aaa;` |
| `bodyfontface` | `Helvetica` |
| `bodyfontsize` | `14px;` |
| `bodybackgroundimage` | (empty). Setting it makes both row backgrounds transparent. |
| `lineheight` | `normal` |
| `oddrowbackground` / `evenrowbackground` | `#D0E4F5` / `#eeeeee` |
| `oddrowbackgroundimage` / `evenrowbackgroundimage` | (empty). Setting one makes that row background transparent. |
| `oddrowfontcolor` / `evenrowfontcolor` | `#000000` |
| `outputtagprefix` | (empty). Text added before each output tag. |
| `outputcontentprefix` | (a single space). Text added before each output content. |

### Emote area

| Setting | Default |
|---|---|
| `emotetext` | (empty) |
| `emotestate` | `visible`. Any other value hides the emote area. |
| `emotebackground` | `#f5f5ba` |
| `emotefont` | `Georgia` |
| `emotefontweight` | `bold` |
| `emotefontsize` | `14px` |
| `emotefontcolor` | (empty) |
| `emotesourcetokensize` / `emotetargettokensize` | `50` (pixels; give just the number) |
| `emotesourcetokenoverride` / `emotetargettokenoverride` | `0`. Set to an image URL to replace the token image. |

### Rolls and dice glyphs

| Setting | Default |
|---|---|
| `rollfontface` | `helvetica` |
| `rollhilightlineheight` | `1.0em` |
| `rollhilightcolornormal` | `#FFFEA2` |
| `rollhilightcolorcrit` | `#88CC88` |
| `rollhilightcolorfumble` | `#FFAAAA` |
| `rollhilightcolorboth` | `#8FA4D4` |
| `dicefontcolor` | `#1C6EA4` |
| `dicefontsize` | `3.0em` |
| `usehollowdice` | `0` |

Advanced: the full CSS of the roll boxes is stored in the settings `stylenormal`, `stylecrit`, `stylefumble`, `styleboth`, and `stylenone`. These can be replaced with `--#`. `!{settingname}` placeholders inside them are filled from the color/size settings.

### Buttons

| Setting | Default |
|---|---|
| `buttonbackground` | `#1C6EA4` |
| `buttonbackgroundimage` | (empty) |
| `buttontextcolor` | `White` |
| `buttonbordercolor` | `#999999` |
| `buttonfontsize` | `x-small` |
| `buttonfontface` | `Tahoma` |
| `buttonpadding` | `5px` |
| `buttonwidth` | `auto` |

### Settings with no current effect

These exist and can be set (and stored), but nothing in the current interpreter reads them: `allowplaintextinrolls` (plain text is always copied into the roll text), `hpbar`, `disablestringexpansion`, `disablerollvariableexpansion`, `disableparameterexpansion`, `disableattributereplacement`, and the crit/fumble thresholds `critd4`–`critd100` / `fumbled4`–`fumbled100`. To treat other results as crits, use [`roll;sethighlight`](#roll-highlighting).

---

## User Interaction

The Roll20 API cannot open dialogs or ask a player anything mid-script. Roll queries (`?{...}`) in a script are all asked **before** the script starts, even if the code containing them never runs. ScriptCards provides three tools to work around this.

### Information requests (`--i`)

An information request pauses the script, whispers the player a button, and resumes the script on the next line once the player clicks it and answers.

```
--iPromptText;ButtonCaption|type;VariableName;Prompt||type;VariableName;Prompt...
```

- **`PromptText`** is whispered to the player who ran the script. It is inline-formatted if `--#formatinforequesttext|1`.
- **`ButtonCaption`** is the label of the button.
- The content is one or more requests separated by `||`. Each request is `type;VariableName;Prompt`:

| Type | Asks for | Stored in `[&VariableName]` |
|---|---|---|
| `t` | A **target** token. `Prompt` is the label in Roll20's target picker. | The token ID |
| `q` | A **roll query**. `Prompt` is the query text without `?{` and `}`, so options work (`Pick one\|A\|B\|C`). | The answer |

```
!script {{
  --=Roll|1d4
  --?[$Roll.Raw] -eq 4|>Encounter
  --+|All is quiet.
  --X|

  --:Encounter|
  --iA random encounter! More information is needed.;Click to continue|q;Count;How many bugbears?|1|2|3|4||t;Spotter;Who spots them?
  --+Encounter!|[&Count] bugbears attack! [*[&Spotter]:t-name] saw them coming.
  --<|
}}
```

While waiting, the current pass sends no card. All variables, output lines, and the call stack are kept and the script continues where it left off. The answer is entered by whoever clicks the button.

The button is always whispered to the player who ran the script, using Roll20's `/w` with the player's display name. Roll20 matches whisper names only up to the first space, so players whose names share a first word (for example "Fred the Mighty" and "Fred Lionheart") may receive each other's prompts.

### Buttons

`[button]`, `[sheetbutton]`, and `[rbutton]` create clickable chat buttons. See [Buttons](#buttons) for the syntax and styling.

### Reentrant scripts

A reentrant script can be **re-entered at a label** by clicking an `[rbutton]`, with all of its variables intact. This is how you build menus and multi-step interactions.

1. Give the script a name with `--#reentrant|Name`. The name works like a file name for the saved state. Make it unique per user or character if several people may run it at once, for example `--#reentrant|Shop-[&SendingPlayerID]` or `--#reentrant|Shop @{selected|character_id}`. Also make it unique **per script**: if two different scripts use the same name (for example, both use only the character ID), they overwrite each other's state. Only the one started most recently can then be resumed, and clicking an old button from the other script jumps into the wrong script. A script-specific prefix such as `PlayerMenu_@{selected|token_id}` avoids this.
2. Output `[rbutton]Caption::Label;Value[/rbutton]` buttons.
3. End each pass with `--X|`. This saves the script's state (variables, arrays, hash tables, settings, pointers, repeating-section position) under the reentrant name.
4. When a button is clicked, the script runs again starting at `--:Label|`, with `Value` in `[&reentryval]` (case sensitive). Output from earlier passes is cleared, so each pass produces a new card. The `SendingPlayer...` variables describe whoever clicked.

`[&reentryval]` holds only the text between the first `;` and the next `;`, so encode any semicolons in `Value`. `Value` can contain anything else, including `|` and target token IDs such as `Name|@{target|token_id}`. (Before 4.0.0, a value ending in `-` followed by `|` and a token ID was cut short.)

```
!script {{
  --#reentrant|MagicShop-[&SendingPlayerID]
  --#title|Bubbling Brews
  --#whisper|self
  --~|array;define;Potions;Healing;Invisibility;Levitation
  --~|array;define;Prices;50gp;100gp;130gp

  --:MAIN_MENU|
  --+|"Welcome! How may I help you?"
  --+|[rbutton]Buy Potion::BUY[/rbutton] [rbutton]Leave::LEAVE[/rbutton]
  --X|

  --:BUY|
  --%i|0;[@Potions(maxindex)]
    --+|[rbutton][@Potions([&i])] ([@Prices([&i])])::BOUGHT;[&i][/rbutton]
  --%|
  --+|[rbutton]Never mind::MAIN_MENU[/rbutton]
  --X|

  --:BOUGHT|
  --+|The shopkeeper hands you a potion of [@Potions([&reentryval])].
  --^MAIN_MENU|

  --:LEAVE|
  --+|You leave the shop.
  --X|
}}
```

Saved reentrant and information-request state stays in memory until the sandbox restarts or you run `!sc-purgestachedscripts` (spelled exactly that way).

---

## Object Modification & Creation (`--!`)

`--!` statements change Roll20 objects directly. Changes take effect immediately, so you can read the new values back in the following lines.

```
--!type:id|property:value|property:value|...
```

| Statement | Acts on |
|---|---|
| `--!t:TokenID` | Token (graphic) properties |
| `--!a:CharacterOrTokenID` | Character sheet attributes |
| `--!c:CharacterID` | Character object properties (or Beacon sheet values) |
| `--!h:HandoutID` | Handout properties |
| `--!objecttype:ID` | Any Roll20 object (`graphic`, `page`, `player`, `campaign`, `door`, `tableitem`, and so on) |
| `--!x:TokenID` | Delete a token |
| `--!ot`, `--!oc`, `--!oh`, `--!ob`, `--!o#`, `--!oe`, `--!or` | Create objects (see [Creating objects](#creating-objects)) |

General rules:

- In `--!t`, `--!a`, `--!c` and `--!x`, the ID can be **`S`** or **`T`** to mean the [source/target](#card-settings-reference---) token (for `--!t` and `--!x`) or character (for `--!a` and `--!c`).
- `property:value` pairs are separated by `|`. Write a literal `|` in a value as `\\|`, or protect the value with a [`${ ... $}` block](#literal-text-blocks). In `--!ot`, `--!oh`, and `--!h`, you can also wrap a value in double quotes; the quotes are removed.
- In `--!t`, `--!a`, and `--!c`, a value of `+=N` or `-=N` adds to or subtracts from the current value (no bounds checking). If either value is not a number, the text is appended instead.
- In `--!t`, boolean properties accept `true`/`on`/`1` and `false`/`off`/`0`, and `toggle` or `flip` flips the current setting.
- `imgsrc` values are cleaned up automatically (converted to the `thumb` size Roll20 requires). Images must be in your own Roll20 library. Marketplace images cannot be set by the API, and trying logs a warning.
- Changes made by the API do **not** fire Roll20 events, so they will not trigger your [triggers](#triggers) or most other Mods. See [For Mod Developers](#for-mod-developers) for the observer mechanism.

### Tokens: `--!t`

```
--!t:@{selected|token_id}|bar1_value:5|bar1_max:10
--!t:[&TID]|bar3_value:+=1|showname:toggle|statusmarkers:blue,red
--!t:S|t-left:+=70
```

- Any token property can be set. A `t-` prefix on the property name is accepted and ignored.
- **`barN_value`**: with `--#limitmaxbarvalues|1` the value is capped at `barN_max`. If a Beacon sheet links the bar to a computed value, the character sheet value is written instead.
- **`barN_link:attributename`** links a bar to the represented character's attribute **by name**. ScriptCards looks up the attribute ID for you.
- **`currentside:N`** switches a multi-sided token to side N (0-based) and updates its image.
- **`night_vision_effect:Dimming`** is converted to `Dimming_0`. Use `Dimming_0.25` for 25%.
- If the HealthColors Mod is installed, it is notified of the change. Dynamic lighting on the token's page is refreshed.

### Character attributes: `--!a`

```
--!a:@{selected|character_id}|hp:+=5|hp^:30|!custom_counter:1
```

The ID can be a character ID or a token ID (its represented character is used). For each `name:value`:

| Prefix/suffix | Meaning |
|---|---|
| `name:value` | Set the current value of an existing attribute (name matching is case-insensitive). Nothing happens if it doesn't exist. |
| `!name:value` | Create the attribute if it doesn't exist. |
| `name^:value` | Set the **max** value instead of current. |
| `$name:value` | Set the value directly, **without** triggering the sheet's sheet workers. (By default, values are set with sheet workers so that dependent fields recalculate.) |
| `repeating_...` names | Created automatically if missing. |

`bio`, `notes`, and `gmnotes` cannot be set with `--!a` (use `--!c`).

To change a field in a repeating row, use the full attribute name, most easily obtained with `[*R>field]`:

```
--Rfind|[&CharID];Rations;repeating_inventory;itemname
--!a:[&CharID]|[*R>itemcount]:-=1
```

### Character objects: `--!c`

On standard sheets, `--!c` sets properties of the Roll20 **character object**: `name`, `avatar`, `bio`, `gmnotes`, `archived`, `inplayerjournals`, `controlledby`, and so on. `+=`/`-=` are supported. A special property sets the default token from a token on the map:

```
--!c:@{Macro_Mule|character_id}|defaulttoken:@{selected|token_id}
```

`bio` and `gmnotes` writes take effect, but Roll20 updates them asynchronously.

With `--#beaconsheet|1`, `--!c` instead writes **Beacon sheet values**: direct aliases, structured paths, and typed-collection fields. See [Beacon Sheet Support](#beacon-sheet-support-dd-2024-and-other-new-sheets).

### Handouts: `--!h`

```
--!h:[&HandoutID]|notes:"[b]Updated[/b] notes"|inplayerjournals:all
```

Sets handout properties. `notes` and `gmnotes` values are inline-formatted.

### Any object: `--!objecttype:id`

```
--!graphic:@{selected|token_id}|bar1_value:256
--!page:[*C:playerpageid]|showgrid:false
--!tableitem:[&EntryID]|avatar:https://s3.amazonaws.com/files.d20.io/images/.../max.png
--!player:[&SendingPlayerID]|speakingas:character^[&CharID]
```

Works with any Roll20 object type (`campaign`, `player`, `page`, `path`, `text`, `graphic`, `character`, `attribute`, `ability`, `handout`, `macro`, `rollabletable`, `tableitem`, `deck`, `card`, `hand`, `jukeboxtrack`, `custfx`, `door`, `pin` (map pins), and so on). Booleans accept `true`/`false`. In `speakingas`, write `^` where Roll20 expects `|`. `+=`/`-=` are **not** supported here.

### Deleting tokens

```
--!x:TokenID|Optional reason
--~|object;token;delete;TokenID1;TokenID2;...
```

Both delete graphic objects only, and log who ran the script and what was deleted. `--!x` accepts `S`/`T`. The function form accepts several IDs (`token` or `graphic`, and `delete` or `remove`).

### Z-order: `--z`

```
--z:graphic:TokenID|tofront
--z:token:TokenID|toback
```

### Creating objects

Every creation statement stores the new object's ID in a string variable. If creation fails, most store the text `OBJECT_CREATION_ERROR`.

**Token:** `--!ot:ReturnVar|property:value|property:value...`

```
!script {{
  --#sourcetoken|@{selected|token_id}
  --!ot:NewTID|name:"[*S:t-name] Copy"|left:[=[*S:t-left] + 70]|top:[*S:t-top]|width:[*S:t-width]|height:[*S:t-height]|imgsrc:"[*S:t-imgsrc]"|represents:[*S:t-represents]|showname:1
  --+New token|[&NewTID]
}}
```

Defaults: `subtype=token`, `layer=objects`, `pageid=` the player-ribbon page, `left=200`, `top=200`, `width=70`, `height=70`. Numeric properties that aren't numbers become 0. Boolean properties accept `true`, `yes`, `on`, or `1`. Quote values that contain a colon (such as URLs). Multi-sided tokens: `sides` URLs are cleaned like `imgsrc`.

**Character:** `--!oc:ReturnVar|CharacterName`

**Handout:** `--!oh:ReturnVar|name:"My Handout"|notes:"[b]Hello[/b]"|inplayerjournals:all`. `notes`/`gmnotes` are inline-formatted.

**Ability:** `--!ob:ReturnVar:CharacterID:AbilityName:TokenAction|ability macro text`. `TokenAction` is optional: `y` makes it a token action, anything else (or omitting it) does not. To put text in the macro that Roll20 would otherwise process when the script runs (`%{`, `@{`, `#`), build it from [string pieces](#building-strings-that-roll20-would-otherwise-interpret):

```
!script {{
  --&perc|%
  --&obrac|{
  --&cbrac|}
  --!ob:AbilID:@{selected|character_id}:CastBolt:y|[&perc][&obrac]Spell_Mule|Lightning-Bolt[&cbrac]
}}
```

**Rollable table:** `--!o#:ReturnVar|TableName;ShowToPlayers`. `ShowToPlayers` is `true`/`yes`/`1`, and the default is hidden.

**Table entry:** `--!oe:ReturnVar|TableID;EntryText;Weight;ImageURL`. `Weight` defaults to 1. To give an image, you must also give the weight.

```
!script {{
  --!o#:tableid|MySCTable
  --!oe:entryid|[&tableid];Entry 1
  --!oe:entryid|[&tableid];Entry 2;5
}}
```

**Repeating row:** `--!or:CharacterID:SectionName|field:current:max|field:current|...`. Leave `repeating_` off the section name; it is added for you. `max` is optional. Write `:` inside a value as `%3A`. The new row ID is stored in `[&SC_LAST_CREATED_ROWID]`. ScriptCards does not check that the section exists on the sheet.

```
--!or:@{selected|character_id}:proficiencies|prof_type:LANGUAGE|name:Abyssal
--!or:@{selected|character_id}:npcaction|name:Mega Bite|attack_flag:on|attack_tohit:8|attack_damage:1d4 + 3|attack_damagetype:piercing
```

(With `--#beaconsheet|1`, `--!or` creates the row through the Beacon adapter. See [Beacon](#beacon-sheet-support-dd-2024-and-other-new-sheets).)

---

## Repeating Sections

Repeating sections (attacks, inventory, spells, NPC actions, and so on) are lists of rows on a character sheet. ScriptCards loads **one row at a time** into memory with `--R` statements, and you read its fields with `[*R:field]`.

### Loading a row: `--R`

| Statement | Loads |
|---|---|
| `--Rfirst\|CharID;section` | The first row of `section` (for example `repeating_attack`). |
| `--Rnext\|` | The next row of the section loaded with `first`/`byindex`/`bysectionid`. |
| `--Rbyindex\|CharID;section;N` | Row N (0-based, like Roll20's `$0`). |
| `--Rbysectionid\|CharID;section;RowID` | The row with that row ID. Add `;1` (or `;i`) for a case-insensitive ID match. |
| `--Rfind\|CharID;Text;section;field` | The first row whose `field` equals `Text` exactly. |
| `--Rsearch\|CharID;Pattern;section;field` | The first row whose `field` matches `Pattern` as a case-insensitive regular expression (escape special characters such as `+` with `\`). |
| `--Rdump\|` | Logs every field of the current row to the API console. |

Row order follows the sheet's display order. If no row is found, or `next` moves past the last row, row references return the text **`NoRepeatingAttributeLoaded`**.

### Reading row data: `[*R...]`

| Reference | Returns |
|---|---|
| `[*R:field]` | Value of `field` in the current row. |
| `[*R:field^]` | Max value of `field`. |
| `[*R>field]` | The **full attribute name** (for example `repeating_attack_-Mxyz_atkname`), for use with `--!a` or other Mods. |
| `[*R:$fieldlist$]` | All field names in the current row, `\|`-separated. |
| `[*R:CharID:section:N:field]` | `field` in row N. This also changes the current row (see the note below). |
| `[*R>CharID:section:N:field]` | The full attribute name of that field. |
| `[*R:CharID:section:rowcount]` | Number of rows in the section. |

The row ID of the current row is available as `[*R:xxxActionIDxxxx]` after `find`/`search`.

**Indexed references change the current row.** After `[*R:CharID:section:N:field]`, short `[*R:field]` references read from row N of that section. This is faster for reading several fields of the same row, because the full form searches the section every time:

```
--&Name|[*R:[&CharID]:repeating_npcaction:2:name]
--&Desc|[*R:description]          (also from row 2)
```

> **Current behavior:** the indexed form updates the row *data* but not the remembered character, section name, or row index. After using it, don't rely on `[*R>field]` or `--Rnext` until you load a row again with `--Rfirst`, `--Rbyindex`, `--Rfind`, and so on. Use `[*R>CharID:section:N:field]` to get attribute names by index.

### Walking every row

```
!script {{
  --#title|NPC Actions
  --#sourcetoken|@{selected|token_id}
  --Rfirst|[*S:character_id];repeating_npcaction
  --:LOOP|
  --?"[*R:name]" -eq "NoRepeatingAttributeLoaded"|DONE
  --+[*R:name]|[*R:description]
  --Rnext|
  --^LOOP|
  --:DONE|
}}
```

### Following a link between sections

```
--Rfirst|@{selected|character_id};repeating_attack
--&ItemID|[*R:itemid]
--Rbysectionid|@{selected|character_id};repeating_inventory;[&ItemID]
--+Item|[*R:itemname]
```

### Other repeating-section tools

- Arrays: [`array;fromrepeatingsection`](#array-functions) (one field from every row) and `array;fullrepeatingsection` (several fields per row).
- Hash tables: [`hash;fromrepeatingsection`](#hash-table-functions) and `hash;fromrepeatingrow`.
- Copy rows between characters: [`repeatingrow;copybyindex` / `copybyfieldmatch` / `copyfromdatagrid`](#repeating-row-functions).
- Create rows: [`--!or`](#creating-objects).

---

## Built-in Functions (`--~`)

```
--~ResultVariable|category;function;param1;param2;...
```

The **tag** names the variable that receives the result (leave it empty if the function returns nothing). The content is the category, the function, and its parameters, separated by `;` (or the current `parameterdelimiter`). Category and function names are case-insensitive. Results are string variables unless noted as **roll** variables.

### Array functions

Category `array`. "Count" means the number of items is returned in `ResultVariable` (if given).

| Function | Parameters | Effect |
|---|---|---|
| `define` | `Array;item1;item2;...` | Create (or replace) an array. |
| `add` | `Array;item1;item2;...` | Append items (creates the array if needed). |
| `remove` | `Array;item1;item2;...` | Remove every item equal to any of the values. An array left empty is deleted. |
| `removeat` | `Array;index` | Remove the item at an index. |
| `replace` | `Array;old;new` | Replace every item equal to `old`. |
| `setatindex` | `Array;index;value` | Set the item at an index (or append at `index` = length). |
| `sort` | `Array[;desc]` | Sort alphabetically (`desc...` reverses). |
| `numericsort` | `Array[;desc]` | Sort numerically. |
| `indexof` | `Array;value` | Index of the first matching item, or `ArrayError`. |
| `getlength` / `getcount` | `Array` | Number of items (`ArrayError` if missing). |
| `stringify` | `Array[;separator]` | Join items into a string (default separator `;`). |
| `fromstring` | `Array;delimiter;text` | Split text into an array. |
| `fromkeys` / `fromhashtablekeys` | `Array;HashTable` | Array of a hash table's keys. |
| `fromrollvar` | `Array;RollVar;rolled\|kept\|dropped` | The individual dice of a roll. |
| `fromtable` | `Array;TableName` | Entry names of a rollable table. Count. |
| `fromtable` / `fromrollabletable` | `Array;TableName;name\|text\|avatar\|image\|both` | Entry names, image URLs, or `name\|url`. |
| `fromtableweighted` | `Array;TableName` | Entry names, each repeated by its weight. Count. |
| `fromrepeatingsection` / `fromrepsection` | `Array;CharID;section;field` | `field` from every row. |
| `fullrepeatingsection` / `fullrepsection` | `Array;CharID;section;field1:field2:...;separator` | Several fields from every row, joined by `separator`. |
| `attributes` | `Array;CharID[;NameStartsWith]` | Attribute object IDs on a character. |
| `abilities` | `Array;CharID[;NameStartsWith]` | Ability object IDs on a character. |
| `properties` | `Array;ObjectID[;StartsWith]` | *(Experimental.)* Top-level key names of an object (type detected automatically). Also logs the object's attributes to the console. |
| `objects:type` | `Array[;NameStartsWith[;CharID]]` | IDs of all objects of a Roll20 type, for example `array;objects:handout;Notes;Lore`. Matches against `name` (players: display name; jukebox tracks: title; text objects: text). |
| `pagetokens` | `Array;TokenOrPageID[;filter;filter...]` | Graphics on a page (or on the given token's page). Count. See filters below. |
| `pagedoors` | `Array;TokenOrPageID` | Doors on a page. Count. |
| `selectedtokens` | `Array` | IDs of the selected tokens. Count. |
| `statusmarkers` | `Array;TokenID` | Active status markers on a token. |
| `fromplayerlist` | `Array` | Player IDs of all non-GM players. |
| `fromgmplayerlist` | `Array` | Player IDs of all GMs. |
| `fromcontrolledcharacters` | `Array;PlayerID` | IDs of characters that player controls. |

**Index-based access** (older style): each array also has a current position, used by `getfirst`, `getnext`, `getprevious`, `getlast`, `getcurrent` (each returns an item, or `ArrayError` past either end), `getindex`, and `setindex;Array;N`. `[@Array(N)]` references and `foreach` loops are usually simpler.

**`pagetokens` filters.** Filters are applied one after another and can only remove tokens:

| Filter | Keeps |
|---|---|
| `char` / `chars` | Tokens that represent a character |
| `graphic` / `graphics` | Tokens that do **not** represent a character |
| `npc` / `npcs` | Tokens whose character has no controlling player |
| `pc` / `pcs` | Tokens whose character has a controlling player |
| `attr:Name=Value` / `attr:Name~=Text` | Character attribute equals / contains (case-insensitive) |
| `prop:Name=Value` / `prop:Name~=Text` | Character object property equals / contains |
| `tprop:Name=Value` / `tprop:Name~=Text` | Token property equals / contains |

```
--~Count|array;pagetokens;Tokens;@{selected|token_id};npc;attr:npc_type~=undead
--~|array;pagetokens;Tokens;@{selected|token_id};tprop:name~=goblin
```

### Hash table functions

Category `hash` or `hashtable`.

| Function | Parameters | Effect |
|---|---|---|
| `set` | `Table;Key1==Value1;Key2==Value2;...` | Set several keys at once. |
| `clear` | `Table` | Remove every key. |
| `fromobject` | `Table;objecttype;ObjectID` | One key per property of the object. |
| `fromjson` | `Table;JSONtext` | Flatten a JSON object into keys (nested keys joined with `_`, array items numbered). The JSON cannot contain the parameter delimiter. |
| `fromrepeatingsection` | `CharID;section;keyfield;Table` | Every row, with keys `<keyfield value>_<field>` plus `<keyfield value>_sectionid`. `keyfield` must be lowercase. |
| `fromrepeatingrow` | `CharID;section;RowID;Table` | One row, with keys named after its fields. |
| `getjukeboxtracks` | `Table` | `TrackName` → track ID, plus `TrackName-playing`, `TrackName-loop`, `TrackName-volume`. |
| `getplayerspecificpages` | `Table` | Player ID → page ID for players split off the ribbon. |
| `setplayerspecificpages` | `Table` | Write that table back to the campaign. Leave the table name empty to return everyone to the ribbon. |

In the repeating-section conversions, values that contain `@{`, `[[`, or `{{` are stored as `Unsupported (AttrRef)`, `Unsupported (InlineRoll)`, or `Unsupported (TemplateRef)`.

### String functions

Category `string` (also `strings` or `stringfuncs`). These store their result in a variable. The [inline string modifiers](#string-modifiers-name) are often more convenient.

| Function | Parameters | Result |
|---|---|---|
| `length` / `strlength` | `text` | **Roll** variable: number of characters. |
| `tolowercase` / `touppercase` / `totitlecase` | `text` | Converted text. |
| `trim` | `text` | Leading/trailing spaces removed. |
| `onlynumbers` | `text` | Digits only (keeping a leading `-`). |
| `nonumbers` | `text` | Digits removed. |
| `striphtml` | `text` | HTML tags removed. |
| `linefeedstobr` / `linefeedstobrs` / `striplinefeeds` | `text` | Line breaks replaced with `<br>`. |
| `brtolinefeed(s)` / `brstolinefeed(s)` | `text` | `<br>` tags replaced with line breaks. |
| `before` / `after` | `search;text` | Text before/after the first `search` (whole text if not found). |
| `left` / `right` | `count;text` | First/last `count` characters. |
| `stripchars` | `characters;text` | Every listed character removed. |
| `substring` | `start;length;text` | `length` characters from 1-based `start`. |
| `replace` / `replaceall` | `search;replacement;text` | First/every occurrence replaced (`replaceall` does nothing if `replacement` contains `search`). |
| `split` | `delimiter;text` | Pieces in string variables `Result1`, `Result2`, ..., and the count in **roll** variable `ResultCount`. |
| `replaceencoding` | `text` | `%xx` URL encodings (brackets, braces, quotes, `%`, `&`, `+`, `-`, `/`, `=`, `<`, `>`, and others) decoded. |
| `bytes` | `VariableName` | Logs the character codes of a string variable to the console (debugging). |

### Math functions

Category `math` (also `round` or `range`). These return **roll** variables except `angle`.

| Function | Parameters | Result |
|---|---|---|
| `min` / `max` | `exprA;exprB` | The smaller/larger of two roll expressions. |
| `clamp` | `value;low;high` | `value` limited to the range. |
| `abs` | `number` | Absolute value. |
| `sqrt` / `squareroot` | `number` | Square root. |
| `floor` / `down` | `number` | Rounded down. |
| `ceil` / `up` | `number` | Rounded up. |
| `round` / `closest` | `number` | Rounded to nearest. |
| `angle` | `TokenID1;TokenID2` | String variable: angle in degrees from token 1 to token 2. |

### Distance functions

No category. These return **roll** variables, measured between token centers.

| Function | Result |
|---|---|
| `distance` / `chebyshevdistance` | Grid units, diagonals count as 1 (D&D 5E style). |
| `euclideandistance` | Straight-line distance in grid units. |
| `manhattandistance` / `taxicabdistance` | Horizontal + vertical grid units. |
| `euclideanpixel` | Straight-line distance in pixels. |
| `euclideanlong` | Straight-line distance, converted to grid units after measuring (more accurate over long distances). |

```
--~Range|distance;@{selected|token_id};@{target|token_id}
--+Range|[$Range.Raw] squares
```

### Turn order functions

Category `turnorder`.

| Function | Parameters | Effect |
|---|---|---|
| `clear` | — | Empty the turn tracker. |
| `next` / `advance` | — | Move the first entry to the end. |
| `previous` / `rewind` | — | Move the last entry to the front. |
| `sort` | `[a\|u]` | Sort descending (`a...`/`u...` for ascending). |
| `getcurrentactor` | — | Token ID of the first entry. |
| `findtoken` | `TokenID` | That token's initiative value. |
| `addtoken` | `TokenID;value[;custom;formula]` | Add a token. |
| `replacetoken` | `TokenID;value[;custom;formula]` | Update the token's entry, or add it. |
| `removetoken` | `TokenID` | Remove the token's entries. |
| `addcustom` | `Label;value[;formula;placement]` | Add a custom entry. `placement` is `top`, `bottom`, `before:TokenID`/`above:...`, or `after:TokenID`/`below:...`. |
| `removecustom` | `Label` | Remove custom entries with that label. |

```
--~|turnorder;addcustom;Lair Action;20;;top
--~Actor|turnorder;getcurrentactor
```

### System functions

Category `system`.

| Function | Parameters | Effect |
|---|---|---|
| `date` | `getdatetime\|getdate\|gettime\|getraw\|gettimestamp` | Current date/time in the `timezone` setting (`getraw`/`gettimestamp` = milliseconds since 1970). |
| `playerisgm` | `PlayerID` | `1` or `0`. |
| `readsetting` | `settingname` | Value of a card setting (`UnknownSetting` if not found). |
| `findability` | `CharacterName;AbilityName` | Ability object ID, or `AbilityNotFound`. |
| `runaction` / `runability` | `CharID;AbilityName;p1;p2;...` | Send an ability's macro text to chat, replacing `[REPL1]`, `[REPL2]`, ... with the parameters and `-_-_` with `--`. |
| `dumpvariables` | `rolls\|string\|array\|hash` | Log all variables of that kind to the console. |
| `dropoutputlines` | `direct\|gmonly\|all\|both` | Discard the output lines generated so far. |

`runaction` sends the macro as the API, so it has no selected tokens or player context. Interactive pieces (targets, queries) in the called macro won't work. Pass IDs as parameters instead:

```
--~|system;runaction;@{Macro_Mule|character_id};SetMarker;@{selected|token_id};+;blue
```

### Character functions

| Function | Effect |
|---|---|
| `character;runability;CharOrTokenID;AbilityName` | Send an ability's macro to chat as the character. Bare `@{attr}` references in the macro are pointed at that character. |

### Attribute functions

| Function | Effect |
|---|---|
| `attribute;set;CharID;AttrName;Value` | Delete any existing attributes with that name and create a new one with `Value` (no sheet workers). An empty value just deletes. With `--#beaconsheet\|1`, writes through the Beacon adapter instead. |

### Repeating row functions

Category `repeatingrow`. Each stores the new row ID in `[&SC_LAST_CREATED_ROWID]`.

| Function | Parameters | Effect |
|---|---|---|
| `copybyindex` | `SourceCharID;DestCharID;section;rowindex[;destsection]` | Copy one row (by 0-based index) to another character, optionally into a different section. |
| `copybyfieldmatch` | `SourceCharID;DestCharID;section;field;value[;destsection]` | Copy the first row whose `field` matches `value`. |
| `copyfromdatagrid` | `CharID;section;DataGrid;row` | Create a row from a [DataGrid](#datagrids) row (`row` is a number or `Column=Value`). Each column becomes a field. Columns beginning with `__` are skipped. Not available on Beacon sheets. |

```
--~|repeatingrow;copybyfieldmatch;@{selected|character_id};@{target|character_id};repeating_spell-1;spellname;Hunter's Mark;repeating_spell-2
```

### Other functions

| Function | Effect |
|---|---|
| `datagrid;fromhandout;...` | Load a [DataGrid](#datagrids). |
| `roll;sethighlight;RollVar;style` | Set a roll's [highlight style](#roll-highlighting). |
| `object;token;delete;ID;...` | [Delete tokens](#deleting-tokens). |
| `getselected` (no category) | String variables `Result1`, `Result2`, ... with the selected token IDs, and `ResultCount` (string and roll). |
| `stateitem;write;rollvariable\|stringvariable\|array` | Save the variable named in the tag to a single persistent slot for that type. |
| `stateitem;read;rollvariable\|stringvariable\|array` | Load that slot into the variable named in the tag. |

---

## Persistent Storage

ScriptCards can keep data between script runs and sessions in three ways.

### Stored settings groups

```
--ssettings|GroupName      (save every setting that differs from the default)
--lsettings|GroupName      (apply a saved group)
```

Settings groups are ideal for consistent card styling. Save a "theme" once and load it at the top of each script. Settings set after the load still override it. The statement keywords are case-insensitive. The group name is case sensitive.

Settings groups (and the variable sets below) are stored in Roll20's persistent `state` object for the game, not on a character, so they do **not** travel with characters when you transmogrify them into another game. Use [typed storage](#typed-storage-on-scriptcards_storage) if you need that.

**A group named `Default` is applied automatically at the start of every script.**

Manage groups from chat:

| Command | Effect |
|---|---|
| `!sc-liststoredsettings` | List groups, with Show and Delete buttons. |
| `!sc-liststoredsettings GroupName` | List a group's settings, with Edit, Delete, and Add buttons. |
| `!sc-deletestoredsettings GroupName` | Delete a group. |
| `!sc-addstoredsetting Group\|setting\|value` | Add a setting to a group. |
| `!sc-editstoredsetting Group\|setting\|value` | Change a setting in a group. |
| `!sc-deleteindividualstoredsetting Group\|setting` | Remove a setting from a group. |
| `!sc-purgestoredsettings` | Delete all groups. |

### Stored variable sets

```
--srollvariables|SetName     --lrollvariables|SetName
--sstringvariables|SetName   --lstringvariables|SetName
```

These save **all** roll or string variables in the script under a name, and load them back. Loaded variables overwrite same-named variables and leave others alone.

### Typed storage on `ScriptCards_Storage`

Create a character named exactly `ScriptCards_Storage` and restart the sandbox. You can then save and load specific variables as attributes on that character. Because the data lives on a character, you can inspect it on the sheet and transmogrify it into other games.

```
--s<type>[prefix]|Name1;Name2;...
--l<type>[prefix]|Name1;Name2;...
```

| Type | Saves/loads | Attribute name |
|---|---|---|
| `$` | Roll variables | `SCR_prefix-Name` |
| `&` | String variables | `SCS_prefix-Name` |
| `@` | Arrays | `SCA_prefix-Name` |
| `:` | Hash tables | `SCH_prefix-Name` |
| `#` | Settings (`allsettings` = every non-default setting) | `SCT_prefix-Name` |

- List variable **names**, not references. `--s&|Gold` is correct. `--s&|[&Gold]` would try to save a variable named after Gold's value.
- The optional prefix keeps separate copies of the same name, for example per character: `--s&[*S:character_id]|Gold` and `--l&[*S:character_id]|Gold`. Without a prefix, the attribute is `SCS_-Gold`.
- Saving an empty hash table deletes its stored attribute.
- `--#storagecharid|CharID` makes both saves and loads use another character instead of `ScriptCards_Storage`. Set it before the `--s` or `--l` statement. Starting with 3.0.27, `--#storagecharacterid|CharID` also works; in earlier versions that spelling was silently ignored. (Before 3.0.26, a bug made saves ignore this setting and always write to `ScriptCards_Storage`.)

```
!script {{
  --h:Fruits("Mango-Cost")|2sp
  --~|array;define;FruitNames;Apple;Mango
  --s:|Fruits
  --s@|FruitNames
}}

!script {{
  --l:|Fruits
  --l@|FruitNames
  --%f|foreach;FruitNames
    --+[&f]|[:Fruits("[&f]-Cost")]
  --%|
}}
```

For a single value of each type, see also [`stateitem`](#other-functions).

---

## Other Statement Types

### API calls (`--@`)

```
--@modcommand|parameters
```

Sends `!modcommand parameters` to chat as the player running the script. Because `--` would end the ScriptCards statement, write `_` instead: an `_` at the start or after a space becomes `--`.

```
--@token-mod|_ids [&TID] _set statusmarkers|blue
--@alter|_target|@{target|token_id} _bar|3 _amount|-[$Damage]
```

> Mods called this way can't tell who the player is. Mods that check permissions (for example TokenMod's `--ids`) may need to be configured to allow players (`!token-mod --config players-can-ids|on`).

**Deferring meta-script syntax.** Meta Mods such as SelectManager, Fetch, and Muler process their syntax when the ScriptCards command itself is sent. To have them process it on the generated `!modcommand` instead, insert the deferral character (`^` by default, changeable with `--#deferralcharacter`). ScriptCards removes it when making the call:

| Write | Sent as | For |
|---|---|---|
| `{^&select ...}` | `{&select ...}` | SelectManager |
| `@^(...)` and `*^(...)` | `@(...)` and `*(...)` | Fetch |
| `get^.` and `set^.` | `get.` and `set.` | Muler |

```
--@token-mod|{^& select Quej Gr'stra} _on showname
```

### Echo to chat (`--e`)

```
--eSpeakerName|text to send
```

Sends text to chat as `SpeakerName` (any name, not necessarily a character), separately from the card. Chat commands work:

```
--eThe Ghost|/em hovers around @{selected|character_name}... BOO!
```

A whisper sent this way (`/w Name text`) reaches the recipient, but the sender (and the GM) won't see a copy, because Roll20 treats the message as coming from the API. Echo a second copy to `/w gm` if you need one.

### Audio (`--a`)

```
--a|TrackName
```

Plays a jukebox track by its (case-sensitive) title. A missing track logs a warning.

### Visual effects (`--v`)

| Statement | Effect location |
|---|---|
| `--vtoken\|TokenID effect` | Center of a token |
| `--vbetweentokens\|TokenID1 TokenID2 effect` | From token 1 toward token 2 (for beam-style effects) |
| `--vpoint\|X Y effect` | Map coordinates in pixels (0 0 = top left) on the player page, or on `--#activepage` if set to a page ID |
| `--vline\|X1 Y1 X2 Y2 effect` | Between two points |

`effect` is `type-color`, all lowercase:

- Types: `bomb`, `bubbling`, `burn`, `burst`, `explosion`, `glow`, `nova`, and the directional `beam`, `breath`, `missile`, `splatter` (use these with `betweentokens` or `line`).
- Colors: `acid`, `blood`, `charm`, `death`, `fire`, `frost`, `holy`, `magic`, `slime`, `smoke`, `water`.

The name of a **custom effect** from your game also works. For `token` and `point`, the effect `ping` pings the location, and adding `moveall` re-centers everyone's view on it.

```
--vtoken|@{selected|token_id} nova-water
--vbetweentokens|@{selected|token_id} @{target|token_id} beam-acid
--vpoint|250 250 explosion-magic
--vtoken|@{selected|token_id} ping moveall
```

### Wait / delay (`--w`)

**Delayed statement:** `--wSeconds:statement|content` runs a single statement after a delay, as a separate mini-script. References are resolved when the delay is scheduled. The mini-card is hidden, or just its title is hidden if the delayed statement is an output line (`+` or `*`).

```
!script {{
  --w3:a|Spell_FireBurst
  --w4:vtoken|@{selected|token_id} nova-fire
  --w5:!t:@{selected|token_id}|left:250
  --w6:+Boom|The fireball explodes!
}}
```

**Pause:** `--w|Seconds` stops the whole sandbox for up to 10 seconds. Use it sparingly: long or repeated pauses can make Roll20 think the sandbox is stuck.

### Data statements (`--d`)

A BASIC-style `DATA`/`READ` queue:

| Statement | Effect |
|---|---|
| `--d!\|value1;value2;"value; with delimiter"` | Define data. All `--d!` lines are loaded before the script runs, in order, wherever they appear. |
| `--dVariableName\|` | Read the next value into a string variable (`EndOfDataError` when the data runs out). |
| `--d<\|` | Restore: start reading from the first value again. |

```
!script {{
  --d!|Goblin;7;Orc;15;Ogre;59
  --%i|1;3
    --dName| --dHP|
    --+[&Name]|[&HP] HP
  --%|
}}
```

### Console log (`--\`)

```
--\|The value of Roll is [$Roll.Raw]
--log|The value of Roll is [$Roll.Raw]
```

Writes the content (with references resolved) to the API console. `--log|` does the same thing as `--\|` and is easier to read. The tag must be exactly `log` (in any capitalization). Other tags that start with `l` are [load statements](#persistent-storage).

`--log|` was added in 3.0.27. (Before 3.0.27, if the text didn't contain another `|`, `--\|text` logged `/Error - No Line Content Specified` instead of the text.)

---

## Libraries

A library is a collection of reusable procedures stored in a handout, which any script can include.

### Creating a library

1. Create a handout named `ScriptCards Library <name>`, for example `ScriptCards Library snlib`. The name is case sensitive.
2. Put the library code in the handout's **Notes**. It is written like any other ScriptCards code, but without the `!script {{ }}` wrapper. The library reader removes paragraph and line-break markup, but other rich-text formatting, and invisible characters added by the browser, can break the code. Don't type or edit library code in Roll20's handout editor. Instead:
   - Click in the Notes field, select everything (Ctrl+A), and paste as **plain text** with **Ctrl+Shift+V** (or right-click → *Paste as plain text*). A normal paste brings in background and text colors and other HTML.
   - Chrome, Edge, and Brave can add HTML even when you paste as plain text (Firefox generally doesn't). With these browsers, use the **single-line** version of the library: the `-oneline` files in the repository, or your own code joined into one line (in Notepad++: Ctrl+A, then Ctrl+J). Line breaks don't matter to ScriptCards.
   - Keep the master copy in a text editor and paste the whole library again after every change.

Library code is **not** processed by Roll20's chat server, so it cannot use `@{...}` attribute references or `?{...}` roll queries. Use `[*...]` references and pass values in as parameters instead.

### Using a library

```
!script {{
  +++dnd5elib+++
  --#targettoken|@{target|token_id}
  -->Lib5E_CheckDamageModifiers|ResistType;fire
  --=Damage|2d10 [&ResistType]
  --+Fire damage|[$Damage]
}}
```

- Include libraries with `+++name+++`. It can be placed anywhere in the script and does not need a `--` line. List several libraries in **one** directive, separated by semicolons: `+++snlib;dnd5elib;MyLib+++`. The name must exactly match the part of the handout name after `ScriptCards Library `.
- Libraries can't include other libraries. The `+++` directive is processed once, before the script runs (it has to be, so that all labels are known), so a `+++` line inside a library does nothing. List every library the script needs in the script's own directive. For the same reason a library can't be included conditionally.
- The library code is appended to the end of your script, after an automatic `--X|`. Its procedures can be called just like procedures in your own script.
- If two libraries (or your script and a library) define the same label, the last one wins and a warning is logged. Prefix your library's labels (for example `Lib5E_` for public procedures and `_Lib5E_` for internal ones) to avoid collisions.
- Library handouts are read when the sandbox starts and re-read whenever any handout changes.

### Detecting an optional library

A missing library is silently skipped. To make a library optional, give it a trivial procedure that sets a flag, and test the flag:

```
+++ActionMenuAddons+++
-->LibAMA_CHECK_FOR_LIBRARY|UseAddons
--?"[&UseAddons]" -eq "1"|[
  --/|...features that need the library...
--]|
```

```
--:LibAMA_CHECK_FOR_LIBRARY|ReturnVariableName
--&[%1%]|1
--<|
```

If the library isn't present, the call logs an "undefined label" error and `UseAddons` stays empty.

### Example libraries

The [libraries folder](https://github.com/kjaegers/ScriptCards/tree/main/ScriptCards_Examples/libraries) on GitHub contains ready-to-use libraries. Each one documents its procedures in comments at the top. Files with "oneline" in the name are single-line versions of the same libraries.

| Library | Handout name | Purpose |
|---|---|---|
| `systemneutrallib.scard` | `ScriptCards Library snlib` | General Roll20 utilities (status markers, turn order, and more) for any game system. |
| `5Elib.scard` | `ScriptCards Library 5Elib` | Newer D&D 5E utility library. |
| `dnd5elib.txt` | `ScriptCards Library dnd5elib` | Original D&D 5E library (damage resistances, spell slots, resources, global modifiers, Divine Smite dice). Some procedures require ChatSetAttr. |
| `libNameGen.scard` | `ScriptCards Library namegen` | Random name generation. |
| `ActionMenuAddons.scard` | `ScriptCards Library ActionMenuAddons` | Optional extensions for the 5E Character Action Menu. |

---

## Triggers

Triggers run a ScriptCard automatically when something happens in the game, such as a token moving, an attribute changing, the page changing, or a message appearing in chat. You don't need to write any JavaScript.

### Setting up

1. Create a character named exactly **`ScriptCards_Triggers`** and **restart the sandbox**. The console logs `ScriptCards Triggers Active. Trigger Character ID is ...`.
2. Add an **ability** to that character for each event. The ability name is the event name (see the table below), and its action is the script to run.
3. Put the line `--/|TRIGGER_REPLACEMENTS` in the script. ScriptCards replaces it with `--&` statements that set string variables describing the event.

Example ability named `change:campaign:playerpageid`:

```
!script {{
  --/|TRIGGER_REPLACEMENTS
  --#title|The action moves to...
  --#activepage|[&NewPageID]
  --+|[c][b][*P:name][/b][/c]
}}
```

### Supported events

| Ability name | Fires when | Variables |
|---|---|---|
| `change:attribute:AttrName` | The named attribute changes (on any character). | `AttributeOld<prop>`, `AttributeNew<prop>` |
| `add:attribute` | An attribute is created. | `AttributeAdded` (ID) |
| `add:character` | A character is created. | `CharAdded` (ID) |
| `change:character` | A character object changes. | `CharChanged` (ID), `CharOld<prop>`/`CharNew<prop>` (also as `CharacterOld<prop>`/`CharacterNew<prop>`) |
| `add:graphic` | A graphic/token is created. | `GraphicAdded` (ID) |
| `change:graphic` | A graphic changes. | `GraphicOld<prop>`, `GraphicNew<prop>` (except notes, gmnotes, bio) |
| `destroy:graphic` | A graphic is deleted. | `GraphicRemoved<prop>` |
| `add:door` / `change:door` / `destroy:door` | Door created / changed / deleted. | `DoorAdded`; `DoorOld<prop>`/`DoorNew<prop>`; `DoorRemoved<prop>` |
| `add:pin` / `change:pin` / `destroy:pin` | Map pin created / changed / deleted. | `Pin` (ID of the new pin); `PinOld<prop>`/`PinNew<prop>`; `PinRemoved<prop>` |
| `add:page` / `change:page` / `destroy:page` | Page created / changed / deleted. | `PageAdded`; `PageOld<prop>`/`PageNew<prop>`; `PageRemoved<prop>` |
| `change:campaign:playerpageid` | The player ribbon moves. | `PreviousPageID`, `NewPageID` |
| `change:campaign:turnorder` | The turn order changes. | (none) |
| `chat:message:Text` | A chat message containing `Text` is posted. | `TriggerWho`, `TriggerPlayerID`, `TriggerType`, `TriggerContent` |

`<prop>` is the Roll20 property name exactly as Roll20 spells it, including leading underscores. For example: `AttributeOldcurrent`, `AttributeNewmax`, `AttributeOld_characterid`, `GraphicNewleft`, `DoorNewisOpen`. Variable names are case sensitive. Several abilities can share the same event name, and all of them will run (except for TokenMod changes; see [TokenMod integration](#tokenmod-integration)).

For `change:` events, ScriptCards provides every property the object had before and after the change. Compare the old and new values to see what changed:

```
Ability name: change:attribute:hp
!script {{
  --/|TRIGGER_REPLACEMENTS
  --?[&AttributeNewcurrent] -ge [&AttributeOldcurrent]|DONE
  --#title|Ouch!
  --+[*[&AttributeNew_characterid]:character_name]|took [=[&AttributeOldcurrent] - [&AttributeNewcurrent]] damage
  --:DONE|
}}
```

> **Important:** Roll20 fires these events only for changes made in the Roll20 interface, **not** for changes made by Mods. Changing a token with `--!t` or another Mod does not trigger `change:graphic`. The exception is TokenMod (see below).

### Chat message triggers

- The ability name is `chat:message:` followed by the text to watch for. Ability names can't contain spaces, so use dashes. Dashes in the ability name match spaces in the message. Matching is **case sensitive**.
- The script **must** contain `--/|TRIGGER_REPLACEMENTS`. If it doesn't, an error is logged and the trigger is skipped. The replacement adds a hidden marker to the trigger's own output so that a trigger can't fire on its own card.
- `TriggerType` is the Roll20 message type: `general`, `rollresult`, `gmrollresult`, `emote`, `whisper`, `desc`, or `api`.
- Chat triggers are switched on at sandbox start only if at least one `chat:message:` ability exists then. After adding your first one, restart the sandbox.

```
Ability name: chat:message:FAILED-1-of-3
!script {{
  --/|TRIGGER_REPLACEMENTS
  --+[&TriggerWho]|failed their first death save!
}}
```

### TokenMod integration

If the `ScriptCards_Triggers` character has an attribute `listen_to_tokenmod` with a current value of `1` when the sandbox starts, ScriptCards observes changes made by TokenMod and runs your `change:graphic` trigger for them (with `GraphicOld<prop>`/`GraphicNew<prop>` variables).

> **Current behavior:** for TokenMod changes, only the **first** `change:graphic` ability found runs, even if you have several. Interface changes run all of them. This is a known issue to be fixed. Until then, if you rely on TokenMod observation, put all of your `change:graphic` handling in one ability.

---

## Running Scripts from Handouts

*(Added in v3.0.24a, experimental.)* `!sc-runhandout` runs a script stored in a handout, which makes long scripts much easier to edit and share.

```
!sc-runhandout HandoutNameOrID [--option|value ...]
```

| Option | Effect |
|---|---|
| `--field\|notes` or `--field\|gmnotes` | Field containing the script (default `notes`). Alias: `--handoutfield`. |
| `--select\|id1,id2,...` | Use these token IDs for `SC_SelectedTokens` instead of the current selection. Aliases: `--selected`, `--selectedtoken`, `--selectedtokens`. |
| `--mergeselect\|true` | Combine `--select` tokens with the current selection (the current selection comes first, and a token in both appears twice). |
| `--target\|id1,id2,...` | Fill the `SC_TargetTokens` array. Aliases: `--targettoken`, `--targettokens`. |
| `--var\|Name\|Value` | Create a string variable. Repeat for more variables. |

```
!sc-runhandout ScriptCards_MagicMissile
!sc-runhandout ScriptCards_MagicMissile --select|@{selected|token_id} --target|@{target|token_id} --var|SpellLevel|?{Level|1|2|3}
```

Notes:

- The handout contains a complete script, including `!script {{ ... }}`.
- All HTML formatting in the handout is removed before running. You can use bold, colors, and other formatting in the handout editor to make the code readable, and it won't affect the script.
- The handout's text does not pass through Roll20's chat server, so `@{...}` and `?{...}` inside the handout are **not** processed. Put them in the `!sc-runhandout` command line instead, as `--select`, `--target`, or `--var` values, as shown above.
- Anything that works in a chat script should work from a handout. Report differences as bugs.

---

## Beacon Sheet Support (D&D 2024 and other new sheets)

> **Credit:** The Beacon update and the Roll20 D&D 2024 adapter are largely the work of Timothy B.

"Beacon" is Roll20's newer character-sheet framework, used by the D&D 2024 sheet and a number of community sheets. Beacon sheets store data as nested structures rather than flat attributes, and many values are computed by the sheet. ScriptCards 4.0.0 is the first general release with Beacon support.

> This section covers everything most scripts need. The complete location-by-location listing for the D&D 2024 sheet, with a value domain and write route for every alias, path, and record field (plus the internal Builder and raw record indexes), is in [`DND2024_Beacon_Sheet_Reference`](https://github.com/kjaegers/ScriptCards/blob/main/ScriptCards_API/DND2024_Beacon_Sheet_Reference) in the repository.

### Enabling

- Beacon sheet functions are available in Roll20's default sandbox (Sandbox 1.5, previously called the Experimental sandbox). No special sandbox selection is needed.
- Put `--#beaconsheet|1` near the top of the script. With it on, attribute reads and writes, repeating-section statements, and the repeating-section functions are routed through the Beacon adapter. Without it, ScriptCards behaves exactly as it does for classic sheets.

### How Beacon support works

You don't need these details to write scripts. They explain why some lookups are fast and others slow, and why some writes are refused.

**Two levels of support.**

- **Any Beacon sheet** gets the generic support. You can read values by name through Roll20's own sheet-item lookup, and drill into the sheet's stored data with `->` paths. ScriptCards also groups any record that declares a type (an action, a spell, a speed, and so on) into a [typed collection](#typed-collections). It does this by reading the data itself, without knowing the sheet's layout in advance.
- **The D&D 2024 sheet** (`dnd2024byroll20`) also gets a dedicated adapter. The adapter knows that sheet's layout. It supplies the classic 5E attribute names as [aliases](#dd-2024-direct-aliases) (`hp`, `strength_mod`, `npc_ac`, `npc_acrobatics_flag`, and others), works out values such as proficiency bonus, initiative, and spell slot totals, and provides the classic repeating sections. Other Beacon sheets don't get these aliases unless someone writes an adapter for them.

**Reading: local data first, Roll20 lookups last.** When a script references a character, ScriptCards loads that character's sheet data once and indexes it. It answers everything it can from that copy: aliases, `->` paths, typed collections, ability scores and modifiers, and proficiency flags. These reads are fast. If the copy shows that a value doesn't exist, ScriptCards treats it as missing straight away and makes no further lookups. Only names it can't answer locally go to Roll20's native lookup, which is much slower. After that it tries a classic attribute with that name, and finally a custom `user.<name>` field (see the [lookup order](#reading-values)).

**Caching.** Within a single script run, results are cached, and the same value requested twice is fetched once. A few lines of the script are scanned ahead so slow lookups can start early. Every write clears the cached data for that character, so later lines in the script see the new value. Nothing is cached between script runs. See [Performance](#performance).

**Writing.**

- `--!c` changes values that **already exist** on the sheet. It won't create a new field. Create custom fields with `--!a` and a `user.` name instead.
- `+=` and `-=` are applied to the value currently on the sheet.
- Writes to a `->` path update that one part of the sheet's stored data. ScriptCards then checks that the change was saved before going on, and reports an error if it wasn't.
- `name`, `bio`, `avatar`, and the other character object properties are still set on the character itself, not on the sheet.
- Computed values are read-only.

**Repeating sections.** Beacon sheets don't have true repeating sections. For the D&D 2024 sheet, ScriptCards rebuilds sections such as `repeating_spell-3` or `repeating_npcaction` from the sheet's records, in the order the sheet displays them, using the classic field names. A field such as `spellname` is a view of the underlying spell record, so to change it you change that record. See [Repeating sections on Beacon sheets](#repeating-sections-on-beacon-sheets).

### Migrating from `b-` / `c-` prefixes

Pre-release Beacon builds used `b-` or `c-` prefixes for Beacon fields. **These prefixes have been removed** and are not kept as aliases. Writes that use them are rejected with a migration error. Add `--#beaconsheet|1` and drop the prefix:

| Old | Current |
|---|---|
| `[*S:b-hp]`, `[*S:c-hp]` | `[*S:hp]` |
| `[*T:b-npc_ac]` | `[*T:npc_ac]` |
| `[*[&CharID]:b-strength_mod]` | `[*[&CharID]:strength_mod]` |
| `[*S:b-sheet->hitpoints->currentHP]` | `[*S:sheet->hitpoints->currentHP]` |
| `[*S:b-store->hitpoints->currentHP]` | `[*S:store->hitpoints->currentHP]` |
| `[*S:b-actions->0->name]` | `[*S:actions->0->name]` |
| `--!c:[&CharID]\|c-hp:10` | `--!c:[&CharID]\|hp:10` |
| `--!c:[&CharID]\|b-sheet->npc->challengeRating:5` | `--!c:[&CharID]\|sheet->npc->challengeRating:5` |

Search existing scripts for `b-`, `c-`, `b-sheet`, and `b-store`. The token-property prefix `t-` is unrelated and still valid.

### Reading values

All the usual reference forms work (`[*S:...]`, `[*T:...]`, `[*ID:...]`, `[*[&CharID]:...]`), and a trailing `^` reads the max value:

| Location type | Example | Use it for |
|---|---|---|
| **Direct alias** | `[*S:hp]`, `[*S:strength_mod]`, `[*T:npc_ac]` | One or a few standalone values, especially computed ones such as `strength_mod`, `initiative_bonus`, or `spell_save_dc`. Many classic 5E attribute names are provided as aliases. See [D&D 2024 direct aliases](#dd-2024-direct-aliases). |
| **Structured path** | `[*S:sheet->settings->rolls->mode]` | Fixed settings and values stored in the sheet's data tree. `sheet` and `store` are equivalent roots. See [Fixed structured locations](#fixed-structured-locations). |
| **Typed collection** | `[*S:actions->Dagger (Melee)->description]`, `[*S:speeds->Walk->valueFormula->flatValue]` | Fields of records such as actions, spells, items, speeds, ability scores, and conditions. Best when you need several fields from the same record or want to list records. See [Typed collections](#typed-collections). |
| **Whole collection** | `[*S:speeds]` | A comma-separated summary of every record in the collection (for example `Walk 30, Fly 60`). |
| **Repeating compatibility field** | `[*R:spellname]` | Existing repeating-row workflows. See [Repeating sections on Beacon sheets](#repeating-sections-on-beacon-sheets). |

An unprefixed name is resolved in this order:

1. Local structured or typed-collection data and the D&D 2024 compatibility aliases.
2. Roll20's native sheet-item lookup.
3. A classic attribute with that name.
4. A custom field `user.<name>`.

`[*S:character_id]` and `[*S:character_name]` always work.

### Writing values

| Statement | Writes |
|---|---|
| `--!c:CharID\|alias:value` | Direct aliases whose write route is the alias itself (see the alias tables). |
| `--!c:CharID\|sheet->path->leaf:value` | Structured paths. |
| `--!c:CharID\|collection->selector->field:value` | Fields of existing typed-collection records. Typed collections don't create records. Use the repeating-row creation and copy commands when you need a new row. |
| `--!c:CharID\|name:...` (and `avatar`, `bio`, `gmnotes`, `archived`, `inplayerjournals`, `controlledby`, `defaulttoken`) | Still set the character **object** properties. |
| `--!a:CharID\|name:value` | Existing native sheet items, repeating compatibility fields (`repeating_...` or `[*R>field]`), and custom fields. |
| `--!a:CharID\|!user.MyField:value` | Creates (with `!`) or sets a custom `user.*` field. A bare `!MyField:value` is stored as `user.MyField`. |

`+=`/`-=` and the `^` (max) suffix are supported. Nested writes target the current value; most D&D 2024 data is stored there, and many max values are empty.

Computed values (such as `strength_mod` or `npc_ac`) are read-only. Writing one logs an error. Change the value it is calculated from instead; the alias tables below name it.

Some names keep Roll20's own spelling. Copy them exactly: `aboutTabApperancesDisplayOrder`, `encumberance`, `encumberance_setting`, and `simpleproficencies`.

```
!script {{
  --#beaconsheet|1
  --#sourcetoken|@{selected|token_id}
  --&CharID|[*S:character_id]
  --+HP|[*S:hp] / [*S:hp^]
  --!c:[&CharID]|hp:-=5
  --!c:[&CharID]|conditions->Poisoned->_active:true
  --+HP now|[*S:hp]
}}
```

### Typed collections

A typed collection groups all the Beacon records of one kind, such as `actions`, `spells`, or `speeds`. A path into a collection has three parts:

```
collection->selector->field
```

- **Collection** is the kind of record (see the [collection list](#typed-collection-list)).
- **Selector** chooses one record. It can be a 0-based index (`actions->0`) or a unique identifying value stored on the record: its `name`, `shortID`, or UUID, or a collection-specific identity such as the ability name, movement mode, or skill name.
- **Field** is the value to read or write. Nested fields continue with `->`, for example `valueFormula->flatValue`.

Selector matching ignores capitalization, spaces, and punctuation, but must match **exactly one** record; an ambiguous selector returns `undefined`. A selector made only of digits is always an index. Indexes change when records are added, removed, or reordered, so reusable scripts should select by a unique name or `shortID`.

```
[*S:actions->0->name]
[*S:actions->Dagger (Melee)->description]
[*S:abilityscores->Strength->valueFormula->flatValue]
[*[&CharID]:actions-><shortID>->name]
--!c:[&CharID]|actions-><shortID>->actionType:Bonus Action
--!c:[&CharID]|speeds->Walk->valueFormula->flatValue:30
```

(Replace `<shortID>` with the record's real `shortID`.)

**Reading a whole collection.** `[*S:speeds]` returns one string (not an array) with the records separated by `", "`. Each entry is the record's name, followed by its main value when it has one, for example `Walk 30, Fly 60`. The `speeds` summary (and the `speed` and `npc_speed` aliases, which return the same summary) lists only the movement modes `Walk`, `Burrow`, `Climb`, `Fly`, `Fly (Hover)`, and `Swim`. It leaves out helper records such as condition modifiers with `speed = All`, which can still be read with an explicit selector.

**Replaced records.** Some features that improve with level (spell slots, for example) leave the earlier record on the sheet and mark it as replaced by the newer one (its `overwrittenBy` field names the replacement). ScriptCards skips a replaced record when selecting, listing, or summarizing a collection, as long as the replacement is present and enabled. Replaced values are alternatives, never to be added together. The raw record is still visible at `sheet->integrants->integrants->[record-key]` for diagnostics.

#### Typed collection list

| Collection | Records | Common fields | Notes |
|---|---|---|---|
| `abilityscores` | The six ability scores (selectors `Strength` ... `Charisma`) | `ability`, `calculation`, `valueFormula->flatValue` | Use the `strength` ... `charisma` aliases for ordinary changes. `calculation` is `Set Base`, `Modify`, or `Minimum`. |
| `actions` | Non-attack Actions, Bonus Actions, Reactions, Free Actions | `actionType`, `description`, `name`, `shortID` | `actionType`: `Action`, `Bonus Action`, `Free Action`, `Reaction`, `Legendary`, `Mythic`. |
| `armorclasses` | Components of Armor Class | `calculation`, `defaultAbility`, `valueFormula->flatValue` | Use `ac` for ordinary changes. |
| `attacks` | Attack definitions | `actionType`, `attack->type`, `attack->bonus`, `range`, `save->saveAbility`, `save->onFail`, `save->onSucceed`, `description` | `attack->type`: `Melee`, `Ranged`, `Spell Attack`, `Spell Save`, `Attack Save`. Damage is in linked `damages` records. |
| `attunements` | Item attunement state | `_attuned`, `requireEquip`, `parentID` | `_attuned`: `true` = attuned. |
| `backgrounds` | The character's background | `description`, `childIDs` | |
| `classes` | Each class | `name`, `childIDs`, `sourceID` | |
| `classlevels` | Class levels | `classID`, `level`, `totalLevel`, `subClassID` | `level`, `base_level`, and `pb` are calculated from `totalLevel`. |
| `conditions` | Built-in and custom conditions | `_active`, `description` | `_active` is the on/off toggle (see [below](#booleans-_active-and-_enabled)). |
| `currencies` | `Copper`, `Silver`, `Electrum`, `Gold`, `Platinum` | `value`, `conversion->target`, `conversion->amountOfTarget` | Use `cp`, `sp`, `ep`, `gp`, `pp` for ordinary changes. |
| `damages` | Damage instances of attacks and spells | `_diceCount`, `diceSize`, `_bonus`, `ability`, `damageType`, `overrideCrit`, `critDiceSize` | `ability`: `auto`, `none`, or an ability name. `damageType`: `Acid`, `Bludgeoning`, `Cold`, `Fire`, `Force`, `Lightning`, `Necrotic`, `Piercing`, `Poison`, `Psychic`, `Radiant`, `Slashing`, `Thunder`. |
| `defenses` | Resistances, immunities, vulnerabilities, condition immunities | `defense`, `damage`, `condition` | `defense`: `Resistance`, `Immunity`, `Vulnerability`. |
| `effects` | Live effects created by spells, features, or items (for example `Shield`) | `_active`, `description`, `parentID`, `childIDs` | Content-dependent. See [Discovering content records](#discovering-content-records). |
| `exhaustions` | The `Exhaustion` record | `value` | `0`-`6`. |
| `features` | Class, subclass, species, feat, and other features | `description`, `relations`, `arrayPosition` | Content-dependent. |
| `healings` | Healing instances of spells and features | `_diceCount`, `diceSize`, `ability`, `isTemp` | `isTemp`: `true` = grants temporary HP. |
| `hitdices` | Hit Dice per class | `dieCount`, `dieSize`, `ability`, `recovery` | Use `hit_dice` for ordinary changes. |
| `hitpoints` | Components of maximum and temporary HP | `hitpointType`, `calculation`, `isFixed`, `isTemp`, `valueFormula->flatValue` | Use `hp` and `hp_max` for ordinary changes. |
| `items` | Inventory items | `quantity`, `weight`, `cost`, `rarity`, `equipData->equipped`, `weaponData->category`, `armorData->category`, `properties` | `equipData->equipped`: `true` = equipped. `armorData->category`: `Light`, `Medium`, `Heavy`. `rarity`: `Common` ... `Artifact`. |
| `languages` | Known languages | `name`, `_enabled` | |
| `modifiers` | Modifiers applied to other values | `modifications`, `relations` | Use these to see why a final value changed. |
| `preparedspellslots` | Prepared-spell capacity inputs | `calculation`, `valueFormula->flatValue` | |
| `proficiencies` | Skill, save, tool, weapon, and armor proficiencies | `category`, `proficiency`, `proficiencyLevel`, `rollAbility` | `category`: `Skill`, `Saving Throw`, `Tool`, and others. `proficiencyLevel`: `Proficient`, `Expertise` (also recognized: `Not Proficient`/`None`/`Untrained`, `Half`/`0.5`, `Double`/`2`). |
| `resources` | Class and other limited-use resources | `value`, `maxValueFormula->flatValue`, `recoveryRate->Long Rest->type`, `recoveryRate->Short Rest->type` | Change `value` for current uses. |
| `restdisplays` | Text shown by the rest interface | `description`, `restType` | Normally read only. |
| `rollbonuses` | Roll bonuses, Advantage and Disadvantage | `bonusCategory`, `bonusName`, `bonusDetails`, `bonusValue`, `parentID` | See [Per-roll Advantage and Disadvantage](#per-roll-advantage-and-disadvantage). |
| `senses` | `Blindsight`, `Darkvision`, `Tremorsense`, `Truesight`, and custom senses | `valueFormula->flatValue`, `ignoreValue`, `calculation` | |
| `sizes` | Creature size | `sizeValue` | Use the `size` alias for ordinary changes. |
| `skills` | The 18 standard skills and custom skills | `ability`, `custom`, `showAsPassive` | To change proficiency, use `proficiencies`, not `skills`. |
| `species` | The character's species | `description`, `preventSubspecies` | |
| `speeds` | Movement modes (`Walk`, `Burrow`, `Climb`, `Fly`, `Fly (Hover)`, `Swim`) | `speed`, `calculation`, `valueFormula->flatValue` | `calculation`: `Set Base` or `Set Value`. |
| `spells` | Spells | `_prepared`, `alwaysPrepared`, `level`, `school`, `castingTime`, `range`, `duration`, `concentration`, `ritual`, `components->verbal`/`somatic`/`material`, `components->materialDescription`, `description`, `upcastText` | `level` `0`-`9` (`0` = cantrip). `_prepared`: `true` = prepared. |
| `spellcastings` | Spellcasting profiles (class, Pact Magic, species) | `ability`, `spellcastingAbility`, `casterType` | See [Spell slots and spellcasting](#spell-slots-and-spellcasting). |
| `spellslots` | Normal and Pact slot entitlement | `_slotType`, `spellLevel`, `calculation`, `valueFormula->flatValue`, `overwrittenBy` | `_slotType`: `normal` or `Pact`. |
| `subclasses` | Each subclass | `name`, `parentID`, `sourceID` | On a multiclass character, match a subclass to its class through `parentID`; the class and subclass lists don't share positions. |
| `upcastings` | Higher-level scaling rules for spells, attacks, damage, and healing | `mode`, `startingLevel`, `level`, `changeMode`, `target`, `value` | |
| `weaponmasteries` | `Cleave`, `Graze`, `Nick`, `Push`, `Sap`, `Slow`, `Topple`, `Vex` | `active`, `applies`, `defaultItems`, `description` | `active` is the user-facing toggle. `applies`: `On Hit` or `On Miss`. |
| `weaponmasteryknowns` | Weapons chosen for mastery | `known`, `childIDs` | |
| `weaponmasteryslots` | Number of masteries the character can know | `calculation`, `valueFormula->flatValue` | |
| `weaponmasterychanges` | Feature that allows changing masteries | `name`, `parentID` | |

Every record also has the identity fields `name`, `shortID`, and `_enabled`, and most have `parentID` and `childIDs`, which link related records (for example an Attack to its Damage records). Treat `shortID`, IDs, and links as read-only: don't invent or change them.

#### Selectors for built-in records

These collections contain a fixed set of sheet-defined records, so you can select them by name:

| Collection | Selectors |
|---|---|
| `abilityscores` | `Strength`, `Dexterity`, `Constitution`, `Intelligence`, `Wisdom`, `Charisma` |
| `conditions` | `Blinded`, `Charmed`, `Deafened`, `Frightened`, `Grappled`, `Incapacitated`, `Invisible`, `Paralyzed`, `Petrified`, `Poisoned`, `Prone`, `Restrained`, `Stunned`, `Unconscious` (spells and custom content can add more) |
| `currencies` | `Copper`, `Silver`, `Electrum`, `Gold`, `Platinum` |
| `exhaustions` | `Exhaustion` |
| `skills`, `proficiencies` (skill proficiency) | `Acrobatics`, `Animal Handling`, `Arcana`, `Athletics`, `Deception`, `History`, `Insight`, `Intimidation`, `Investigation`, `Medicine`, `Nature`, `Perception`, `Performance`, `Persuasion`, `Religion`, `Sleight of Hand`, `Stealth`, `Survival` |
| `proficiencies` (saving throw proficiency) | `Strength`, `Dexterity`, `Constitution`, `Intelligence`, `Wisdom`, `Charisma` |
| `languages` | `Common`, `Common Sign Language`, `Draconic`, `Dwarvish`, `Elvish`, `Giant`, `Gnomish`, `Goblin`, `Halfling`, `Orc`, `Abyssal`, `Celestial`, `Deep Speech`, `Druidic`, `Infernal`, `Primordial`, `Sylvan`, `Thieves' Cant`, `Undercommon` |
| `senses` | `Blindsight`, `Darkvision`, `Tremorsense`, `Truesight` |
| `sizes` | `Tiny`, `Small`, `Medium`, `Large`, `Huge`, `Gargantuan` |
| `speeds` | `Walk`, `Burrow`, `Climb`, `Fly`, `Fly (Hover)`, `Swim` |
| `weaponmasteries` | `Cleave`, `Graze`, `Nick`, `Push`, `Sap`, `Slow`, `Topple`, `Vex` |

Other collections (spells, items, actions, attacks, features, resources, and so on) hold character-specific records. Select those by unique name, `shortID`, or index.

### Booleans, `_active`, and `_enabled`

Boolean fields store `true` or `false`. When writing, ScriptCards also accepts `1`/`0`, `yes`/`no`, and `on`/`off`.

Two boolean fields appear on many records and are easy to confuse:

| Field | Meaning |
|---|---|
| `_active` | On a Condition: whether the condition is currently applied. **This is the condition toggle.** |
| `_enabled` | Whether the record takes part in the character at all. It is **not** a condition or effect toggle. |

```
--!c:[&CharID]|conditions->Poisoned->_active:true
```

Writing `_active` is enough; the sheet recalculates everything that depends on it. For example, setting `conditions->Mage Armor->_active` to `true` changes the sheet's AC from 11 to 14, and `false` changes it back. Don't edit a condition's child records to turn it on or off.

Other user-facing toggles: `spells->[spell]->_prepared`, `items->[item]->equipData->equipped`, `attunements->[item]->_attuned`, and `weaponmasteries->[mastery]->active`. An Effect record's `_active` is readable, but it hasn't been confirmed as a toggle you can safely write.

### Sheet settings and toggles

| Setting | ScriptCards location | Values |
|---|---|---|
| Global d20 roll mode | `sheet->settings->rolls->mode` | `Automatic`, `Advantage`, `Disadvantage`. Sheet-wide; per-roll Advantage is separate (see [below](#per-roll-advantage-and-disadvantage)). The aliases `initiative_style`, `advantagetoggle`, `d20`, and `rtype` read this setting; despite its name, `initiative_style` isn't initiative-only. |
| Roll privacy | `sheet->settings->rolls->privacy` | `public`, `gm` (whisper to GM). Read by the `wtype` and `whispertoggle` aliases. |
| Roll damage with attacks | `sheet->settings->rollDamageAutomatic` | `true`, `false`. Read by the `dtype` alias. |
| Sheet layout | `sheet->settings->layoutState` | `Compact`, `Standard` (observed values) |
| Encumbrance mode | `sheet->settings->encumbranceType` | `Normal`, `Variant` (observed values). `Variant` adds a temporary Speed record named `Encumbered` (`_id` `encumbrance-speed-reduction`, `speed = All`, `-10`) that disappears when set back to `Normal`. |
| Dexterity initiative tiebreaker | `sheet->settings->addDexTiebreaker` | `true`, `false` |
| Sync conditions with token markers | `sheet->settings->useConditionTokenSync` | `true`, `false` |
| Inspiration | `sheet->inspiration->isInspired` | `true`, `false` (or use the `inspiration` alias) |
| Exhaustion level | `exhaustions->Exhaustion->value` | `0`-`6` |
| Rules version | `sheet->settings->newRules` | `true` = newer rules, `false` = older rules |
| Hide combat hints | `sheet->settings->hideCombatHints` | `true`, `false` |
| Ignore coin weight | `sheet->settings->ignoreCoinWeight` | `true`, `false` |
| Show all critical details | `sheet->settings->showAllCrits` | `true`, `false` |
| Show prepared spells | `sheet->settings->showPreparedSpells` | `true`, `false` |
| Show only prepared spells | `sheet->spells->generalSpellSettings->showPreparedSpellsOnly` | `true`, `false` |
| "Show Additional Controls" (spells) | `sheet->spells->generalSpellSettings->showPreparedBar` | `true`, `false` |
| Open spell details fullscreen | `sheet->spells->generalSpellSettings->defaultToFullscreen` | `true`, `false` |
| Use a slot when casting | `sheet->spellSlots->useSpellSlotOnCast` | `true`, `false` |
| Slot behavior for always-prepared spells | `sheet->spells->generalSpellSettings->useSlotAlwaysPrepared` | `true`, `false` |
| Default slot behavior | `sheet->spells->generalSpellSettings->useSlotDefault` | `true`, `false` |
| Incremental quantity editing | `sheet->inventory->incrementalQuantityEditing` | `true`, `false` |
| Long rest options | `sheet->rest->longRestModalData->` `dawnResources`, `recoverExhaustion`, `resetHpMax`, `spellManagement` | `true`, `false` |
| Short rest options | `sheet->rest->shortRestModalData->` `autoApplyHealing`, `dawnResources`, `resetHpMax` | `true`, `false` |
| Shop sheet | `sheet->shop->isLocked`, `sheet->shop->sheetToSheetEnabled` | `true`, `false` |

### Per-roll Advantage and Disadvantage

The global roll mode doesn't record Advantage or Disadvantage on a single skill, save, attack, or check. Those come from **Roll Bonus** records in the `rollbonuses` collection:

| Field | Meaning |
|---|---|
| `name` | Record name, such as `Stealth Disadvantage`, `Prone`, or `Invisible`. Content-dependent. |
| `bonusCategory` | List of roll categories it applies to. Observed: `Skills`, `Ability Checks`, `Attacks`, `Saving Throws`, `Spell Attack`, `Spell Save`, `Spellcasting`. |
| `bonusName` | List of specific targets within the category (for example `Stealth`). Empty means the whole category. |
| `bonusDetails` | `Keep Highest` = Advantage; `Keep Lowest` = Disadvantage; `Modifier` = add `bonusValue`. |
| `bonusValue` | Number added when `bonusDetails` is `Modifier`. |
| `parentID` | The record (item, condition, effect, feature) that supplies the bonus. |

A Roll Bonus applies only while its source applies, and its `_enabled` is often still `true` when the source doesn't. Check the source through `parentID`. For an item, check `items->[item]->equipData->equipped`; for a condition, check `conditions->[name]->_active`. For example, heavy armor creates `rollbonuses->Stealth Disadvantage` (`bonusCategory` `["Skills"]`, `bonusName` `["Stealth"]`, `bonusDetails` `Keep Lowest`), which applies only while the armor is equipped. No single value stores the final result; the sheet combines the global mode with every applicable Roll Bonus.

This script lists every Roll Bonus on the selected character, one line each, with the state of its source:

```
!script {{
  --#beaconsheet|1
  --#sourcetoken|[@SC_SelectedTokens(0)]
  --#title|Roll Bonus Probe
  --#leftsub|[*S:character_name]

  --%Index|0;99;1
    --&RecordName|[*S:rollbonuses->[&Index]->name]
    --?"[&RecordName]" -eq "undefined"|%!

    --&Category1|[*S:rollbonuses->[&Index]->bonusCategory->0]
    --&Category2|[*S:rollbonuses->[&Index]->bonusCategory->1]
    --&Category|[&Category1]
    --?"[&Category2]" -ne "undefined" -and "[&Category2]" -ne ""|[
      --&Category|[&Category], [&Category2]
    --]|

    --&Target1|[*S:rollbonuses->[&Index]->bonusName->0]
    --&Target2|[*S:rollbonuses->[&Index]->bonusName->1]
    --&Target|All in category
    --?"[&Target1]" -ne "undefined" -and "[&Target1]" -ne ""|[
      --&Target|[&Target1]
    --]|
    --?"[&Target2]" -ne "undefined" -and "[&Target2]" -ne ""|[
      --&Target|[&Target], [&Target2]
    --]|

    --&Effect|[*S:rollbonuses->[&Index]->bonusDetails]
    --&BonusValue|[*S:rollbonuses->[&Index]->bonusValue]
    --?"[&Effect]" -eq "Keep Highest"|[
      --&Effect|Advantage
    --]|
    --?"[&Effect]" -eq "Keep Lowest"|[
      --&Effect|Disadvantage
    --]|
    --?"[&Effect]" -eq "Modifier"|[
      --&Effect|Modifier [&BonusValue]
    --]|

    --&ParentID|[*S:rollbonuses->[&Index]->parentID]
    --&SourceType|[*S:sheet->integrants->integrants->[&ParentID]->type]
    --&SourceName|[*S:sheet->integrants->integrants->[&ParentID]->name]
    --&SourceState|enabled=[*S:sheet->integrants->integrants->[&ParentID]->_enabled]
    --?"[&SourceType]" -eq "Condition"|[
      --&SourceState|active=[*S:sheet->integrants->integrants->[&ParentID]->_active]
    --]|
    --?"[&SourceType]" -eq "Item"|[
      --&SourceState|equipped=[*S:sheet->integrants->integrants->[&ParentID]->equipData->equipped]
    --]|
    --?"[&SourceType]" -eq "Effect"|[
      --&SourceState|active=[*S:sheet->integrants->integrants->[&ParentID]->_active]
    --]|

    --+|[b][&RecordName][/b] — [&Category] / [&Target] — [&Effect] — [&SourceType]: [&SourceName] ([&SourceState])
  --%|
}}
```

Typical output:

```
Prone — Attacks / All in category — Disadvantage — Condition: Prone (active=false)
Stealth Disadvantage — Skills / Stealth — Disadvantage — Item: Chain Mail (equipped=true)
```

### D&D 2024 direct aliases

These are the alias names you can use directly in `[*S:...]`-style references on the D&D 2024 sheet. **Write** tells you how to change the value:

- **Alias**: write the alias itself with `--!c`.
- **Path** or **Collection**: write the structured path or typed-collection field shown.
- **Read only**: the value is calculated. Change its source, shown in the notes.

In the patterns below, `<ability>` is `strength`, `dexterity`, `constitution`, `intelligence`, `wisdom`, or `charisma`; `<abbr>` is `str`, `dex`, `con`, `int`, `wis`, or `cha`; `<skill>` is a skill name in lower case with underscores (`acrobatics`, `animal_handling`, `arcana`, `athletics`, `deception`, `history`, `insight`, `intimidation`, `investigation`, `medicine`, `nature`, `perception`, `performance`, `persuasion`, `religion`, `sleight_of_hand`, `stealth`, `survival`); and `N` is a spell level `1`-`9`.

#### Hit points, AC, and combat

| Aliases | Write | Notes |
|---|---|---|
| `hp`, `hp_temp` | Alias | Stored at `sheet->hitpoints->currentHP` and `->tempHP`. `hp` can exceed `hp_max`. |
| `hp_max` | Alias | Maximum HP. Components are in `hitpoints`. |
| `ac` | Alias | Armor Class. Components are in `armorclasses`. |
| `hit_dice` | Alias | Current Hit Dice. Per-class details are in `hitdices`. |
| `hit_dice_max`, `hitdie_final`, `hitdietype` | Collection | From `hitdices` (`hitdietype` is `hitdices->[selector]->dieSize`). |
| `deathsave_succ1`-`3`, `deathsave_fail1`-`3` | Alias | Checkbox values (`1`/`0`). The counts (`0`-`3`) are at `sheet->hitpoints->deathSaves->successes` and `->failures`. |
| `speed`, `npc_speed` | Alias (Walk) | **Reading** returns the `speeds` summary, such as `Walk 30, Fly 60`. **Writing** sets Walking speed. Use `speeds->[mode]->...` for other modes. |
| `initiative_bonus`, `initmod` | Read only | For a Beacon NPC, read from `sheet->npc->initiativeModOverride` when present; otherwise calculated by the sheet. |
| `init_tiebreaker` | Path | `sheet->settings->addDexTiebreaker`. |

#### Ability scores, saves, and skills

| Aliases | Write | Notes |
|---|---|---|
| `<ability>` (for example `strength`) | Alias | The ability score. |
| `<ability>_mod` | Read only | From the score. |
| `<ability>_save_bonus`, `<ability>_save_mod` | Read only | From the score, the save proficiency, and applicable roll bonuses. |
| `<ability>_save_prof`, `cust_<ability>_save_prof` | Collection | `proficiencies->[Ability]->proficiencyLevel`. |
| `<ability>_base`, `<ability>_bonus`, `<ability>_flag` | Read only | From the ability-score record and modifiers. |
| `death_save_bonus`, `death_save_mod` | Read only | From applicable `rollbonuses` / `modifiers`. |
| `<skill>_flat`, `acrobatics_bonus` | Read only | Skill total, from the governing ability, proficiency, and modifiers. |
| `<skill>_prof` | Collection | `proficiencies->[Skill]->proficiencyLevel`. |
| `<skill>_type` | Collection | Proficiency multiplier as `0`, `0.5`, `1`, or `2`. Write `proficiencyLevel` instead. |
| `passive_wisdom`, `passiveperceptionmod` | Read only | Passive Perception, from the Perception skill. |

#### Level, class, and identity

| Aliases | Write | Notes |
|---|---|---|
| `level`, `base_level`, `pb` | Read only | From `classlevels->[selector]->totalLevel`. |
| `level_calculations` | Read only | From the Class Level records. |
| `class`, `class_display`, `subclass`, `cust_classname`, `custom_class` | Collection / read only | Edit the `classes`, `classlevels`, or `subclasses` records. |
| `multiclass1`-`3`, `multiclassN_flag`, `multiclassN_lvl`, `multiclassN_subclass` | Read only | From the class, class level, and subclass records. |
| `race`, `race_display`, `subrace` | Collection / read only | Edit the `species` record. |
| `background` | Read only | Edit the `backgrounds` record. |
| `character_name`, `name`, `npc_name`, `charname_output` | Read only | Rename the character with `--!c:CharID\|name:...`. |
| `npc` | Read only | PC/NPC flag from `appState` (`sheet` = PC, `npc` = NPC). |
| `age`, `eyes`, `faith`, `gender`, `hair`, `height`, `skin`, `weight` | Alias | |
| `alignment` | Alias | Stored at `sheet->about->characteristics->alignment`. |
| `size` | Alias | `Tiny`, `Small`, `Medium`, `Large`, `Huge`, `Gargantuan`. `token_size` is calculated from it. |
| `experience` | Alias | Stored at `sheet->classLevel->currentExp`. |
| `inspiration` | Alias | `true`/`false`. |
| `cp`, `sp`, `ep`, `gp`, `pp` | Alias | Currency amounts. |

#### Spellcasting and spell slots

| Aliases | Write | Notes |
|---|---|---|
| `lvlN_slots_total` | Alias | Normal (non-Pact) slot capacity for level N. |
| `lvlN_slots_expended` | Alias | **Remaining** normal slots at level N, despite the name. Stored at `sheet->spellSlots->currentByLevel->FIRST` ... `NINTH`. |
| `lvlN_slots_mod` | Read only | From the matching normal `spellslots` records. |
| `cust_spellslots` | Collection | `spellslots`. |
| `spellcasting_ability`, `spell_attack_bonus`, `spell_attack_mod`, `spell_save_dc`, `spell_dc_mod`, `caster_level` | Read only | A single sheet-wide value; on a character with several spellcasting profiles it may reflect only one. Change the `spellcastings` record's `ability`. |
| `spell_ability`, `cust_spellcasting_ability` | Collection | Not exposed as character-level values. Use `spellcastings->[selector]->ability`. |

#### Roll settings

| Aliases | Write | Notes |
|---|---|---|
| `initiative_style`, `advantagetoggle`, `d20`, `rtype` | Path | `sheet->settings->rolls->mode` (`Automatic`, `Advantage`, `Disadvantage`). |
| `wtype`, `whispertoggle` | Path | `sheet->settings->rolls->privacy` (`public`, `gm`). |
| `dtype` | Path | `sheet->settings->rollDamageAutomatic`. |
| `encumberance`, `encumberance_setting` | Path | `sheet->settings->encumbranceType`. |
| `simpletraits`, `simpleinventory` | Path | `sheet->settings->layoutState`. |
| `global_attack_*`, `global_damage_*`, `global_save_*`, `global_skill_*`, `global_ac_*`, `globalsavemod`, `globalsavingthrowbonus` | Read only | Global modifier values (`_active_flag`, `_mod`, `_mod_flag`, `_rollstring`, `_name`, `_val`, `_type`, and so on), calculated from `rollbonuses` and `modifiers` records. |

#### NPCs

| Aliases | Write | Notes |
|---|---|---|
| `npc_challenge` | Path | `sheet->npc->challengeRating` (text, for example `1/8`). |
| `npc_xp` | Read only | From the CR. For a manual XP override, write `sheet->npc->customXP`. |
| `npc_hpformula` | Path | `sheet->npc->rollHP` (the HP formula, not current HP). |
| `npc_legendary_actions`, `npc_legendary_actions_desc` | Path | `sheet->npc->legendaryActionCompendiumNum` and `->legendaryActionSummary`. |
| `npc_type` | Path | `sheet->character->creatureType`. |
| `npc_ac` | Read only | Change `ac` or the `armorclasses` records. |
| `npc_resistances`, `npc_immunities`, `npc_vulnerabilities`, `npc_condition_immunities` | Read only | Lists built from `defenses` records. |
| `npc_languages`, `npc_senses` | Read only | Lists built from `languages` and `senses` records. |
| `npc_<skill>`, `npc_<skill>_base`, `npc_<skill>_flag` | Read only | From skills, proficiencies, and ability scores. |
| `npc_<abbr>_save`, `npc_<abbr>_save_base`, `npc_<abbr>_save_flag`, `npc_<abbr>_negative` | Read only | From ability scores and save proficiencies. |
| `npc_name_flag`, `npc_options-flag`, `npc_saving_flag`, `npc_skills_flag`, `npcreactionsflag`, `npcspell_flag`, `npcspellcastingflag`, `npc_actype` | Read only | Compatibility flags for older scripts. |

Other NPC values with no alias are at `sheet->npc->`: `acNotes`, `gear`, `habitat`, `treasure`, `mythicActionSummary`, `customXP`, and `initiativeModOverride`.

#### Conditions, resources, tools, and legacy values

| Aliases | Write | Notes |
|---|---|---|
| `exhaustion_level`, `exhaustion_1`-`6`, `exhaustion_toggle` | Read only | Write `exhaustions->Exhaustion->value` (`0`-`6`). |
| `class_resource`, `class_resource_max`, `class_resource_name`, `other_resource`, `resource_left`, `resource_right` (each with `_max`, `_name`, `_itemid` where applicable) | Read only | Edit the matching `resources` record's `value`. |
| `toolname`, `toolbonus`, `toolbonus_base`, `toolbonus_display`, `toolattr`, `toolattr_base`, `tool_mod`, `simpleproficencies` | Read only | From Tool `proficiencies`, ability scores, and roll bonuses. |
| `custom_ac_base`, `custom_ac_flag`, `custom_ac_part1`, `custom_ac_part2`, `custom_ac_shield`, `armorwarningflag`, `customacwarningflag` | Collection | `armorclasses` and equipped armor in `items`. |
| `cust_hitdietype` | Collection | `hitdices`. |
| `pb_custom`, `pb_type`, `pbd_safe`, `prof_type` | Read only | Compatibility outputs from class level and proficiency data. |
| `source`, `source_type` | Read only | The current record's `source`. |

#### Character-specific aliases

Some characters also expose aliases tied to their own features, such as `jack`, `jack_attr`, `jack_bonus`, and `jack_of_all_trades` (Jack of All Trades), `halflingluck_flag`, `arcane_fighter`, and `arcane_rogue`. These are examples, not a complete list: the names can't be predicted from a feature's display name. Treat them as read only, and use the [Feature probe](#discovering-content-records) to find the feature behind them.

#### Not available

These names are recognized but have no mapped Beacon value: `personality_traits`, `ideals`, `bonds`, `flaws`, `character_backstory`, `character_appearance`, `allies_and_organizations`, `features_and_traits`, `additional_feature_and_traits`, `other_proficiencies_and_languages`, `version`, and `globalmagicmod`. The storage of `carrying_capacity_mod` and `innate` hasn't been mapped yet, so they are read only. Builder and interface state (`tab`, `cancel`, `confirm`, `display_flag`, `missing_info`, `monster_confirm_flag`, `mancer_*`, `options-flag*`, `options-class-selection`, `drop_*`) is read only and isn't character data.

### Fixed structured locations

These paths are fixed on every D&D 2024 character. Settings are listed in [Sheet settings and toggles](#sheet-settings-and-toggles).

| Area | Locations |
|---|---|
| Hit points | `sheet->hitpoints->currentHP`, `->tempHP`, `->deathSaves->successes` (`0`-`3`), `->deathSaves->failures` (`0`-`3`) |
| Identity | `sheet->about->characteristics->alignment`, `->size`; `sheet->character->creatureType`, `->pronouns`; `sheet->classLevel->currentExp` |
| Spell slots | `sheet->spellSlots->currentByLevel->FIRST` ... `NINTH` (remaining normal slots); `sheet->spellSlots->currentPactByLevel->FIRST` ... `NINTH` (remaining Pact slots) |
| NPC | `sheet->npc->challengeRating`, `->customXP`, `->rollHP`, `->initiativeModOverride`, `->acNotes`, `->gear`, `->habitat`, `->treasure`, `->legendaryActionCompendiumNum`, `->legendaryActionSummary`, `->mythicActionSummary` |
| Display order | `sheet->actions->actionDisplayOrder`, `->bonusActionDisplayOrder`, `->freeActionDisplayOrder`, `->reactionDisplayOrder`; `sheet->attacks->attackDisplayOrder`; `sheet->features->classFeatureDisplayOrder`, `->featsDisplayOrder`, `->otherDisplayOrder`, `->speciesTraitsDisplayOrder`; `sheet->inventory->equipmentDisplayOrder`, `->otherPossessionsDisplayOrder`; `sheet->spells->displayOrder->[level]`; `sheet->effects->effectDisplayOrder`; `sheet->weaponMasteries->masteryDisplayOrder` |
| Bastion and shop | `sheet->bastion->bastionLevel`, `->bastionDescription`, `->bastionDefenders`; `sheet->shop->lockDC`, `->shopDescription`, `->shopOwner`, `->shopStaff`, `->shopDiscountMarkup` |
| Root values | `appState` (`sheet` = PC, `npc` = NPC), `sheetVersion` (read only) |

Display-order lists hold record keys in sheet order, and an index returns one key (for example `sheet->attacks->attackDisplayOrder->0`). A list can still contain the keys of deleted features and backgrounds, so check that each record exists before using it. Read the record itself at `sheet->integrants->integrants->[key]->field`.

### Spell slots and spellcasting

Normal and Pact Magic slots are tracked separately, even at the same spell level:

| Need | Read or write |
|---|---|
| Remaining normal slots | `lvlN_slots_expended` or `sheet->spellSlots->currentByLevel->FIRST` ... `NINTH` |
| Normal slot capacity | `lvlN_slots_total` |
| Remaining Pact slots | `sheet->spellSlots->currentPactByLevel->FIRST` ... `NINTH` (no alias) |
| Slot entitlement details | `spellslots` records (`_slotType` `normal` or `Pact`) |

```
--!c:[&CharID]|lvl2_slots_expended:0
--!c:[&CharID]|sheet->spellSlots->currentPactByLevel->FIRST:1
```

A character can have several spellcasting profiles at once, for example a species, Paladin, and Warlock profile, each in its own `spellcastings` record with its own `ability`. The single values `spellcasting_ability`, `spell_attack_bonus`, `spell_attack_mod`, `spell_save_dc`, and `spell_dc_mod` may reflect only one of them, and changing another profile's `ability` may leave them unchanged. Read and write the specific record:

```
[*S:spellcastings->Paladin->ability]
--!c:[&CharID]|spellcastings->Paladin->ability:Charisma
```

### Discovering content records

Effects, features, healing, and similar records depend on the character's content, so their names can't be listed in advance. Loop over the collection by index to find them, then use the record's unique `name` or `shortID` in your real script:

```
!script {{
  --#beaconsheet|1
  --#sourcetoken|[@SC_SelectedTokens(0)]
  --#title|Beacon Feature Probe
  --#leftsub|[*S:character_name]

  --%FeatureIndex|0;99;1
    --&FeatureName|[*S:features->[&FeatureIndex]->name]
    --?"[&FeatureName]" -eq "undefined"|%!
    --+|[b][&FeatureIndex]: [&FeatureName][/b] (shortID [*S:features->[&FeatureIndex]->shortID])
  --%|
}}
```

Change `features` to `effects`, `healings`, `actions`, `attacks`, `spells`, `items`, or `resources` to list those instead. For example, after casting Shield, `[*S:effects->Shield->parentID]` points to the Shield spell record. When two records share a name, such as two `Cure Wounds Healing` records, selecting by that name returns `undefined`; use the `shortID` or index.

### Calling Beacon sheet actions

Typed collections give you the data; the sheet's own actions make the roll. These actions identify a row by the record's `shortID`, read from the collection (for example `[*S:attacks->Longsword->shortID]`). For spells, the row ID from a `repeating_spell-N` row works too.

| Purpose | Beacon action |
|---|---|
| Ability check, save, skill check, or initiative | `no_relevant_action("DISPLAY LABEL")`, for example `Strength Check`, `Intelligence Saving Throw`, `Arcana Check`, `Initiative` |
| Attack | `repeating_attack("ATTACK_SHORTID", "attack")` |
| Attack damage only | `repeating_attack("ATTACK_SHORTID", "attack", "dmg")` |
| Spell output (description card) | `repeating_spell-cantrip("SPELL_SHORTID", "output")` for cantrips, `repeating_spell-N("SPELL_SHORTID", "output")` for level N |
| Bonus action (PC or NPC) | `repeating_npcbonusaction("ACTION_SHORTID", "action")` |
| PC reaction | `repeating_npcreaction("ACTION_SHORTID", "action")` |
| NPC action | `repeating_npcaction("ACTION_SHORTID", "action")` |
| NPC legendary or mythic action | `repeating_npcaction-l(...)`, `repeating_npcaction-m(...)` with the Action `shortID` |

To run an action, put it in a [`[sheetbutton]`](#buttons) with the character ID as the second part. ScriptCards turns the button into the ability call `~CharID|action`. Write the quotes inside the action as `&quot;` so they don't break the button:

```
--&AttackID|[*S:attacks->Longsword->shortID]
--+|[sheetbutton]Attack::[&CharID]::repeating_attack(&quot;[&AttackID]&quot;,&quot;attack&quot;)[/sheetbutton]
--+|[sheetbutton]Shield::[&CharID]::repeating_spell-1(&quot;[&SpellRowID]&quot;,&quot;output&quot;)[/sheetbutton]
```

A spell that makes an attack roll has its own Attack record, whose `parentID` is the spell's record key. To roll the spell's attack, find the `attacks` record with that `parentID` and use its `shortID` with `repeating_attack`.

For a complete working example, see [`Spellbook_v3_Beacon_fork.scard`](https://github.com/kjaegers/ScriptCards/blob/main/ScriptCards_Examples/beacon_examples/Spellbook_v3_Beacon_fork.scard), which lists a character's spells from the Beacon repeating sections, tracks prepared spells, and builds cast and attack buttons this way.

### Repeating sections on Beacon sheets

With `--#beaconsheet|1`, the `--R` statements, `[*R:...]`/`[*R>...]` references, `array;fromrepeatingsection`/`fullrepeatingsection`, `hash;fromrepeatingsection`/`fromrepeatingrow`, `repeatingrow;copybyindex`/`copybyfieldmatch`, and `--!or` all work through the Beacon adapter, using the classic section and field names. `[*R>field]` returns a path that `--!a` can write to. `repeatingrow;copyfromdatagrid` is not supported on Beacon sheets.

| Section | Contains |
|---|---|
| `repeating_attack` | Attacks |
| `repeating_npcaction`, `repeating_npcbonusaction`, `repeating_npcfreeaction`, `repeating_npcreaction` | Actions and attacks by action type (used for PCs as well as NPCs) |
| `repeating_npcaction-l`, `repeating_npcaction-m` | Legendary and mythic actions |
| `repeating_spell`, `repeating_spell-cantrip`, `repeating_spell-1` ... `repeating_spell-9` | All spells, cantrips, and spells of one level |
| `repeating_inventory`, `repeating_item` | Inventory items |
| `repeating_traits`, `repeating_npctrait` | Features and traits |
| `repeating_resource` | Resources |
| `repeating_tool` | Tool proficiencies |

Field names follow the D&D 5E 2014 sheet:

| Rows | Fields |
|---|---|
| Attacks | `atkname`, `atkbonus`, `atkmod`, `atkattr_base`, `atkrange`, `atkcritrange`, `atkdmgtype`, `atkmagic`, `atkprofflag`, `atkflag`, `atk_desc`, `attack_tohit`, `attack_tohitrange`, `attack_damage`, `attack_damage2`, `attack_damagetype`, `attack_damagetype2`, `attack_crit`, `attack_crit2`, `attack_onhit`, `attack_range`, `attack_target`, `attack_type`, `attack_flag`, `hasattack`, `description`, `desc`, `includedesc`, `show_desc`, `mod` |
| Damage | `dmgbase`, `dmgattr`, `dmgmod`, `dmgtype`, `dmgcustcrit`, `dmgflag`, `dmg2base`, `dmg2attr`, `dmg2mod`, `dmg2type`, `dmg2custcrit`, `dmg2flag`, `damage_flag`, `hldmg` |
| Saves and roll output | `saveattr`, `savedc`, `saveeffect`, `saveflag`, `saveflat`, `rollbase`, `rollbase_crit`, `rollbase_dmg`, `rollcontent`, `core_die`, `dflag` |
| Spells | `spellname`, `spelllevel`, `spellschool`, `spellcastingtime`, `spellrange`, `spelltarget`, `spellduration`, `spellconcentration`, `spellritual`, `spellcomp`, `spellcomp_v`, `spellcomp_s`, `spellcomp_m`, `spellcomp_materials`, `spelldescription`, `spellathigherlevels`, `spellprepared`, `spellattack`, `spellsave`, `spellsavesuccess`, `spelldamage`, `spelldamage2`, `spelldamagetype`, `spelldamagetype2`, `spelldmgmod`, `spellhealing`, `spellhlbonus`, `spellhldie`, `spellhldietype`, `spell_damage_progression`, `spell_innate`, `spellattackid`, `spellid`, `spelloutput`, `spellicon_flag` |
| Items | `itemname`, `itemcount`, `itemweight`, `itemcontent`, `itemproperties`, `itemmodifiers`, `equipped`, `useasresource`, `itemresourceid`, `itemattackid`, `itemid`, `ammo`, `ammotracking`, `inventorysubflag`, `versatile_alt` |

These fields are built from the typed records. To change one, edit the underlying record (for example `spells->[spell]->range` rather than `spellrange`). Simple fields such as `spellname`, `spellschool`, `spellcastingtime`, `spellrange`, `spellduration`, and `spelldescription` are read locally, which is fast. These two blocks read the same data:

```
--Rbysectionid|[&CharID];repeating_spell-[&SpellLevel];[&SpellRowID]
--&SpellName|[*R:spellname]
--&Range|[*R:spellrange]

--&SpellName|[*[&CharID]:spells->[&SpellRowID]->name]
--&Range|[*[&CharID]:spells->[&SpellRowID]->range]
```

Fields the sheet computes, such as `attack_tohit` and `attack_damage`, are read from the sheet's own rows rather than from the record. The order of ScriptCards' rows doesn't always match the sheet's, so ScriptCards matches each row to the sheet by row ID. If the sheet doesn't list row IDs for a section, ScriptCards matches rows by position. A row that isn't in the sheet's list returns only the values stored in its own record, so computed fields can be blank. `[*R>field]` write paths use the same matching. With `--#debug|1`, the API console logs how many rows were matched for each section.

### Token bars

When a token bar is linked to a computed Beacon value, `--!t:ID|bar1_value:...` writes the value to the character sheet. `--!t:ID|bar1_link:name` accepts Beacon computed property names.

### Other Beacon sheets

Community Beacon sheets usually have much simpler data than the D&D 2024 sheet. Their values can be read with plain names (through Roll20's native sheet-item lookup) or by drilling into structured attributes with `->`:

```
[*S:role->role->name]
[*S:role->specialty->name]
```

A missing base attribute returns `undefined`, and a missing nested field returns `Object.object`.

### Performance

Values ScriptCards can answer from sheet data it has already loaded (direct aliases, structured paths, typed collections, and the simple repeating fields) are fast. Anything else needs a native Roll20 lookup, which is much slower. To reduce the wait:

- ScriptCards caches results for the duration of a script and shares a pending lookup when the same value is requested again.
- It runs up to three native lookups at once.
- It looks ahead at the current line and up to seven following lines and starts any independent lookups early. Look-ahead stops at branches, writes, repeating-section statements, API calls, and changes of source or target, and results are always used in script order.

Choose the access method that fits the job: direct aliases for a few values, a structured path for a known setting, and a typed collection when reading several fields of the same record or listing records. Once a collection has been loaded, reading more fields from it costs almost nothing.

With `--#functionbenchmarking|1`, the console shows a Beacon performance report at the end of the script:

| Counter | Meaning |
|---|---|
| `sheetItemSdkCalls` | Number of native Roll20 lookups made. A high count is the usual cause of slow scripts. |
| `sheetItemMilliseconds` | Total time spent in native lookups. Because lookups overlap, this can exceed the script's run time. |
| `sheetItemCacheHits`, `sheetItemNegativeCacheHits`, `sheetItemPendingHits` | Lookups answered from the cache (found, not found) or by sharing a lookup already in progress. |
| `sheetItemConcurrentPeak`, `sheetItemQueueMaxDepth`, `sheetItemQueueWaitMilliseconds` | How busy the lookup queue was. |
| `sheetItemPrefetchCandidates`, `sheetItemPrefetchStarted`, `sheetItemPrefetchReused`, `readAheadWindowScans` | Look-ahead activity. |
| `repeatingLocalFieldHits`, `repeatingLocalAliasHits` | Repeating fields read directly from loaded records. |
| `structuredRootParses`, `typedIndexBuilds`, `typedIndexMilliseconds` | Loading of sheet data and collections. |

### Not yet confirmed

These areas of the D&D 2024 sheet still need testing, so treat them with care:

- Whether an Effect's `_active` can be written as a toggle.
- The storage of carrying-capacity modifiers (`carrying_capacity_mod`) and of innate spellcasting (`innate`).
- The full list of values for `sheet->settings->rolls->advancedMode`, `encumbranceType`, and `layoutState`, resource recovery rules, and some effect, modifier, item, and weapon options.

---

## Debugging & Performance

| Tool | Use |
|---|---|
| `--\\|text` or `--log\|text` | Write text (with resolved references) to the API console. |
| `--#debug\|1` | Log every executed line (with references resolved), setting changes, reference resolution, conditional results, and loop starts/ends. Very verbose. Turn it on around the problem area and off again with `--#debug\|0`. |
| `--~\|system;dumpvariables;rolls` | Log all variables of a type: `rolls`, `string`, `array`, or `hash` (also `hashtable`/`hashtables`). |
| `--Rdump\|` | Log all fields of the current repeating row. |
| `--~\|string;bytes;VarName` | Log the character codes of a string (for finding invisible characters). |
| `--#functionbenchmarking\|1` | At the end of the script, log call counts for each procedure, Beacon performance statistics, total execution time in milliseconds, and the number of lines executed. |
| `--#executionlimit\|N` | Raise (or lower) the 40,000-line safety limit. Reaching it logs `Execution Limit Reached` and stops the script. |

Common error messages in the API console:

| Message | Usual cause |
|---|---|
| `Line N is missing a \| character` | A statement without `\|`, often from a stray `--` inside text. |
| `Label X is not defined` | A typo in a label, or a missing library. |
| `For...Each loop without a defined array or with empty array` | See [For Each](#for-each). |
| `Loop end statement without an active loop` | An extra `--%\|`, or a `foreach` over an empty array. |
| `Warning - redefined label` / `Similar labels` | Duplicate labels, or labels that differ only in capitalization. |
| `Parameter content is not valid` | Unbalanced quotes in procedure parameters. |

---

## Chat Command Reference

| Command | Purpose |
|---|---|
| `!script {{ ... }}` (also `!scriptcard`, `!scriptcards`) | Run a script. |
| `!sc-runhandout Handout [options]` | Run a script stored in a handout. See [Running Scripts from Handouts](#running-scripts-from-handouts). |
| `!sc-liststoredsettings [Group]` | List stored settings groups, or one group's settings. |
| `!sc-addstoredsetting Group\|setting\|value` | Add a setting to a group. |
| `!sc-editstoredsetting Group\|setting\|value` | Change a setting in a group. |
| `!sc-deleteindividualstoredsetting Group\|setting` | Remove a setting from a group. |
| `!sc-deletestoredsettings Group` | Delete a settings group. |
| `!sc-purgestoredsettings` | Delete all settings groups. |
| `!sc-reloadtemplates` | Reload override templates (including `ScriptCards_TemplateMule`). |
| `!sc-purgestachedscripts` | Free memory used by saved reentrant and information-request scripts. (Note the spelling.) |
| `!sc-reentrant ...`, `!sc-resume ...` | Used internally by `[rbutton]` and `--i` buttons. |

---

## For Mod Developers

### Observing ScriptCards token changes

Because changes made by Mods don't fire Roll20 events, other Mods won't notice when ScriptCards changes a token with `--!t`. Mods can register to be told about these changes:

```javascript
if ('undefined' !== typeof ScriptCards && ScriptCards.ObserveTokenChange) {
    ScriptCards.ObserveTokenChange(function (obj, prev) {
        myTokenChangeHandler(obj, prev);
    });
}
```

The handler receives the token object and a copy of its previous properties after each `--!t` change. A script can suppress notifications with `--#dontnotifyobservers|1`. ScriptCards itself observes TokenMod in the same way (see [TokenMod integration](#tokenmod-integration)).

### Version information

`API_Meta.ScriptCards.version` and `API_Meta.ScriptCards.numericVersion` hold the running version. Scripts can read `[&ScriptCards_Version]` and `[&SC_VERSION_NUMERIC]`.

---

## Coming from PowerCards

| PowerCards | ScriptCards |
|---|---|
| Almost every line produces output. | Only `--+` and `--*` lines (and `+`/`*` actions) produce output. |
| Lines are `--UniqueTag\|content`. | Lines are `--<type><tag>\|content`. The first character is the statement type, and tags need not be unique. |
| Processed top to bottom. `--skipto` only hides lines. | True branching, procedures with parameters, loops, and code blocks. |
| Conditionals show or hide a line. | Conditionals branch, call, set variables, output lines, or control loops. |
| Relies on Roll20 inline rolls. Results can't feed later rolls. | Has its own roll parser. Roll and string variables can be used in any later line. Inline rolls are reduced to their final value. |

---

## Known Limitations & Quirks

- **Roll20 processes `@{...}` and `?{...}` before the script runs**, everywhere in the script. Use `--i` to ask questions only when needed, and `[*...]` references for values that change during the script.
- **`--` always starts a new statement.** Use `${ ... $}` blocks, or `_` in button actions and `--@` calls.
- **`[[` and `]]`** are treated by Roll20 as inline rolls. Separate nested brackets with spaces or use `\\[`/`\\]`.
- **Roll expressions evaluate strictly left to right**, without precedence or parentheses.
- **Code blocks cannot be nested.**
- **`foreach` over an empty or missing array does not skip the loop body.** Check the length first.
- **Conditions are split on spaces.** Quote values that may contain spaces.
- **Mods called with `--@` or `system;runaction` have no player or selection context.**
- **API changes don't fire Roll20 events**, so `--!` changes don't trigger triggers (except through TokenMod observation).
- **Only graphics can be deleted** (`--!x`, `object;token;delete`).
- **When a procedure is called from a conditional or case action** (`>Label;params`), `[%1%]` is the first parameter as usual, but the `args` array also contains the label name at index 0. With `-->`, `args(0)` is the first parameter.
- **Dice formats:** `XdY<Z` behaves like `XdY>Z`, `XdY!<Q` like `XdY!>Q`, and `XdY!l` should not be used (see [Dice formats](#dice-formats)).
- **TokenMod observation runs only the first `change:graphic` trigger (bug).** See [TokenMod integration](#tokenmod-integration).
- **Indexed repeating references (`[*R:CharID:section:N:field]`) only partly change the current row.** After using one, reload a row before using `[*R>field]` or `--Rnext`. See [Reading row data](#reading-row-data-r).
- **An unnamed inline roll can't contain `:`** (for example `{MIN:0}`). Name it: `[=tmp:...]`. See [Inline rolls](#inline-rolls-).
- **`--i` prompts are whispered by player name**, so players whose names share a first word can receive each other's prompts.
- **DataGrids** are experimental. Prefer the backtick as the text qualifier.
- **Beacon support** is most complete for the D&D 2024 sheet. Other Beacon sheets are read through Roll20's slower native lookups. A few D&D 2024 values are [not yet confirmed](#not-yet-confirmed).

---

## Version History Highlights

This is a summary. The [changelog](https://github.com/kjaegers/ScriptCards/blob/main/ScriptCards_API/changelog.txt) is the complete record.

- **v4.0.0:** First general release with Beacon sheet support (D&D 2024 and other Beacon sheets), published to the Roll20 OneClick library. Includes all the Beacon work from the 3.0.26 and 3.0.27 experimental builds. Also fixes Beacon repeating rows reading another row's computed values (such as `attack_tohit`), and `[rbutton]` values being cut short when they end in `-` and are followed by `|` and a token ID.
- **v3.0.27 (experimental):** `--log|text` console logging, a fix for `--\|text` lines without a second `|`, and the `storagecharacterid` alias for `storagecharid`.
- **v3.0.26 (experimental):** Major expansion of Beacon / D&D 2024 support (primarily by Timothy B.): `--#beaconsheet|1`, direct aliases, structured paths, typed collections, Beacon repeating sections, and the D&D 2024 sheet reference. The `b-`/`c-` prefixes were removed.
- **v3.0.25 / 3.0.25a (experimental):** DataGrids.
- **v3.0.24a (experimental):** `!sc-runhandout`.
- **v3.0.23:** `--!x` token deletion.
- **v3.0.22:** `${ ... $}` literal blocks, `!{!{`/`!}!}` escapes, `repeatingrow;copybyfieldmatch`, and alternate destination sections for row copies.
- **v3.0.21:** `repeatingrow;copybyindex`; `turnorder;next`/`previous`.
- **v3.0.19:** Chat-message queuing (concurrent scripts no longer clobber each other's variables); handout creation and modification (`--!oh`/`--!h`).
- **v3.0.17:** Pointer variables (`--P`); `array;abilities`.
- **v3.0.0 (breaking):** The interpreter became asynchronous to support Beacon sheets. Direct `bio`/`notes`/`gmnotes` access.
- **v2.7.36:** `chat:message` triggers.
- **v2.7.30:** Token creation (`--!ot`) and deletion (`object;token;delete`).
- **v2.7.29:** `->` nested references for Beacon-style structured attributes.
- **v2.7.28:** Regex operators `-match`/`-imatch`; `\\|` escaping in tags.
- **v2.7.27:** `limitmaxbarvalues`; `\\|` in `--!a`, `--!t`, `--c` values.
- **v2.7.26:** `\\[` and `\\]` escapes.
- **v2.7.0:** Major refactor; `--z`; `storagecharid`; `gmoutputtarget`; `functionbenchmarking`; `SC_VERSION_NUMERIC`.
- **v2.6.4 (breaking):** Default values in references use `:::` (previously `::`).
- **v2.6.0 – 2.6.2:** Typed persistent storage on `ScriptCards_Storage`; hash tables.
- **v2.4.5:** Rollable table and table entry creation (`--!o#`/`--!oe`).
- **v2.4.3:** Indexed repeating references (`[*R:CharID:section:index:field]`, `[*R>...]`, `rowcount`).
- **v2.2.0:** Override templates.
- **v2.1.5 – 2.1.6:** Inline string modifiers (`[&Var(start,count)]` in 2.1.5; named modifiers such as `[&Var(tolowercase)]` in 2.1.6).
- **v2.0.5:** `<` (return) as a conditional/case action.
- **v2.0.0:** Triggers (`ScriptCards_Triggers`) leave the experimental branch; `ping` visual effects.
