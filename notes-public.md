# 🖖 Welcome to a collection of hopeful useful notes 🌐

This page collects notes, starting from 24.03.2026.
The below table just list the section of this page.
For listing the subsections
check the
[Table of Content on github](https://github.com/rciak/42-notes-public/wiki).

 | Created    | Changed    | Link  | Description |
 | ---------: | ---------: | ----: | :---------- |
 | 24.04.2026 | 24.04.2026 |   [1] | Debugging                                 |

[1]: https://github.com/rciak/42-notes-public/wiki/notes-public#debugging

## Debugging

### gdb

* Help

  ```gdb
  apropos
  ```

* Debugging children

  ```gdb
  set detach-on-fork off
  set follow-fork-mode child

  info inferiors
  inferiors <num>
  ```
