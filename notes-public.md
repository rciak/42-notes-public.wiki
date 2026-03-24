# 🖖 Welcome to a collection of hopeful useful notes 🌐

This page collects notes, starting from 24.03.2026. For listing the subsections
check the
[Table of Content on github](https://github.com/rciak/42-notes-public/wiki).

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
