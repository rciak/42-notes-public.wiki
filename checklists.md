# Checklist: Before submitting a 42 project

1. **Evaluation slots:** Are very likely available in the very near future?
2. **Normconformity:**
    1. *Norminette* check passed.
    2. *(\*) - items* of norm pdf checked.
    3. *Header protection ok?*
        * In orignal headers?
        * Name addopted in `_bonus.h`?
    4. *includes aus Makefile entfernt* ...
        * def_headers.mk --> Makefile
        * def_sources.mk --> Makefile
    5. *42-Header* present and ok in ...
        * Makefile, makefile,
        * `*.h` files,
        * `*.c` files.
    6. *helper functions* encapsulated as `static` when in the same file.
    7. *Forbidden functions* checks
        `nm -s` resp. `nm -us` passed.
    8. *No unccessary files* ensured, e.g.

        ```bash
        git ls-files
        git rm .gitignore
        git rm -fr tests
        git rm -fr makefile
        git rm -fr makefile_dir
        ```

    9.  *libft* is present a directory (not just a symbolic link to a directory).

3. **Makefiles:**
    1. *.Phony rule(s)* is /are correct.
    2. *targets built* correctly and no *unneccesary relinking* happens

        ```Makefile
        make 
        make
        make
        make re
        -------
        make all
        --------
        make bonus
        make bonus
        ----------
        make
        ----
        make <e.g. libft.a> 
        -------------------
        make clean
        make fclean
        ```

4. **memory leaks**, **unclosed filedescriptors**, ... are not present.
   The following actions were taken / checks were done:

    1. *Debug-built* using the below flags for both
        ***compiling*** and ***linking***  
        * `-g3 -fsanitize=address,undefined,leak`  
          (for all 42 projects)
        * `-g3 -fsamitize=threads,undefined,leak`  
          (additional *separate* debug built for those 42 projects where meaningfull,
           e.g. for philosophers)
    2. *valgrind* was used with the following flags or a suitable subset of them:
        * `--error-limit=no`,
        * `--show-error-list=yes`,
        * `--trace-children=yes`,
        * `--track-fds=yes`,
        * `--leak-check=full`,
        * `--show-leak-kinds=all`,
        * `--track-origins=yes` (if this does not slow down speed too much).
      e.g.

        ```bash
         valgrind --error-limit=no --show-error-list=yes --track-fds=yes --leak-check=full --show-leak-kinds=all --track-origins=yes
        ```

      **Warning:** Do not use vagrind on binaries that were built using 
      fsanitize flags!

    3. *funcheck -acobs* was used (or a suitable subselection of flags),
      where the longer version of the flags are:
        * `--track-allocations`,
        * `--abort-as-crash`,
        * `--all-output`,
        * `--complete-backtrace`,
        * `--show-current-test`.
