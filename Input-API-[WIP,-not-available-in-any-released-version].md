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

Redoes the last undone action, does the same as pressing the 'Redo' button in the UI.

This command takes no parameters.

#### Example

```json
{"command": "redo"}
```

---

### `reset`

Resets the application state, does the same as pressing the 'Reset' button in the UI.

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