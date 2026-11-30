## Kiro Macropad Setup Presets

Ready-made key maps for the Kiro macropads. Each preset is a Vial `.vil` file
that you load onto the pad. 

| Folder | App | System | 3-key pad | 10-key pad |
|---|---|---|---|---|
| `kiro-ide-presets/` | Kiro IDE | macOS | `kiro-3key.vil` | `kiro-10key.vil` |
| `kiro-ide-presets/` | Kiro IDE | Windows, Linux | `kiro-3key-windows-linux.vil` | `kiro-10key-windows-linux.vil` |
| `kiro-crew-presets/` | Kiro Crew | macOS | `kirocrew-3key.vil` | `kirocrew-10key.vil` |
| `kiro-crew-presets/` | Kiro Crew | Windows, Linux | `kirocrew-3key-windows-linux.vil` | `kirocrew-10key-windows-linux.vil` |

The key maps below show the macOS shortcuts (Cmd, Opt). The Windows and Linux
files do the same things with Ctrl and Alt. See
[Windows and Linux](#windows-and-linux).

## Before you start

The pads ship with Vial firmware already on them. You don't need to flash
anything. You only load a preset file.

You need one of these:

- The Vial app: <https://get.vial.today>
- Vial in the browser: <https://vial.rocks> (Chrome or Edge)

## 1. Set the lights (once)

A `.vil` file can't hold a light color, and no key can set an exact color.
Set the color once in Vial. The pad keeps it after you unplug it.

1. Plug in the pad and open Vial. Vial finds the pad on its own.
2. Open the **Lighting** tab.
3. Set **Effect** to **Solid Color**.
4. Set the color to `#9046FF` (Kiro purple).
5. Set **Brightness** to 75%.

The 10-key presets change the light *effect* to show the mode (solid,
breathing, rainbow). They keep the color you set here.

## 2. Load a preset

1. Plug in the pad and open Vial.
2. Choose **File > Load saved layout...**.
3. Pick the `.vil` file for your pad, app and system.
4. The keys change right away and stay saved on the pad.

If Vial says the file is for a different keyboard, the preset doesn't match
your pad. Check that you picked the 3-key or 10-key file to match it.

To switch apps or systems, load the other file the same way.

## Pad layout

**3-key pad:** 

```
 [ 1 ] [ 2 ] [ 3 ]
```

**10-key pad:**

```
 [ 1 ] [ 2 ] [ 3 ]   [ knob ]
 [ 4 ] [ 5 ] [ 6 ]
 [ 7 ] [ 8 ] [ 9 ]   [ mode ]
```

"Hold" means hold the key for the time shown. A quick tap does the tap action.

---

## Kiro IDE presets

### Kiro IDE, 3-key (`kiro-3key.vil`, `kiro-3key-windows-linux.vil`)

| Key | Tap | Hold 1 s |
|---|---|---|
| 1 | Approve (Cmd+Enter) | Discuss (adds the selected code, or the whole file, to chat) |
| 2 | Deny (Shift+Cmd+C) | New terminal (Ctrl+Shift+`) |
| 3 | Focus chat (Cmd+L) | New chat |

### Kiro IDE, 10-key (`kiro-10key.vil`, `kiro-10key-windows-linux.vil`)

The pad has three modes. The lights show which one you are in.

| Mode | Lights |
|---|---|
| Chat | Solid |
| Spec | Breathing |
| Code | Rainbow |

**Mode key:** tap for the next mode (Chat > Spec > Code > Chat). Hold 1 s to go
back to Chat.

**Knob (all modes):**

| Action | Does |
|---|---|
| Turn left / right | Previous / next merge conflict |
| Press | Accept the selected conflict side |
| Hold press + turn left / right | Previous / next change in the diff |

**Top row (all modes):**

| Key | Tap | Hold |
|---|---|---|
| 1 | Approve (Cmd+Enter) | — |
| 2 | Deny (Shift+Cmd+C) | — |
| 3 | Focus chat (Cmd+L) | New chat |

**Chat mode (solid):**

| Key | Does |
|---|---|
| 4 | Discuss (adds the selected code, or the whole file, to chat) |
| 5 | Send terminal (Shift+Cmd+R) |
| 6 | New terminal (Ctrl+Shift+`) |
| 7 | Discuss + "Explain this code" |
| 8 | Discuss + "Write unit tests for this code" |
| 9 | Discuss + "Review this code for bugs" |

**Spec mode (breathing):**

| Key | Tap | Hold 1 s |
|---|---|---|
| 4 | Go to requirements | New spec |
| 5 | Go to design | — |
| 6 | Go to task list | — |
| 7 | Run all tasks (Cmd+Opt+Enter) | — |
| 8 | Sync (Shift+Cmd+Enter) | — |
| 9 | Next document in the workflow | — |

**Code mode (rainbow):**

| Key | Does |
|---|---|
| 4 | Fix this code |
| 5 | Optimize this code |
| 6 | Discuss |
| 7 | Write a docstring |
| 8 | Write comments |
| 9 | Generate a commit message |

---

## Kiro Crew presets

Use these with the Kiro Crew desktop app.

### Kiro Crew, 3-key (`kirocrew-3key.vil`, `kirocrew-3key-windows-linux.vil`)

| Key | Tap | Hold |
|---|---|---|
| 1 | Approve | Hold key 1, then press 2 or 3 |
| 2 | Reject (Opt+Shift+R) | — |
| 3 | Go to the message box (Opt+Enter) | New chat (hold 1 s) |

| Hold key 1 + press | Does |
|---|---|
| 2 | Previous session (Cmd+[) |
| 3 | Next session (Cmd+]) |

Key 1 waits about half a second before Approve fires, so it can tell a tap
from a hold.

### Kiro Crew, 10-key (`kirocrew-10key.vil`, `kirocrew-10key-windows-linux.vil`)

The pad has three modes. The lights show which one you are in.

| Mode | Lights |
|---|---|
| Chat | Solid |
| Navigate | Breathing |
| Session | Rainbow |

**Mode key:** tap for the next mode (Chat > Navigate > Session > Chat). Hold
1 s to go back to Chat.

**Knob (all modes):**

| Action | Does |
|---|---|
| Turn left / right | Previous / next chat (Cmd+[ / Cmd+]) |
| Press | Go to the message box (Opt+Enter) |
| Hold press + turn left / right | Previous / next model |

**Top row (all modes):**

| Key | Tap | Hold 1 s |
|---|---|---|
| 1 | Approve | — |
| 2 | Reject (Opt+Shift+R) | — |
| 3 | Go to the message box (Opt+Enter) | New chat (Opt+Shift+N) |

**Chat mode (solid):**

| Key | Does |
|---|---|
| 4 | Next approval mode (Opt+Shift+F) |
| 5 | Next agent (Opt+Shift+A) |
| 6 | Next reasoning level (Opt+Shift+D) |
| 7 | Send "continue" |
| 8 | Send "What's the status?" |
| 9 | Edit your last message (Cmd+Up) |

**Navigate mode (breathing):**

| Key | Does |
|---|---|
| 4 | Chats panel (Opt+C) |
| 5 | Notifications panel (Opt+N) |
| 6 | Projects panel (Opt+P) |
| 7 | Schedule panel (Opt+S) |
| 8 | Agent monitor (Ctrl+G) |
| 9 | Search (Cmd+K) |

Keys 4 to 7 press Esc, then Tab, first. This moves the cursor out of the
message box, so the panel shortcut works.

**Session mode (rainbow):**

| Key | Does |
|---|---|
| 4 | Close chat (Opt+Shift+W) |
| 5 | Reopen closed chat (Opt+Shift+T) |
| 6 | Pop out chat (Cmd+O) |
| 7 | Focus mode on / off (Opt+Shift+M) |
| 8 | Upload a file (Cmd+Shift+U) |
| 9 | Settings (Cmd+,) |

---

## Windows and Linux

The `-windows-linux` files have the same keys and modes as the macOS files.
Only the modifier keys change:

| macOS | Windows, Linux |
|---|---|
| Cmd | Ctrl |
| Opt | Alt |
| Shift | Shift |
| Ctrl | Ctrl |

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This project is licensed under the Apache-2.0 License.

