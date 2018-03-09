- How to make "python" shortcut for REPL:

  `<item name="command" value="python|[C-:]replb {s:python;e:utf-8;i:>>>}python -i[cr]"/>`
  - `|` - divider between command and key sequence
  - `[C-:]` - shortcut emulation to open command dialog
  - `[cr]` - enter emulation

- How to show colored diff:

  `!{s:diff}git diff %f%`
  - `{s:diff}` - use "diff" syntax instead console shellRegex highlighting
  - `%f%` - current file path

- How to use different indentation styles for different languages:
  ```
  <item name="spacesInsteadTabs" value="false"/><-- use tabs for all unfiltered -->
  <item name="spacesInsteadTabs:*.py" value="true"/><-- use spaces for python -->
  ```