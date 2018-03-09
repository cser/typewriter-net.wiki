- If you need to add `python` command (for open python REPL) paste this in config:

  `<item name="command" value="python|[C-:]replb {s:python;e:utf-8;i:>>>}python -i[cr]"/>`
  - `|` - divider between command and key sequence
  - `[C-:]` - shortcut emulation to open command dialog
  - `[cr]` - enter emulation

- You can show colored diff from command dialog (if it accessible global)

  `!{s:diff}git diff %f%`
  - `{s:diff}` - use "diff" syntax instead console shellRegex highlighting
  - `%f%` - current file path

- How to use different indentation styles for different languages:
  ```
  <item name="spacesInsteadTabs" value="false"/><-- use tabs for all unfiltered -->
  <item name="spacesInsteadTabs:*.py" value="true"/><-- use spaces for python -->
  ```