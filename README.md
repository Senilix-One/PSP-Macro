[README.md](https://github.com/user-attachments/files/37001817/README.md)
# PSP-Macro
A Macro plugin for PSP
# Macro 1.0 - PSP plugin

Turns the Note key into a macro key, with an optional turbo mode (10 presses per second).

## Features

- Note key sends up to 4 buttons of your choice, including HOME and volume.
- Turbo per button, either for the macro or for the normal buttons (HOME and volume only via the macro).
- With turbo on the macro, tap the Note key to start and tap again to stop.
- On-screen menu (L + R + START) that pauses the XMB or game while it is open.

## Requirements

PSP with custom firmware on 6.60 or 6.61.

## Installation

Copy `macro.prx` to `ms0:/SEPLUGINS/` (PSP Go internal storage: `ef0:/SEPLUGINS/`, adjust the lines below).

ARK (`PLUGINS.TXT`):

    vsh, ms0:/SEPLUGINS/macro.prx, on
    game, ms0:/SEPLUGINS/macro.prx, on

PRO / ME (`vsh.txt` and `game.txt`):

    ms0:/seplugins/macro.prx 1

Settings are saved to `SEPLUGINS/macro.txt`.

## Menu controls

Up/down: move. Left/right: macro or turbo column. Cross: toggle. START: save. Circle: cancel.

## Known limitations

- The Note key keeps its original function, so holding it still mutes the sound.
- Tested on only a few consoles. If something freezes, disable the plugin in the recovery menu.
