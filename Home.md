# Typewriter.NET

- [Features](https://github.com/cser/typewriter-net/wiki/Features)
- [Readme](https://github.com/cser/typewriter-net/blob/master/README.md)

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