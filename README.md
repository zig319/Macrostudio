# MacroStudio

MacroStudio is a Windows desktop app for creating keyboard and mouse macros, assigning them to inputs, and customizing the on-screen keyboard layout. It includes a compact binding window and a separate macro editor.

> MacroStudio is an independent project and is not affiliated with Keyran. It does not include Keyran's driver; playback uses software-generated input through Windows and Python input libraries. Some applications may block or ignore synthetic input.

## Features

- Create, edit, save, import, and run macros.
- Bind macros to keyboard keys and mouse buttons, including side buttons and the scroll wheel.
- Enable or disable background bindings from the app or with a configurable global shortcut. The default shortcut is **Ctrl+Shift+F8**.
- Record keyboard input, with an option to include mouse movement. Recordings stop when you press **Esc** and can use measured or fixed delays.
- Add delays, text, mouse actions, and repeat blocks in the macro editor.
- Import plain-text macros and common Keyran `.amc` commands. Unsupported `.amc` commands are reported rather than silently skipped.
- Customize the binding and editor keyboard layouts independently. Move and resize sections; add, reposition, resize, or remove layout buttons; save presets and use undo/redo.
- Save macros, bindings, and layouts locally—no account or cloud service is required.

## Download

For a prebuilt Windows application, download the `.exe` from the project's **Releases** page. No separate Python installation is needed to run a release build.

## Run from source

**Requirements:** Windows 10 or 11, Python, and Tkinter. The app has been built and checked with Python 3.14.6.

From the project directory, create a virtual environment and install the runtime dependencies:

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install keyboard mouse
python app.py
```

If PowerShell prevents environment activation, install the packages with the virtual environment's interpreter directly:

```powershell
.\.venv\Scripts\python.exe -m pip install keyboard mouse
.\.venv\Scripts\python.exe app.py
```

## Build the Windows executable

Install PyInstaller into the same environment, then build from the project directory:

```powershell
python -m pip install pyinstaller
python -m PyInstaller --noconfirm --clean MacroStudio-Background-Bindings.spec
```

The executable is written to:

```text
dist\MacroStudio-Background-Bindings.exe
```

Keep `MacroStudio.ico` beside the spec file when building; it supplies the red **M** application icon.

## Quick start

1. Launch MacroStudio and select a key or mouse button in the binding window.
2. Open the macro editor, create a macro, and enter commands—or use **Record**.
3. Optionally select **Include mouse movement** before recording. Press **Esc** to finish.
4. Save the macro, return to the binding window, choose it from the macro list, and click **Bind**.
5. Click **Enable bindings** to activate your assignments. Use the header shortcut field to change the global enable/disable shortcut.
6. In the editor, click **Start** to run the selected macro and **Stop** to interrupt it.

The **Fixed record delay** option uses the delay value beside it between recorded events. With it off, event timing is recorded from the input timestamps.

## Macro command examples

Commands are entered one per line. Delays are in milliseconds; a two-value delay chooses a random duration in that inclusive range.

```text
KeyDown a
Delay 100
KeyUp a
Delay 50 120
MouseMoveRelative 0 4
Wheel down 2
Text Example text
```

Repeat a block a set number of times with:

```text
Repeat 3
    KeyDown space
    Delay 80
    KeyUp space
EndRepeat
```

The editor also supports mouse button down/up commands, absolute `MouseMove x y`, and `Wheel up` / `Wheel down`. Macro playback is software-generated input; it is not guaranteed to work in every application.

## Importing `.amc` files

Use **Import** in the macro editor and select a `.amc` file. MacroStudio converts supported Keyran commands into its own command sequence—for example, `Delay 1 s` becomes `Delay 1000`, and `MoveR x y` becomes relative mouse movement. Keyran macro dialects can vary; if a command is unsupported, the import error identifies it and its source line.

## Layout editing

The binding window and macro editor have separate **Edit layout** controls. While editing, the corresponding window can be resized; drag buttons to move them, use the section handles to move or resize sections, and use **Keyboard settings** to add, edit, resize, or remove buttons. The layout editor also provides presets, reset, fit-to-space, undo, and redo.

## Local data

MacroStudio stores its configuration under:

```text
%LOCALAPPDATA%\MacroStudio\
```

This includes saved macros, key bindings, start/stop settings, keyboard layouts, and layout presets. Back up this folder if you want to keep your configuration when moving to another PC.

## License

No license file is currently included. Choose and add a `LICENSE` file before publishing if you want to grant others permission to use, modify, or redistribute the project.
