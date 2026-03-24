## Debug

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
