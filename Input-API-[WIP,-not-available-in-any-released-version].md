# API v1 – Commands

Commands are executed by sending `POST` requests to one of the endpoints below.

## Endpoints

### `POST /api/v1/send-command`

Executes a single command.

**Request body:**

```json
{
  "command": "<command_name>",
  "parameters": { ... }
}
```

The `parameters` property should be omitted for commands that take no parameters.

### `POST /api/v1/send-commands`

Executes multiple commands in order.

**Request body:**

```json
{
  "commands": [
    { "command": "<command_name>", "parameters": { ... } },
    { "command": "<command_name>" }
  ]
}
```

## Commands

| Command | Description |
| --- | --- |
| [`undo`](#undo) | Undoes the last action. |
| [`redo`](#redo) | Redoes the last undone action. |
| [`reset`](#reset) | Resets the calculator. |
| [`input_clipboard`](#input_clipboard) | Inputs clipboard text, e.g. F3+C data. |
| [`change_last_angle`](#change_last_angle) | Increments or decrements the last angle. |
| [`toggle_boat`](#toggle_boat) | Toggles the boat state. |
| [`toggle_mod360`](#toggle_mod360) | Toggles the mod360 state. |
| [`toggle_alt_std`](#toggle_alt_std) | Toggles standard deviation on the last eye measurement. |
| [`toggle_lock`](#toggle_lock) | Toggles the calculator lock. |
| [`set_aa_mode`](#set_aa_mode) | Enables or disables all advancements mode. |

---

### `undo`

Undoes the last action, does the same as pressing the 'Undo' button in the UI.

This command takes no parameters.

#### Example

```json
{"command": "undo"}
```

---


### `redo`

Redoes the last undone action, does the same as pressing the 'Redo' button in the UI. Will do nothing if the calculator is locked.

This command takes no parameters.

#### Example

```json
{"command": "redo"}
```

---


### `reset`

Resets the application state, does the same as pressing the 'Reset' button in the UI. Will do nothing if the calculator is locked.

This command takes no parameters.

#### Example

```json
{"command": "reset"}
```

---


### `input_clipboard`

Parses the given text and inputs it into the application as if the clipboard was set to it.

#### Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `clipboardText` | `String` | Yes | Text to parse and input into the application as if the clipboard was set to it. |




#### Example

```json
{
  "parameters": {"clipboardText": "/execute in minecraft:overworld run tp @s 0.00 0.00 0.00 0.00 0.00"},
  "command": "input_clipboard"
}
```

---


### `change_last_angle`

Increments or decrements the last angle a number of steps, equivalent to pressing the increment/decrement last angle hotkeys a number of times. Just like for the corresponding hotkeys, the 'Pixel adjustment type' setting affects how much each increment changes the last angle. Will do nothing if the calculator is locked.

#### Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `correctionIncrements` | `int` | Yes | A positive value increments the last angle that many times, a negative value decrements it. |




#### Example

```json
{
  "parameters": {"correctionIncrements": "-5"},
  "command": "change_last_angle"
}
```

---


### `toggle_boat`

Toggles the boat state similar to the 'Indicate boat angle reset on next F3+C' hotkey. Will do nothing if boat measurements are disabled in the settings, the calculator is locked, or if the calculator is currently in all advancements mode.

This command takes no parameters.

#### Example

```json
{"command": "toggle_boat"}
```

---


### `toggle_mod360`

Toggles the mod 360 state similar to the 'Indicate angle reduction mod 360 on next F3+C' hotkey. Will do nothing if boat measurements are disabled in the settings, the calculator is locked, or if the calculator is currently in all advancements mode.

This command takes no parameters.

#### Example

```json
{"command": "toggle_mod360"}
```

---


### `toggle_alt_std`

Toggles standard deviation on the last eye measurement similar to the 'Alt. std on last angle' hotkey. Will do nothing if the calculator is locked or currently in all advancements mode.

This command takes no parameters.

#### Example

```json
{"command": "toggle_alt_std"}
```

---


### `toggle_lock`

Toggles the calculator lock similar to the 'Lock calculator' hotkey. 

This command takes no parameters.

#### Example

```json
{"command": "toggle_lock"}
```

---


### `set_aa_mode`

Enables or disables all advancements mode.

#### Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | Yes | Whether all advancements mode should be enabled or disabled. |




#### Example

```json
{
  "parameters": {"enabled": "true"},
  "command": "set_aa_mode"
}
```

---