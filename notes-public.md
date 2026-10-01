# 🖖 Welcome to a collection of hopefully useful notes 🌐

This page collects notes, starting from 24.03.2026.
The table below lists the sections of this page.
To see the subsections, check the
[Table of Contents on GitHub](https://github.com/rciak/42-notes-public/wiki).

 | Created    | Changed    | Link  | Description |
 | ---------: | ---------: | ----: | :---------- |
 | 24.04.2026 | 24.04.2026 |   [1] | Debugging                                 |
 | 06.08.2026 | 06.08.2026 |   [2] | Git                                       |
 | 01.10.2026 | 01.10.2026 |   [3] | Evaluations                               |


[1]: https://github.com/rciak/42-notes-public/wiki/notes-public#debugging
[2]: https://github.com/rciak/42-notes-public/wiki/notes-public#git
[3]: https://github.com/rciak/42-notes-public/wiki/notes-public#evaluations

## Debugging

### gdb - Basic stuff

#### Useful **command line options**

* `--tui` starts in a nice **split screen mode** allowing to
  *see the source code better*
  * `CTRL+X, O` --> *Switch subwindows* (`O` like **o**thers)
* `--args` for debugging a programm that needs command line arguments, e.g.

  ```bash
  gdb --tui --args ./cub3d maps/test3.ber
  ```

#### Printing variables

*Selective printing* can be done with

* `print <variable>`
* `print <*pointer_to_struct>`

To print the *arguments*, resp. the *local variables* of the function
that is currently active (on stack) use

* `info args`
* `info locals`

#### Help

  ```gdb
  apropos
  ```

#### Debugging children

  ```gdb
  set detach-on-fork off
  set follow-fork-mode child

  info inferiors
  inferior <num>
  ```

### gdb - for debugging functions called in criterion tests

* Compile everything with `-g3` and  `-O0` flags
* Lauch gdb via something like

  ```bash
  CRITERION_NO_ISOLATION=1 gdb --tui ./find_wall_run
  ```

* Execute something like

  ```gdb
  set detach-on-fork off
  set schedule-multiple on
  break find_wall
  run
  handle SIGSTOP nostop pass
  continue
  handle SIGCONT nostop pass
  continue
  ```



### valgrind

* Tell valgrind to regard a memory area as uninitialised via

  ```C
  VALGRIND_MAKE_MEM_UNDEFINED
  ```

  Sample code:
  ```C
	# include <valgrind/memcheck.h>

	ft_memset(&c3dst, 0, sizeof(c3dst));
	#ifdef DEBUG
		VALGRIND_MAKE_MEM_UNDEFINED(&c3dst, sizeof(c3dst));
	#endif
	if (c3dst.wnd == (void*) 0)          // on DEBUG Valgrind warns despite memset: uninitialized...
		c3dst.wnd = (void*) 1;
  ```

## Git

* **Rename a branch** locally and remotely (Caution if others involved!), say  
  *r05_test_infra --> r07_test_infra*
  ```git
  git branch -m r05_test_infra r07_test_infra
  git checkout r07_test_infra
  git push origin -u r07_test_infra
  git push origin --delete r05_test_infra
  git fetch -p
  ```

* **A local "gitignore" file**
  Instead of `.gitignore` edit

  ```.git/info/exclude```

  If `git status` still shows a file of the excluded type wait either till the index gets updated or use `git update-index --assume-unchanged`

## Evaluations

This sections serves collects informations that seemed relevant to provide
good evaluations for 42 projects.

### C projects - General

* **Undefined Behaviour**: Good stuff by Kamilla (mhuszar)
  * [Discord: projects: RFC | Failing for UB][failing_for_UB]
  * [A Hitchhiker's Guide to Undefined Behavior][mhus_undefined_behaviour]

[failing_for_UB]: https://discord.com/channels/1026201148803260527/1500873535130697731/1500873535130697731
[mhus_undefined_behaviour]: https://github.com/leske42/Foundations/blob/main/UB%2FREADME.md
