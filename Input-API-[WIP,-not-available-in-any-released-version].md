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

| Command                               | Description                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------------- |
| [`undo`](#undo)                       | Undoes the last action, as if the 'Undo' button is pressed.                                 |
| [`redo`](#redo)                       | Redoes the last undone action, as if the 'Redo' button is pressed.                          |
| [`reset`](#reset)                     | Resets the application state, as if the 'Reset' button is pressed.                          |
| [`input_clipboard`](#input_clipboard) | Parses the given text and inputs it into the application as if the clipboard was set to it. |

(more to come, the intention is that everything that can be done with other input methods should also be possible with the api)

---

### `undo`

Undoes the last action, as if the 'Undo' button is pressed.

This command takes no parameters.

#### Example

```json
{"command": "undo"}
```

---

### `redo`

Redoes the last undone action, as if the 'Redo' button is pressed.

This command takes no parameters.

#### Example

```json
{"command": "redo"}
```

---

### `reset`

Resets the application state, as if the 'Reset' button is pressed.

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

