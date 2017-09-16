# Typewriter.NET

This is the minimalist plain text editor without any additional functionality.
It is not extensible editor and has no documentation, but:
- It can highlight syntax by files from Kate editor - you can write your own syntax file without restarting the editor
- It has multiple carets (multiple cursors) with multiple selections, and so it's not fully poor
We used it in ours project for our DSL editing. Now I use it for logs analizing with scripts and as main editor for Unity3d/C# (I just hate to wait project reloading in Visual Studio)
- It has vi mode (minimal but possible to use)

Why is not Kate?
- It has no multiple cursors (yes, instead it has vim emulation, but vim emulation is not vim)
- It's installer is not so lightweight as you would like

Why is not Sublime Text?
Yes, this editor is miserable, slow, not fully stable, not extensible parody for Sublime Text. It has no autocomplete, snippets, folding and keys customizing(!), but:
- it requires less time to customize external tools running from editor
- it requires less time to make highlighting for you own syntax
It makes Typewriter.NET more simple for some cases

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/preview_2.png)

## Config parameters and actions
Editor uses 3 level of config:
- factory settings
- global config and syntax/scheme files
- local config (it activates when current folder contains it, current folder can be setted by several ways, for expample, by menu command/shotcut while cursor in file tree)
All it can be edited by menu command/shotcut
All config parameters and commands you can see in help in editor (called by F1)

For your own syntax creation or edit read [Kate syntax file description](http://kate-editor.org/2005/03/24/writing-a-syntax-highlighting-file/). Template can be created from menu. Accessible format names see in help (F1)

All accessible commands with shotcuts are presended in editor menu (Note that it is depended on current text box with cursor)

If you need special shortcut (for you project) with his own window size, currend directory and etc., use command line option in shortcut: -temp <my_special_name>

## Features
- Multiple cursors/selections (next selection: Ctrl + D, select all matches: Ctrl + Shift + D, select all matches with regex or ignoring case: Ctrl + Shift + D from FindDialog)

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/preview_1.png)

- Unselect previous by Ctrl + K
- Matches selection incide selected range (by Ctrl + Shift + D from FindDialog)
- Switching of undo branches (by Ctrl+T, it's possible because undo history is stored as tree)

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/undo_branches.gif)

- Color highlighting at cursor

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/color_highlighting.gif)

- You own color scheme creation (with update sheme on save)
- Fast color scheme preview by Ctrl + Shift + C (you don't need to remember it - just remember Ctrl + Shift + P for all menu actions)
- Macroses

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/macros_using.gif)

- Minimap
- File searching by Ctrl-P

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/preview_3.png)

- Search all current menu actions by Ctrl + Shift + P
- Your own syntax creation (with update syntax on syntax file saving)

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/preview_4.png)

- Search text in current dir files (recursive)
- Search text in current file or other editor frame (i.e. FileTree or searching in files output), optional with ignore case (Ctrl+Shift+I for on/off) or regex (Ctrl+Shift+R for on/off)
- Running shell commands with ouput to console (command dialog shows by Ctrl + ;, but command text can be assigned to F5-F12 buttons in config, shell command starts with ! or !^)
- Custom encoding and syntax coloring for concrete shell command output (!{s:syntax;e:encoding}command})
- Using %f% (file path), %l%(line under cursor), %c%(char) parameters in command
- Navigate to position in file by command output console click (need configure shellRegex in config for your compiller/script output)
- FileTree (Ctrl + I): navigation, creation/removing files, current directory changing, current file selection in tree (Ctrl + 0)
- Scrolling to bottom (if cursor already bottom) on file reloading by Ctrl + R - for log reading
- Cursor position and file syntax setup storage
- Encoding changing: for save, for read, for shell output
- Horizontal scrolling with mouse wheel and shift
- Showing space characters, line endings, line numbers options
- Jump to line by number (Ctrl + G)
- Brackets highlighting
- Selected word highlighting
- Show 2 files together (Alt + Right, Alt + Left)
- Autoclosing of superfluous tabs if count more than maxTabsCount parameter in config

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/preview_5.png)

- Minimalistic OmniSharp server support (use omnisharpSln parameter in config or command omnisharpSln=... with reload solution)

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/preview_6.png)

- Opening file on concrete line by parameter
- Separation commands and "spacesInsteadTabs" settings by current filename

![](https://raw.githubusercontent.com/cser/typewriter-net/master/TypewriterNET/previews/preview_7.png)

- Open recently files (Ctrl + Shift + O)
- Switch to recently current directories (Ctrl + Shift + G)
- Multirenaming - select several files in FileTree and press Ctrl+R (as single file renaming)
- Fullscreen mode on maximize (need fullScreenOnMaximized="true" in config, Ctrl+Enter - back to normal mode)
- Stripped-down implementation of path autocomplite in command dialog (Tab/Ctrl+Enter)
- Pasting in output - for stack traces (Ctrl + Shift + V)
- minimal vi-mode support (learn more in buildin help by F1 and Shift+F1)
- jump in place in vi-mode (press Space, symbol in place, than showing symbols)
- minimal snippets support (learn more in buildin help and in menu items)
- minimal ctags support (learn more in buildin help and in command list)

Build instructions see in [Main page README](https://github.com/cser/typewriter-net) in SOURCE CODE
