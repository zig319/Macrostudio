# MacroStudio

MacroStudio is a Windows desktop app for creating keyboard and mouse macros, assigning them to inputs, and customizing the on-screen keyboard layout. It includes a compact binding window and a separate macro editor.

> MacroStudio is an independent project and is not affiliated with Keyran. It does not include Keyran's driver; playback uses software-generated input through Windows and Python input libraries. Some applications may block or ignore synthetic input.

## Features

- Create, edit, save, import, and run macros.
- Bind macros to keyboard keys and mouse buttons, including side buttons and the scroll wheel.
- Enable or disable background bindings from the app or with a configurable global shortcut. The default shortcut is **Ctrl+Shift+F8**.
- Record keyboard input, with an option to include mouse movement. Recordings stop when you press **Esc** and can use measured or fixed delays.
- Add delays, text, mouse actions, repeat blocks, and an in-macro `Stop` command.
- Import plain-text macros and common Keyran `.amc` commands, including `Goto` and `Stop`. Unsupported `.amc` commands are reported rather than silently skipped.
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

On Windows, run `build.bat` from File Explorer or Command Prompt. It creates a project-local `.venv` with Python 3.14, installs `keyboard`, `mouse`, and PyInstaller there if needed, then builds `dist\MacroStudio.exe`.

To build manually, install PyInstaller into the same Python environment as the app. Run this from the project directory and describe the changes:

```powershell
python -m pip install pyinstaller
python build_release.py --change "Describe the changes"
```

The latest executable is always written to:

```text
dist\MacroStudio.exe
```

Each build archives the previous executable under `dist\Previous Versions`. `1` is the newest archived build, `2` the one before it, and `3` the oldest retained. The change description is stored in each archive filename. Close MacroStudio before building so Windows can replace the executable. Keep `MacroStudio.ico` beside the spec file; it supplies the red **M** application icon.

## Quick start

1. Launch MacroStudio and select a key or mouse button in the binding window.
2. Open the macro editor, create a macro, and enter commands—or use **Record**.
3. Optionally select **Include mouse movement** before recording. Press **Esc** to finish.
4. Save the macro, return to the binding window, choose it from the macro list, and click **Bind**.
5. Click **Enable bindings** to activate your assignments. Use the header shortcut field to change the global enable/disable shortcut. Disabling bindings also stops a running macro and releases held inputs.
6. In the editor, click **Start** to run the selected macro and **Stop** to interrupt it. Use **Insert Stop** in Edit Tools to add a `Stop` command that ends playback at that point.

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
Stop
```

Repeat a block a set number of times with:

```text
Repeat 3
    KeyDown space
    Delay 80
    KeyUp space
EndRepeat
```

`Goto` jumps to a 1-based command position once per pass through the macro. If execution returns to that same `Goto`, it continues with the next command instead of jumping again. A `Stop` ends playback when execution reaches it, including after a jump. For example, this jumps to `Text reached`, then reaches `Stop` on the second pass and ends before the last command:

```text
Goto 3
Text skipped
Text reached
Stop
Text after Stop
```

The editor also supports mouse button down/up commands, absolute `MouseMove x y`, and `Wheel up` / `Wheel down`. Macro playback is software-generated input; it is not guaranteed to work in every application.

## Importing `.amc` files

Use **Import** in the macro editor and select a `.amc` file, or open a `.amc` file with MacroStudio from File Explorer. When MacroStudio is already running, opening another macro sends it to that window and imports it into the editor. To make double-click open `.amc` files this way, use Windows **Open with** and choose the MacroStudio executable.

MacroStudio converts supported Keyran commands into its own command sequence—for example, `Delay 1 s` becomes `Delay 1000`, `MoveR x y` becomes relative mouse movement, and `Goto n` jumps to the corresponding 1-based command position in the imported macro. Imported `Stop` commands end playback when execution reaches them, including after a `Goto`. Keyran macro dialects can vary; if a command is unsupported, the import error identifies it and its source line.

## Layout editing

The binding window and macro editor have separate **Edit layout** controls. While editing, the corresponding window can be resized; drag buttons to move them, use the section handles to move or resize sections, and use **Keyboard settings** to add, edit, resize, or remove buttons. The layout editor also provides presets, reset, fit-to-space, undo, and redo.

## Local data

MacroStudio stores its configuration under:

```text
%LOCALAPPDATA%\MacroStudio\
```

This includes saved macros, key bindings, start/stop settings, keyboard layouts, and layout presets. Back up this folder if you want to keep your configuration when moving to another PC.

## License

MIT License

Copyright (c) [2026] [zig319]

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
