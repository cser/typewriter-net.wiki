- How to make "python" shortcut for REPL:

  `<item name="command" value="python|[C-:]replb {s:python;e:utf-8;i:>>>}python -i[cr]"/>`

- How to show colored changes of current file:

  `!{s:diff}git diff %f%`

- How to use different indentation styles for different languages:
  ```
  <item name="spacesInsteadTabs" value="false"/><-- use tabs for all unfiltered -->
  <item name="spacesInsteadTabs:*.py" value="true"/><-- use spaces for python -->
  ```